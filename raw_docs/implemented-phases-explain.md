# SiteMap, Task và chuyển đổi Trajectory (chi tiết theo slide + mã nguồn)

Tài liệu này bám theo bản trình bày `main.pdf` (*Implemented Phases Project Update*, 2026-04-01) — các mục **LLM Exploration**, **Data Schema**, **Processing Format** — và đối chiếu trực tiếp với code trong `src/phase1` và `src/phase2/main.py`.

**Lưu ý quan trọng:** Slide gộp “Trajectory Schema (Raw)” thành một JSON có cả `history` (browser-use) và `captured_pre_actions` (buffer do Phase 2 tạo). Trong implementation, đó là **hai nguồn dữ liệu runtime**: `AgentHistoryList` trả về từ `agent.run()`, và list `captured_pre_actions` được append trong `register_new_step_callback`. Chúng được **hợp nhất trong bộ nhớ** khi gọi `_build_actions()`, **không** được ghi ra disk dưới dạng một file “raw trajectory” riêng.

---

## 1. Luồng end-to-end (khớp slide)

Theo slide *Slide 1 / 2 — LLM Exploration* và *Processing Format*:

1. **Khám phá:** agent browser-use (Phase 1) chạy trên URL mục tiêu, thu thập HTML đã làm sạch theo URL, LLM trả về JSON mô tả site → **SiteMap**.
2. **Sinh task:** LLM thứ hai (không mở browser) đọc SiteMap → danh sách **Task**; refine + dedup.
3. **Ghi file:** `{host}_{timestamp}.jsonl` (Task) và `{host}_{timestamp}_sitemap.json` (SiteMap).
4. **Thu thập trajectory (Phase 2):** đọc Task JSONL + sibling sitemap, chạy agent, **chụp DOM trước mỗi bước**, chuẩn hóa thao tác và ứng viên phần tử → một dòng JSONL **đã format** cho mỗi task.

Mã orchestration Phase 1: `pipeline.run` / `run_until` (`explorer` → `generate_tasks` → `_write_outputs`).

---

## 2. Tạo SiteMap (Phase 1)

### 2.1 Vai trò

SiteMap là **bản đồ khám phá một lần** cho một website: loại site, động từ “người dùng có thể làm gì”, danh sách trang đã xem (kèm manh mối tương tác), tóm tắt ngắn. Nó là **đầu vào** cho generator task, và file `_sitemap.json` được Phase 2 dùng để map `site_type` → `(website, domain, subdomain)`.

### 2.2 Cơ chế trong code (`explorer.explore_site`)

1. **Agent browser-use** nhận prompt `_EXPLORATION_PROMPT`: không hoàn thành hành động người dùng thật, chỉ quan sát; yêu cầu tối thiểu ~15 URL khác nhau; mỗi trang tối đa 2 phần tử tương tác; cuối cùng `done()` với **một object JSON** đúng schema trong prompt (khớp cấu trúc `SiteMap`, nhưng **không** có `cleaned_html` trong output LLM).
2. **`register_new_step_callback` (`_on_new_step`):** mỗi bước agent, nếu **URL thanh địa chỉ thay đổi**, gọi `_extract_cleaned_html_from_session`: cây DOM enhanced → `HTMLSerializer` (browser-use) → chuỗi HTML “cleaned”.
3. **Giới hạn trùng layout:** `_accept_html_for_snapshots` gom các trang có HTML chuẩn hóa gần giống ( `SequenceMatcher`, ngưỡng `HTML_SIMILARITY_RATIO_THRESHOLD`); mỗi cluster giữ tối đa `MAX_SIMILAR_TEMPLATE_PAGES` snapshot.
4. **Parse kết quả LLM:** `history.final_result()` là **chuỗi** (thường là JSON SiteMap). `_parse_site_map` thử nhiều chiến lược; nếu thất bại → `_fallback_site_map`.
5. **Gắn HTML vào từng trang:** `_merge_snapshots_into_site_map`:
   - Với mỗi `ExploredPage` trong JSON agent, gán `cleaned_html` theo URL snapshot.
   - URL chỉ xuất hiện trong snapshot mà không có trong `explored_pages` của agent → thêm `ExploredPage` tổng hợp (`page_type='other'`, …).

**Hạn chế đã ghi trong code:** SPA đổi nội dung **không** đổi URL thì **không** có snapshot mới cho đến khi URL đổi.

### 2.3 Schema `SiteMap` / `ExploredPage` / `InteractiveElement`

Định nghĩa: `src/phase1/schemas.py`. Các model nội bộ dùng `extra='ignore'` (LLM có thể thêm field lạ, bị bỏ qua).

| Trường | Kiểu | Ý nghĩa |
|--------|------|---------|
| **`SiteMap.base_url`** | `str` | Gốc site; trong prompt thường bằng URL mục tiêu. |
| **`SiteMap.site_type`** | `str` | Nhãn thô: ví dụ `e-commerce`, `saas-dashboard`, … — dùng cho prompt task và map sang nhãn dataset ở Phase 2. |
| **`SiteMap.primary_interactions`** | `list[str]` | Các cụm động từ mô tả **việc user làm được** (search, add to cart, …). Generator bắt `task_type` phải bám vocabulary này. |
| **`SiteMap.explored_pages`** | `list[ExploredPage]` | Mỗi phần tử là một trang đã “catalog” trong JSON agent, sau đó có thể được enrich `cleaned_html`. |
| **`SiteMap.site_summary`** | `str` | 1–2 câu tóm tắt site. |
| **`ExploredPage.url`** | `str` | URL đầy đủ. |
| **`ExploredPage.title`** | `str \| None` | Tiêu đề tab/document nếu có. |
| **`ExploredPage.page_type`** | `str` | Nhãn tự do (home, product, …) — **không** phải enum cứng trong Pydantic. |
| **`ExploredPage.notable_content`** | `str` | Gợi ý nội dung nổi bật, ngắn. |
| **`ExploredPage.interactive_elements`** | `list[InteractiveElement]` | Tối đa vài phần tử gợi ý điều khiển. |
| **`ExploredPage.cleaned_html`** | `str` | Snapshot DOM đã serialize; **được điền sau** bởi explorer từ callback, không phải từ JSON thô của LLM. |
| **`InteractiveElement.element_type`** | `str` | button, link, form, input, … |
| **`InteractiveElement.text`** | `str \| None` | Nhãn hiển thị nếu có. |
| **`InteractiveElement.action_hint`** | `str` | Mô tả ngắn hành vi. |

File đĩa: `data/raw/{host}_{timestamp}_sitemap.json` (`site_map.model_dump_json(indent=2)` trong `pipeline._write_outputs`).

---

## 3. Tạo Task (Phase 1)

### 3.1 Vai trò

Task là **một mục tiêu người dùng có thể thực thi** trong Phase 2: mô tả bằng ngôn ngữ tự nhiên, URL bắt đầu, nhãn loại tương tác, ước lượng số bước.

### 3.2 Cơ chế trong code (`generator.generate_tasks`)

1. **Prompt `_GENERATION_PROMPT`:** đưa vào `base_url`, `site_type`, danh sách `primary_interactions`, và **toàn bộ SiteMap JSON** (với `cleaned_html` mỗi trang bị **cắt** tối đa `_MAX_CLEANED_HTML_PROMPT_CHARS` ký tự khi đưa vào prompt — bản đầy đủ vẫn nằm trong file sitemap).
2. **Khối dedup:** nếu có task cũ trên disk, chèn `_EXISTING_BLOCK_TEMPLATE` để LLM không lặp intent.
3. **Parse:** mảng JSON object; mỗi object phải validate thành `Task`. `url_hint` thiếu → fallback `site_map.base_url`.
4. **Dedup cục bộ:** `_dedup_tasks_by_description` (normalize lowercase + khoảng trắng).
5. **Refine (tùy chọn, mặc định bật):** `_REFINEMENT_PROMPT` — LLM rewrite từng task **giữ nguyên thứ tự và `id`**; nếu lỗi độ dài/id → bỏ qua refine.
6. **Ghi JSONL:** mỗi dòng một `Task.model_dump_json()` (strict schema).

### 3.3 Schema `Task`

| Trường | Kiểu | Ý nghĩa |
|--------|------|---------|
| **`id`** | `str` (uuid7) | Định danh ổn định; Phase 2 dùng làm `annotation_id` khi có. |
| **`description`** | `str` | Mục tiêu user + outcome; sau Phase 2 thành phần sau “Go to {url_hint} and …” trong `confirmed_task`. |
| **`url_hint`** | `str` | Trang bắt đầu hợp lý cho luồng đó. |
| **`task_type`** | `str` | Phải là động từ/ý trong `primary_interactions` (quy ước prompt, không enforce enum trong Pydantic). |
| **`estimated_steps`** | `int` | Ước lượng độ dài hành trình (prompt khuyến nghị 4–12 cho e-com phức tạp). |

`Task` dùng `extra='forbid'`: field lạ là lỗi validation.

### 3.4 `TaskList`

Chỉ dùng trong bộ nhớ khi orchestration trả về: `site_url` + `tasks`. Xuống disk chỉ có từng dòng `Task`.

---

## 4. Phase 2: Đầu vào và chuẩn bị lệnh agent

### 4.1 Đọc Task

- JSONL Phase 1: mỗi dòng parse linh hoạt (`json.loads`); lấy `id` → `annotation_id`, ghép lệnh:  
  `Go to {url_hint} and {description}` (`_task_instruction_from_phase1`).

### 4.2 Sitemap ghép stem

- File sitemap: cùng stem với file jsonl (`_sitemap_path_for_phase1_raw`).
- Đọc `site_type` → `_triplet_from_site_type` → ví dụ `e-commerce` → `("E-commerce", "Commerce", "Online shopping")`.
- Khi build record, override `website` / `domain` / `subdomain` nếu task dict có field đó (thường rỗng), nếu không thì dùng triplet từ sitemap, nếu vẫn trống thì suy ra từ URL cuối (`_domain_parts`).

---

## 5. “Raw trajectory” — hai nguồn thực tế

### 5.1 Browser-use: `AgentHistoryList`

Sau `await agent.run()`, đối tượng `history` có:

- Thuộc tính `history` (danh sách bước): mỗi bường có `model_output` (action LLM), `result` (kết quả thực thi), `state` (URL, tabs, screenshot path, interacted_element, …). Đây là **trajectory chính thức của thư viện**.
- `model_output.action`: danh sách action dạng dict một-key (`click`, `input`, `navigate`, `select_dropdown`, …).

**Không** có `dom_state` đầy đủ trong `state` lưu history — snapshot DOM chi tiết là ở **bước callback** (`BrowserStateSummary`).

Tham chiếu kiến trúc: `src/phase1/browser-use/browser_use/agent/views.py` (`AgentHistory`, `AgentHistoryList`), `browser_use/browser/views.py` (`BrowserStateHistory`).

### 5.2 Phase 2: `captured_pre_actions` (buffer)

Trong `_on_new_step(browser_state_summary, agent_output, step_number)`:

| Key | Nguồn | Ý nghĩa |
|-----|--------|---------|
| `step_number` | callback | Số bước từ agent. |
| `raw_html`, `cleaned_html` | `annotated_html_pair_from_dom_state(dom_state)` | Pseudo-HTML từ cây `SimplifiedNode`: raw có bbox + nhiều attribute; cleaned bỏ script/style/svg và lọc attribute. |
| `actions` | `_iter_action_dicts(agent_output)` | Các action dict của bước (có thể nhiều sub-action). |
| `pos_candidates`, `neg_candidates` | `_pos_neg_from_dom_state` | Positive: node trong `selector_map` tại `index` của action đầu tiên ≠ `done`; negative: tối đa 40 node khác, định dạng dataset (`_enhanced_dom_node_to_candidate_record`). |

Buffer này **không** nằm trong type `AgentHistoryList` — chỉ tồn tại trong RAM cho run hiện tại.

---

## 6. Chuyển từ history + buffer sang Trajectory JSONL (đã format)

Khớp slide *Raw Agent Response to Trajectory (Done)* — bốn ý: (1) chụp DOM trước bước, (2) chuẩn hóa operation, (3) pos/neg candidates, (4) append JSONL.

### 6.1 `_build_record(task, history, captured_pre_actions, annotation_id, overrides...)`

1. Lấy URL từ `history.urls()[-1]` hoặc từ token `http` trong task → tách `website`, `domain`, `subdomain` (`_domain_parts`), rồi áp override từ task row / sitemap.
2. Gọi `_build_actions(history, captured_pre_actions)`.
3. Trả về dict: `annotation_id`, `website`, `domain`, `subdomain`, `confirmed_task`, `action_reprs`, `actions`.

### 6.2 `_build_actions` — align từng bước với buffer

Với mỗi item trong `history.history` (trừ bước có action `done`):

1. **`step_number`** chỉ đếm các bước “thực” (bỏ `done`).
2. **`operation`:** `_normalize_operation` trên action đầu tiên của `model_output`:
   - Map tên tool → `CLICK` / `TYPE` / `SELECT` (mặc định còn lại → `CLICK`).
   - `original_op`: tên tool in hoa.
   - `value`: lấy từ `text` / `value` / `option` trong params nếu có.
3. **HTML + candidates:** ưu tiên hàng `pre_action_html[step_number - 1]` từ `captured_pre_actions` (đã flatten một dòng mỗi bước).
4. **Fallback:** nếu thiếu `backend_node_id` trong raw hoặc cleaned trống → `_extract_annotated_html_from_state(state)` (nếu `state` có `dom_state`); nếu vẫn thiếu → `_extract_html(state)` (các field chuỗi legacy); nếu không có pos/neg → `_extract_candidates(state)` từ `interacted_element` / `selector_map` / …
5. Sinh **`action_uid`** mới (uuid7) cho mỗi bước trong output.
6. **`action_reprs`:** chuỗi dạng `[tag] label -> OP` (`_build_action_repr`).

### 6.3 Schema Trajectory **sau format** (một dòng JSONL / một task)

| Trường | Ý nghĩa |
|--------|---------|
| **`annotation_id`** | `Task.id` từ Phase 1 nếu có; không thì uuid7 mới. |
| **`website`**, **`domain`**, **`subdomain`** | Nhãn nhóm dataset: ưu tiên field task → triplet từ `site_type` → suy ra từ hostname. |
| **`confirmed_task`** | Chuỗi lệnh đầy đủ đưa vào agent (đã ghép “Go to … and …”). |
| **`action_reprs`** | Danh sách mô tả từng bước ngắn gọn, đọc được. |
| **`actions`** | Danh sách object bước — chi tiết dưới đây. |

**Mỗi phần tử `actions[]`:**

| Trường | Ý nghĩa |
|--------|---------|
| **`action_uid`** | Id bước trong dataset. |
| **`raw_html`** | Pseudo-HTML (thường có DOCTYPE HTML 4 transitional ở đầu) với attribute phong phú + bbox. |
| **`cleaned_html`** | Pseudo-HTML rút gọn semantic. |
| **`operation`** | `{ original_op, value, op }` với `op ∈ {CLICK, TYPE, SELECT}` theo mapping Phase 2. |
| **`pos_candidates`** | 0–1 (hoặc có thể nhiều trong đường fallback) object: `tag`, `attributes` (JSON string), `backend_node_id`, và với positive có `is_original_target`, `is_top_level_target`. |
| **`neg_candidates`** | Tối đa 40 entry tương tự (không bắt buộc có cờ positive). |

**Ý nghĩa ứng viên (path chính):** `attributes` là JSON string chứa `bounding_box_rect`, thuộc tính DOM chuẩn hóa key (ví dụ `aria_label`), `is_clickable`, marker `data_pw_testid_buckeye_candidate` — phục vụ alignment với các file test/domain mẫu trong repo.

---

## 7. Đối chiếu nhanh slide vs implementation

| Nội dung slide | Trong code |
|----------------|------------|
| SiteMap fields | `src/phase1/schemas.py` `SiteMap`, `ExploredPage` |
| Task fields | `schemas.py` `Task` |
| Raw trajectory = history + captured_pre_actions | Runtime: `history` từ `agent.run()` + list append trong `_on_new_step`; merge tại `_build_actions` |
| 4 bước processing | `_on_new_step` → `_normalize_operation` → `_pos_neg_from_dom_state` / `_extract_candidates` → `_save_jsonl` |

---

## 8. File tham chiếu

| Chủ đề | Đường dẫn |
|--------|-----------|
| SiteMap models | `src/phase1/schemas.py` |
| Explorer + HTML snapshot + merge | `src/phase1/explorer.py` |
| Task generation + refine | `src/phase1/generator.py` |
| Ghi JSONL + sitemap | `src/phase1/pipeline.py` |
| Trajectory + callback + format | `src/phase2/main.py` |
| Agent history types (vendor) | `src/phase1/browser-use/browser_use/agent/views.py`, `browser_use/browser/views.py` |

---

*Tài liệu phản ánh trạng thái code tại thời điểm tạo; nếu đổi prompt, ngưỡng dedup HTML, hoặc mapping operation, cần cập nhật các mục tương ứng.*
