### Tổng quan dự án

**Mục tiêu chính**
- **Xây dựng pipeline web agent 2 tầng**:
  - **LLM explorer**: dùng LLM/agent mạnh (AgentTrek, WebTactiX, …) để tự khám phá website, hiểu cấu trúc UI, thu thập screens + transitions và sinh ra danh sách tác vụ người dùng (tasks).
  - **SLM agent**: dùng dữ liệu trajectories thu được để huấn luyện một **SLM nhỏ, rẻ, chạy nhanh** cho production, có thể tự thực thi các tác vụ web (điền form, mua hàng, áp mã giảm giá, …) mà không cần LLM lớn.

---

### Workflow tổng thể

```text
LLM Explorer (AgentTrek, WebTactiX, …) → Adapter → Data (Trajectories) → Training → SLM Agent (Production)
```

---

### Phase & Input/Output

#### Phase 1 – Offline Data Collection (LLM Explorer)

- **Mục tiêu**: Dùng LLM-based explorer để sinh dữ liệu tương tác trên website.
- **Cách làm (logic chính)**:
  - Duyệt website theo **BFS**:
    - Mỗi screen: LLM đọc DOM + text → sinh **list action candidates**.
    - Agent thực thi từng action:
      - Nếu sang screen mới → lưu `screen` + `transition (from_screen → action → to_screen)`.
      - Sau đó **quay lại** screen cũ để chạy các action còn lại.
    - Hết một “tầng screen” → nếu không có screen mới thì dừng explore.
- **Input**:
  - URL/web cần explore và (tuỳ explorer) mô tả task tổng quát, ví dụ: `"book a flight from NYC to LA"`.
- **Output**:
  - Log thô theo format riêng của explorer, ví dụ:
    - `data/raw/<explorer>/<task>.json`
  - Mỗi step chứa: `observation` (url, html/text, clickable elements, *optional screenshot*), `action`, `next_observation`, `success`, reward, …

> Ghi chú: Schema đã có field `screenshot` nhưng hiện **chưa implement capture**, nên field này luôn `null`. Điều này **không ảnh hưởng** đến các phase sau vì LLM synthesis hiện chỉ dùng text + DOM.

---

#### Phase 2 – Data Conversion (Adapter)

- **Mục tiêu**: Chuẩn hoá dữ liệu từ nhiều loại explorer khác nhau về **một unified trajectory format**.
- **Input**:
  - File log thô từ Phase 1, ví dụ: `data/raw/webtactix/<task>.json`.
- **Xử lý**:
  - Mỗi explorer có một **adapter** riêng (ví dụ `WebTactiXAdapter`) để:
    - `parse_state(raw_state)` → chuẩn hoá về `State` chung:
      - `url`, `html`/`visible_text`, `interactive_elements`.
    - `parse_action(raw_action)` → chuẩn hoá về `Action` chung:
      - `type` (CLICK, TYPE, NAVIGATE, …), `target` (selector/descriptor), `value` (text cần nhập, …).
- **Output**:
  - Unified trajectories, ví dụ:
    - `data/trajectories/<explorer>/<task>_traj_0.json`
  - Cấu trúc chung: `steps[]` (state, action, next_state, reward, meta), `task`, `success`, `total_reward`.

---

#### Phase 3 – Data Cleaning & Task Synthesis/Validation

**3.1 Cleaning trajectories**

- **Mục tiêu**: Đảm bảo dữ liệu sạch trước khi train.
- **Input**: `data/trajectories/...`
- **Xử lý**:
  - Loại bỏ trajectories lỗi, thiếu field, quá ngắn.
  - Check định dạng state/action, số bước tối thiểu, trường bắt buộc, success flag.
- **Output**:
  - File cleaned: `data/cleaned/<task>_traj_0.json`.

**3.2 Task synthesis & validation (quan trọng cho project này)**

- **Mục tiêu**: Từ graph screen + action transitions, LLM sinh ra **danh sách user tasks** có ý nghĩa.
- **Input**:
  - Tập screens & transitions thu được sau explore:
    - Mỗi screen: `list action candidates`.
    - `list transitions`: screen trước + action để đến screen hiện tại.
- **Xử lý**:
  - LLM đọc cấu trúc UI + đường đi thực tế → đề xuất các task ở góc nhìn user, kèm các bước logic.
- **Output**:
  - File validated tasks, ví dụ:
    - `data/tasks/localhost_7770/validation/validated_tasks.json`
  - Ví dụ task hiện có:
    - `View Item Details`
    - `Manage Wish List`
    - `Filter Products by Rating`
    - `Compare Products`
    - `Apply Coupon Code`
  - Mỗi task có: `description`, `steps[]` (step 1: vào homepage, step 2: tìm sản phẩm, step 3: click “View Details”, …), `category`, `confidence`, `metadata.phase = "Phase 3 - Task Validation"`.

---

#### Phase 4 – Training (SLM)

- **Mục tiêu**: Dùng trajectories đã được clean để huấn luyện một **SLM** (ví dụ gpt2/distilgpt2/phi-2).
- **Input**:
  - `data/cleaned/` và `config/training.yaml`.
- **Xử lý**:
  - Tokenize state + action theo schema chuẩn.
  - Train nhiều epoch, log loss, lưu checkpoints.
- **Output**:
  - `checkpoints/model_epoch_*.pt` + training logs.

---

#### Phase 5 – Evaluation

- **Mục tiêu**: Đánh giá SLM agent trên các môi trường cụ thể (form booking, checkout, …).
- **Input**:
  - Checkpoint model + `config/eval.json`.
- **Output**:
  - `results/eval_results.json` với các chỉ số: success rate, avg reward, avg steps.

---

#### Phase 6 – Production Deployment

- **Mục tiêu**: Đưa SLM agent vào chạy **online** trên browser thật (Playwright).
- **Input**:
  - Model đã train, encoder (StateEncoder), browser controller (Playwright).
- **Output**:
  - Agent chạy được episode thực tế trên web, lưu trajectory để phân tích & active learning.

---

### Tiến độ hiện tại

- **Phase 1 – Exploration / Screen Understanding**:
  - Đã implement logic BFS explore theo screen.
  - LLM đã sinh được **list action candidates** cho từng screen.
  - Agent có thể thực thi action và ghi lại transition (từ/phân tích trong `description.md`).
- **Phase 3 – Task Synthesis & Validation**:
  - Đã có file `validated_tasks.json` với nhiều task e‑commerce (xem chi tiết sản phẩm, wishlist, filter theo rating, so sánh sản phẩm, áp coupon, …).
  - Metadata thể hiện rõ đang ở: **"Phase 3 - Task Validation"**.
- **Các phase Training/Eval/Production**:
  - Đã được thiết kế rõ trong `docs/WORKFLOW.md`, có command và cấu hình mẫu.
  - Có thể kích hoạt khi chất lượng dữ liệu và grounding đủ tốt.

Tóm lại: **đi sâu nhất hiện tại là Phase 1 (exploration + action execution) và Phase 3 (task synthesis/validation).**

---

### Vấn đề chính & rủi ro hiện tại

#### 1. Grounding action → DOM element (lỗi trọng tâm ở bước 2 – Action Execution)

- **Hiện tượng**:
  - LLM sinh action description hợp lý (ngữ nghĩa đúng).
  - Agent khi thực thi **không map được** mô tả đó vào element cụ thể trong DOM:
    - Click sai chỗ, không tìm được element → action fail.
  - Hệ quả:
    - Tỷ lệ thành công không ổn định: có site đi được 7–8 screens, có site fail ngay ở trang home.
    - Transition graph bị **thiếu cạnh** → làm task synthesis kém chất lượng, giảm độ bao phủ của tác vụ.
- **Nguyên nhân chính**:
  - Mô tả hành vi quá “semantic”, thiếu **định danh cứng** (selector cụ thể, index, bounding box, id,…).
  - DOM có nhiều element tương tự (nhiều nút/đường dẫn giống nhau).
  - LLM (lúc sinh action) và agent (lúc thực thi action) **không chia sẻ chung hệ toạ độ** cho element.
  - Lỗi cốt lõi: **semantic-action → element grounding mismatch**.

#### 2. Grounding hint – đã thử nhưng chưa ổn

- Đã bổ sung **grounding hint** trong output của LLM:
  - Ví dụ:
    - Action: Click "Add to Cart"
    - Hint: `button text contains "Add", role=button, near product title`
- Kết quả:
  - Có cải thiện, nhưng vẫn không đủ ổn định cross-site → chưa giải quyết triệt để bài toán grounding.

#### 3. Screenshot – “issue” nhưng không phải blocker

- Schema `Screen` có field `screenshot: Optional[str]` nhưng:
  - `BrowserSession.snapshot()` chưa chụp screenshot.
  - `GenericWebEnv.observe()` không trả về key `screenshot`.
  - Khi tạo `Screen`, code đọc `obs.get('screenshot')` → luôn `None`.
- **Kết luận**:
  - Đây là **thiết kế có chủ ý**: screenshot được coi là optional, không dùng trong Phase 2/3.
  - Không gây lỗi runtime, không làm hỏng dữ liệu cần thiết (URL, text, DOM vẫn đầy đủ).
  - Có thể bổ sung sau cho mục đích:
    - Visual debugging / demo.
    - Visual validation ở giai đoạn sau.

---

### Hướng cải thiện/next steps (để trao đổi với mentor)

- **Cải thiện grounding**:
  - Ép LLM sinh thêm **anchor cứng** (CSS/XPath/index/bbox/id) song song với mô tả semantic.
  - Thiết kế một lớp **element id ổn định** được share giữa:
    - Bước LLM propose action.
    - Bước agent execution.
  - Có thể sử dụng chiến lược **element ranking**: LLM/SLM chấm điểm candidate elements dựa trên context, thay vì chỉ matching rule-based.
- **Nâng chất lượng task synthesis**:
  - Khi grounding tốt hơn, transition graph dày hơn → LLM sẽ sinh được nhiều task đa dạng và chính xác hơn.
- **Cân nhắc thêm screenshot (low priority)**:
  - Dùng cho debugging & demo, không bắt buộc cho core pipeline.

---

### TL;DR cho buổi present

- **Project làm gì?**
  - Xây một pipeline để **dùng LLM mạnh khám phá web & sinh dữ liệu**, từ đó train ra một **SLM nhỏ chạy web task trong production**.

- **Workflow?**
  - Explorer (LLM) → Adapter → Trajectories → Cleaning + Task Synthesis → Training → Evaluation → SLM Agent (Production).

- **Đang làm tới đâu?**
  - Đã có exploration theo screen, sinh action candidates, ghi transition, và sinh + validate được một số user tasks thực tế (view detail, wishlist, áp coupon, …).
  - Thiết kế cho training/eval/prod đã rõ ràng.

- **Vấn đề chính?**
  - **Grounding action → DOM element chưa ổn định**, khiến explore chết sớm, transition graph mỏng → hạn chế chất lượng task & dữ liệu train.
