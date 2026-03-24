# ChatKBQA Notes

> **TL;DR:** ChatKBQA = **generate-then-retrieve**. Fine-tune open-source LLM để sinh logical form skeleton trước, sau đó **ground** entity/relation phrases về đúng KB IDs qua unsupervised phrase-level retrieval.

---

## 1. Task Overview: Knowledge Base Question Answering (KBQA)

**Knowledge Base Question Answering (KBQA)** là bài toán trả lời câu hỏi ngôn ngữ tự nhiên dựa trên các sự kiện được lưu trữ trong một knowledge base (KB) quy mô lớn như Freebase, Wikidata hoặc DBpedia.

Một KB thường được biểu diễn dưới dạng **knowledge graph (KG)** gồm các triple:

```
(head entity, relation, tail entity)
```

Ví dụ:
- `(Barack Obama, place_of_birth, Honolulu)`
- `(Justin Bieber, profession, Singer)`

**Hai thách thức cốt lõi:**

| Thách thức | Mô tả |
|---|---|
| **Knowledge Retrieval** | Xác định entities, relations, hoặc subgraph liên quan từ KB |
| **Semantic Parsing** | Chuyển NL question → logical form có thể thực thi trên KB (S-expression, SPARQL) |

---

## 2. Background: Các phương pháp KBQA trước đây

### 2.1 Ba nhóm phương pháp KBQA

#### (a) IR-based Methods

- **Cơ chế:** Retrieve trực tiếp các triples/text/subgraph từ KB, suy luận câu trả lời từ evidence đã retrieve.
- **Kỹ thuật:** Named Entity Recognition (NER), Entity Linking (EL), Subgraph Retrieval.
- **Đại diện:** KV-Mem, PullNet, NSM+h, TransferNet, Subgraph Retrieval.

#### (b) SP-based Methods

- **Cơ chế:** Dịch câu hỏi thành logical form có thể thực thi (SPARQL, S-expression, query graph).
- **Step-wise:** Xây dựng query graph từng bước — VD: STAGG, QGG, UniKGQA. Tốt nhưng pipeline phức tạp.
- **Seq2seq:** Dùng encoder-decoder như T5 sinh toàn bộ S-expression, convert sang SPARQL — VD: CBR-KBQA, DecAF, GMT-KBQA, TIARA.

#### (c) LLM-based Methods

- **Cơ chế:** Dùng reasoning ability của LLMs lớn (ChatGPT, GPT-4) để trả lời, thường retrieve từ KG từng bước.
- **Hạn chế:** Không fine-tune được (closed-source), khó sinh logical form chính xác vì không nắm cấu trúc KB qua prompting.
- **Đại diện:** StructGPT, Pangu, ToG (Think-on-Graph).

---

### 2.2 Ba vấn đề của phương pháp KBQA cũ

**(i) Low retrieval efficiency**
Identify entity spans từ NL question trước, rồi mới entity/relation retrieval. Vì cấu trúc NL rất khác cấu trúc KB, cần nhiều dedicated models (NER, EL, relation retriever, subgraph retriever) — không hiệu quả.

**(ii) Retrieval errors hurt semantic parsing**
Nhiều SP-based methods đưa retrieved triples vào input của seq2seq model cùng câu hỏi. Nếu retrieved triples sai/nhiễu → mislead parser. Nếu retrieve quá nhiều triples → context quá dài → performance giảm.

**(iii) Overly complex pipelines**
Phân rã KBQA thành quá nhiều sub-tasks → pipeline dài và dễ vỡ → khó reproduce, khó migrate sang dataset/KB mới, error propagation qua các bước.

---

## 3. Kiến trúc ChatKBQA: Generate-then-Retrieve Framework

> **Ý tưởng cốt lõi:** ChatKBQA đảo ngược pipeline truyền thống. Thay vì retrieve trước rồi generate, ChatKBQA **GENERATE** logical form skeleton trước (dùng fine-tuned LLM), sau đó mới **RETRIEVE** để ground entities/relations về đúng KB IDs.
>
> **Phân công lao động rõ ràng:** LLM làm tốt nhất việc hiểu semantic structure → sinh logical form. Retrieval làm tốt nhất việc map phrase → exact KB symbol.

---

### 3.1 Tổng quan luồng hoạt động (Figure 3)

```
[INPUT]   Natural Language Question
    ↓
[STEP 1]  Efficient Fine-Tuning on LLMs
          Fine-tune open-source LLM với instruction tuning trên cặp (NL Question, Logical Form)
    ↓
[STEP 2]  Logical Form Generation (Beam Search)
          Fine-tuned LLM sinh candidate logical forms (S-expression).
          Beam search tạo nhiều ứng viên.
    ↓
[STEP 3]  Unsupervised Entity Retrieval
          Mỗi entity phrase → tính similarity với KB entity set → chọn top-k
    ↓
[STEP 4]  Unsupervised Relation Retrieval
          Mỗi relation phrase → tính similarity với candidate relations
          trong neighborhood của entity đã retrieve → chọn top-k
    ↓
[STEP 5]  Convert to SPARQL
          Logical form đã ground → convert sang SPARQL query
    ↓
[OUTPUT]  Execute SPARQL on KB → Final Answer Set
          (kèm reasoning path có thể diễn giải)
```

---

### 3.2 Module 1: Efficient Fine-Tuning on Open-source LLMs

Đây là bước tiền xử lý trước inference. Mục tiêu: dạy LLM khả năng **semantic parsing** — dịch NL question → logical form.

#### 3.2.1 Chuẩn bị dữ liệu huấn luyện (Instruction Fine-Tuning Data)

```json
{
  "instruction": "Generate a Logical Form query that retrieves the information corresponding to the given question.",
  "input": "Question: { what is the name of justin bieber brother }",
  "output": "( AND ( JOIN [ people, person, gender ] [ Male ] ) ( JOIN (R [ people, sibling relationship, sibling ] ) (JOIN (R [ people, person, sibling s ] ) [ Justin Bieber ] ) ) )"
}
```

> **Lưu ý quan trọng:** Entity IDs (VD: `m.06w2sn5`) được **thay thế** bằng entity labels (VD: `[Justin Bieber]`) để LLM hiểu được ngữ nghĩa thay vì học ID vô nghĩa.

#### 3.2.2 Parameter-Efficient Fine-Tuning (PEFT)

ChatKBQA dùng PEFT thay vì full fine-tuning để giảm chi phí tính toán, vì KBQA datasets nhỏ hơn nhiều so với kích thước LLM.

| Phương pháp | Mô tả |
|---|---|
| **LoRA** | Low-Rank Adaptation — thêm ma trận low-rank vào weight. Chỉ train thêm lượng nhỏ parameters. **Best performance** theo ablation study. |
| **QLoRA** | Quantized LoRA — kết hợp LoRA với quantization để giảm thêm memory footprint. |
| **P-Tuning v2** | Thêm trainable continuous prompts vào embedding layer, bi-level optimization. Kém hơn LoRA theo thực nghiệm. |
| **Freeze** | Đóng băng hầu hết layers, chỉ fine-tune một phần nhỏ. Nhanh nhưng kết quả kém. |

#### 3.2.3 Các LLM được hỗ trợ

- **Llama-2-7B / Llama-2-13B** (Meta AI) — Best results: 7B cho WebQSP, 13B cho CWQ
- **ChatGLM2-6B** (Tsinghua University) — bilingual Chinese-English
- **Baichuan2-7B / Baichuan2-13B** — multilingual, competitive

> **Tại sao không dùng ChatGPT/GPT-4?**
> Theo ablation (Figure 4c, Table 2): ChatGPT/GPT-4 (zero-shot) không sinh được logical form chuẩn vì không fine-tune được → không học được cấu trúc KB phức tạp qua prompting. EM rất thấp → retrieval phase tiếp theo thất bại.
> T5/Flan-T5 (seq2seq): EM chỉ ~10%, thấp hơn nhiều so với Llama-2-7B (~63%) dù skeleton match tốt.

---

### 3.3 Module 2: Logical Form Generation by Fine-tuned LLMs

Bước đầu tiên trong inference pipeline. Fine-tuned LLM nhận NL question và sinh **candidate logical forms** (S-expression với entity labels, chưa phải KB IDs).

#### 3.3.1 Quá trình sinh logical form

- LLM nhận instruction + câu hỏi → sinh S-expression với entity labels và relation phrases
- Entity labels: `[Ken Barlow]`, `[Coronation Street]` (labels, không phải IDs)
- Relation phrases: `[tv, regular tv appearance, actor]` (multi-level relation names)

**Ví dụ cụ thể (từ Figure 3):**

```
Question: "Who plays Ken Barlow in Coronation Street?"

Generated Logical Form:
(JOIN (R [tv, regular tv appearance, actor])
      (AND (JOIN [tv, regular tv appearance, character] [Ken Barlow])
           (JOIN (R [tv, tv program, regular cast]) [Coronation Street])))
```

→ Skeleton đúng, entity/relation là phrases gần với ground truth về mặt ngữ nghĩa.

#### 3.3.2 Beam Search

Thay vì chỉ sinh một logical form (greedy decoding), ChatKBQA dùng beam search để tạo tập candidate logical forms **C**.

| Metric | Kết quả |
|---|---|
| Exact Match (EM) | ~63% samples khớp hoàn toàn ground truth |
| Beam Match (BM) | ~74% samples: candidates chứa ít nhất một logical form đúng |
| Skeleton Match (SM) | ~91% samples: candidates chứa đúng skeleton |

Ablation: beam size lớn hơn → performance tốt hơn (WebQSP: beam=15, CWQ: beam=8).

#### 3.3.3 Tại sao không retrieve trước rồi generate? (RQ3)

> **Thực nghiệm (Table 2):** Đưa retrieved triples vào input của LLM TRƯỚC khi generate → **GIẢM** performance:
> - Retrieved triples chứa thông tin sai/nhiễu → mislead LLM
> - Context dài hơn → catastrophic forgetting câu hỏi gốc
> - EM giảm từ 63.5% (no retrieval) xuống 53.1% (Top10 retrieval — worst case)
>
> **Kết luận:** LLM đã học được schema của entities/relations qua fine-tuning → không cần retrieval hỗ trợ lúc generation.

---

### 3.4 Module 3: Unsupervised Retrieval for Entities & Relations

Đây là **Retrieval Phase** — bước ground các entity/relation phrases trong logical form về đúng KB IDs. Toàn bộ retrieval không cần supervision (unsupervised).

#### 3.4.1 Entity Retrieval

Với mỗi entity phrase `e` trong logical form `F`:

1. Tính similarity: `SimiEntities(e, e')` với từng entity `e'` trong KB entity set `E`
2. Chọn top-`ke` candidates vượt threshold `te` → entity list `elist`
3. Permute: hoán vị các entity ở từng position → tập `Flist`
4. Chọn top-`k1` logical forms theo combined probability → `C'` (updated candidates)

**Ví dụ (từ Figure 3):**

```
Entity phrases: [Ken Barlow], [Coronation Street]

Top candidates:
  [Ken Barlow]        → m.015lwh  (Ken Barlow,    98.01%)
                        m.07_n0v  (Ray Langton,    0.64%)
  [Coronation Street] → m.01_2n   (Coronation Street, 98.01%)

→ Sau retrieval: [Ken Barlow] → m.015lwh, [Coronation Street] → m.01_2n
```

#### 3.4.2 Relation Retrieval

Sau entity retrieval, với mỗi relation phrase `r` trong `F ∈ C'`:

1. **Không search toàn bộ KB** — chỉ tìm trong **neighborhood** của entity set `E_F` đã retrieve → thu hẹp search space đáng kể
2. Tính similarity: `SimiRelations(r, r')` với candidate relations từ neighborhood
3. Chọn top-`kr` candidates vượt threshold `tr` → relation list `rlist`
4. Permute + chọn top-`k2` → `C''` (final candidates)

**Ví dụ (từ Figure 3):**

```
Relation phrases: [tv, regular tv appearance, actor]
                  [tv, regular tv appearance, character]
                  [tv, tv program, regular cast]

Top candidates (95.72%):
  tv.regular_tv_appearance.actor
  tv.regular_tv_appearance.character
  tv.tv_program.regular_cast

→ Final grounded logical form:
(JOIN (R tv.regular_tv_appearance.actor)
      (AND (JOIN tv.regular_tv_appearance.character m.015lwh)
           (JOIN (R tv.tv_program.regular_cast) m.01_2n)))
```

#### 3.4.3 Các phương pháp retrieval được hỗ trợ

| Phương pháp | Loại | Mô tả |
|---|---|---|
| **SimCSE** | Dense | Simple Contrastive Learning of Sentence Embeddings. **Best performance** theo experiments. |
| **Contriever** | Dense | Unsupervised dense retrieval với contrastive learning trên passage embeddings. Competitive. |
| **BM25** | Lexical | Probabilistic lexical retrieval (TF-IDF variant). Đơn giản, không cần model embedding. Kết quả thấp hơn. |

#### 3.4.4 Tại sao retrieval từ logical form hiệu quả hơn từ NL question?

Theo Figure 4(d): **AG-R** (After Generation Retrieval) hiệu quả hơn **NL-R** (từ NL question) với cả ER và RR:

- **ER:** LLM đã identify entity boundaries rõ ràng trong logical form → retrieval tập trung hơn
- **RR:** Relations thường implicit trong NL question → khó xác định boundaries → AG-R cải thiện nhiều hơn ER

---

### 3.5 Module 4: Interpretable Query Execution

Bước cuối: duyệt qua danh sách `C''` theo thứ tự, convert từng logical form `F` sang SPARQL query `q = Convert(F)`, thực thi `q` trên KB cho đến khi tìm được query hợp lệ đầu tiên.

```
A = Execute(q|K)  →  final answer set
```

- Kèm theo: complete reasoning path dưới dạng SPARQL query → **interpretable**
- Nếu không có query nào hợp lệ → trả về ∅

**Error analysis (Appendix H) — nguồn gốc lỗi trên WebQSP test set:**

| Loại lỗi | Tỉ lệ | Nguyên nhân |
|---|---|---|
| Logical form skeleton error | 40.10% | LLM sinh sai cấu trúc (thiếu diversity trong train set) |
| Entity retrieval error | 27.17% | Skeleton đúng nhưng retrieve sai KB entity |
| Relation retrieval error | 19.48% | Skeleton + entity đúng nhưng retrieve sai relation |
| SPARQL conversion error | 13.26% | Logical form đúng nhưng convert/execute thất bại |

---

## 4. Preliminaries: Các định nghĩa hình thức

### 4.1 Knowledge Base

```
K = {(s, r, o) | s ∈ E, r ∈ R, o ∈ E ∪ L}
```

- `s`: subject (entity), VD: `e.id = "m.0fm2h"`, `e.label = "Benjamin Netanyahu"`
- `r`: relation (predicate), VD: `r = "government.government_position_held.appointed_by"`
- `o`: object (entity hoặc literal)

### 4.2 Logical Form (S-expression)

| Operator | Cú pháp | Ý nghĩa |
|---|---|---|
| **JOIN** | `(JOIN r o)` | `(?, r, o)` — one-hop query hướng thuận |
| **JOIN (R ...)** | `(JOIN (R r) s)` | `(s, r, ?)` — one-hop query hướng ngược |
| **AND** | `(AND E1 E2)` | Intersection của hai entity sets |
| **COUNT** | `(COUNT E1)` | Đếm số phần tử trong E1 |
| **ARGMAX** | `(ARGMAX E1 r)` | Chọn entity có giá trị lớn nhất theo relation r |
| **ARGMIN** | `(ARGMIN E1 r)` | Chọn entity có giá trị nhỏ nhất theo relation r |
| **GT/GE/LT/LE** | `(GT E1 l)` ... | Comparison operators |

### 4.3 Problem Statement

Cho câu hỏi `Q` và KB `K`, KBQA thực hiện 3 bước:

1. **Semantic Parsing:** `F = Sp(Q)` — Chuyển NL question thành logical form
2. **Query Conversion:** `q = Convert(F)` — Chuyển logical form thành SPARQL
3. **Execution:** `A = Execute(q|K)` — Thực thi SPARQL trên KB → answer set

---

## 5. Datasets & Thực nghiệm

### 5.1 Hai benchmark datasets (đều dùng Freebase KB)

| Metric | WebQSP | CWQ (ComplexWebQuestions) |
|---|---|---|
| #Questions | 4,737 | 34,689 |
| Train / Val / Test | 3,098 / — / 1,639 | 27,639 / 3,519 / 3,531 |
| LF Skeletons | 34 | 174 |
| Entities | 2,461 | 11,422 |
| Relations | 628 | 845 |
| Độ khó | Đơn giản, mostly 1-2 hop | Phức tạp, multi-hop, compositional |

### 5.2 Kết quả chính (Table 1)

ChatKBQA đạt **SOTA** trên cả hai datasets. Cải thiện so với best baseline:

- **WebQSP:** F1 79.8, Hits@1 83.2, Acc 73.8 (không dùng oracle entity linking)
- **CWQ:** F1 77.8, Hits@1 82.7, Acc 73.3

Best setup:
- WebQSP: **Llama-2-7B + LoRA + SimCSE** (beam=15)
- CWQ: **Llama-2-13B + LoRA + SimCSE** (beam=8)

### 5.3 Evaluation Metrics

- **F1 score:** Coverage của tất cả correct answers
- **Hits@1:** Single top-ranked answer correctness
- **Accuracy (Acc):** Strict exact-match accuracy

---

## 6. Đặc điểm Plug-and-Play

ChatKBQA có thể thay thế linh hoạt ba thành phần độc lập:

| Component | Các lựa chọn |
|---|---|
| **LLM** | Llama-2-7B/13B, ChatGLM2-6B, Baichuan2-7B/13B |
| **Fine-tuning method** | LoRA, QLoRA, P-Tuning v2, Freeze |
| **Retrieval method** | SimCSE, Contriever, BM25 |

Khi LLMs và methods upgrade → KBQA performance tiếp tục cải thiện mà không cần redesign pipeline (Table 3).

---

## 7. Hạn chế & Hướng nghiên cứu tương lai

### 7.1 Phân tích lỗi

Xem lại bảng Error Analysis ở Mục 3.5 — skeleton error vẫn là nguồn lỗi lớn nhất (40.10%).

### 7.2 Hướng phát triển tương lai

- **Training set design:** Graph sampling từ KG để tạo training data đa dạng; maximize coverage với ít data nhất
- **Complex question decomposition:** Dùng Chain-of-Thought (CoT) hoặc Agent để break down câu hỏi phức tạp thành sub-questions đơn giản hơn
- **Multi-language graph query support:** Mở rộng sang Cypher (Neo4j) và KBs ngoài Freebase (Wikidata, DBpedia)
- **Domain-specific applications:** Medical, finance, telecom — build KB trước với UIE/LLM extraction, rồi fine-tune ChatKBQA

---

## 8. Tóm tắt & Đánh giá

**ChatKBQA** là generate-then-retrieve framework cho KBQA. Framework fine-tune open-source LLM để dịch NL question thành S-expression skeleton, sau đó dùng unsupervised phrase-level retrieval để ground entity/relation phrases về đúng KB IDs. Logical forms đã ground được convert sang SPARQL và thực thi trên KB để trả về câu trả lời có thể diễn giải được. So với các phương pháp KBQA trước, ChatKBQA: (1) giảm độ phức tạp pipeline, (2) tránh noise từ early retrieval, (3) phân tách rõ ràng giữa semantic parsing và knowledge grounding, (4) đạt SOTA trên WebQSP và CWQ.

**Điểm mạnh:**
- Ý tưởng đơn giản, elegant — generate trước, retrieve sau
- Plug-and-play: dễ upgrade components khi có LLM/retriever mới
- Interpretable: SPARQL path rõ ràng, dễ debug
- SOTA performance trên hai standard benchmarks

**Điểm yếu & câu hỏi mở:**
- Phụ thuộc vào chất lượng fine-tuning data — skeleton error vẫn chiếm 40%
- Entity retrieval với KB quy mô hàng chục triệu entities vẫn tốn kém `O(b·ne·E)`
- Chưa test trên KBs ngoài Freebase (Wikidata, DBpedia)
- Complex multi-hop questions vẫn là thách thức lớn

---

*ChatKBQA — ACL 2024 Findings | Luo et al., BUPT & NTU*
