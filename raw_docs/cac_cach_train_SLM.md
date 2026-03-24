# Các Cách Huấn Luyện Mô Hình AI Nhỏ Cho Web Agent

> **Người trình bày:** [Tên bạn]
> **Mục đích:** Tóm tắt các phương pháp huấn luyện AI được nghiên cứu cho thesis

---

## Slide 1 — Bối Cảnh: Tại Sao Cần Huấn Luyện Lại?

**Vấn đề hiện tại:**

Các mô hình AI lớn như GPT-4 rất thông minh, nhưng:

- 🐢 **Chậm** — phải gọi lên máy chủ nước ngoài, mỗi hành động mất vài giây
- 💸 **Đắt** — mỗi lần dùng phải trả tiền theo lượt gọi API
- 🌐 **Phụ thuộc mạng** — không hoạt động được offline

**Giải pháp của đề tài:**

Dùng AI lớn để **dạy** một mô hình nhỏ hơn, sau đó chỉ cần chạy mô hình nhỏ đó trong thực tế — nhanh hơn, rẻ hơn, không cần kết nối liên tục.

> 💡 **Hình ảnh tương tự:** Giống như một giáo viên giỏi (AI lớn) soạn tài liệu, rồi học sinh (AI nhỏ) tự học từ tài liệu đó — không cần giáo viên có mặt mỗi lúc làm bài.

---

## Slide 2 — Tổng Quan Pipeline Của Đề Tài

```
[AI Lớn (GPT-4, Claude)]
        ↓
   Khám phá website
   Ghi lại thao tác
        ↓
[Tạo dữ liệu huấn luyện]
   Tổng hợp task
   Kiểm tra hợp lệ
        ↓
[Huấn luyện mô hình nhỏ (SLM)]
        ↓
[Mô hình nhỏ tự vận hành website]
```

**Giải thích từ viết tắt:**
- **SLM** (Small Language Model) = Mô hình ngôn ngữ nhỏ — AI thu gọn có thể chạy trên máy tính thường
- **LLM** (Large Language Model) = Mô hình ngôn ngữ lớn — AI mạnh như GPT-4, Claude
- **Pipeline** = Quy trình xử lý tuần tự từng bước

---

## Slide 3 — Phương Pháp 1: Học Bắt Chước (Behavioral Cloning)

### 🎯 Ý tưởng chính
Cho mô hình nhỏ xem **hàng trăm ví dụ** về cách AI lớn thao tác trên website, rồi học theo.

### 🍳 Hình ảnh tương tự
> Giống như học nấu ăn bằng cách xem video — xem đủ nhiều lần, bạn tự biết làm theo.

### ⚙️ Cách hoạt động
1. AI lớn (GPT-4) thực hiện các task trên website → ghi lại từng bước
2. Chỉ giữ lại các lần **thành công**
3. Dùng dữ liệu đó để huấn luyện mô hình nhỏ bằng **SFT**

**Giải thích từ viết tắt:**
- **SFT** (Supervised Fine-Tuning) = Tinh chỉnh có giám sát — kiểu học có đáp án mẫu, giống học sinh làm bài có đáp án để đối chiếu

### 📊 Đánh giá
| | |
|---|---|
| Độ khó triển khai | ⭐ Dễ |
| Chi phí phần cứng | 1 GPU thông thường (~8–16 GB VRAM) |
| Thời gian train | Vài giờ |
| Dữ liệu cần | ~100–1.000 ví dụ thành công |

### ✅ Ưu điểm
- Đơn giản, dễ hiểu, dễ debug
- Chi phí thấp, phù hợp luận văn

### ❌ Nhược điểm
- Mô hình nhỏ **không thể giỏi hơn** AI lớn đã dạy nó
- Nếu AI lớn làm sai, mô hình nhỏ cũng học sai theo

---

## Slide 4 — Phương Pháp 2: Tinh Chỉnh Nhẹ với LoRA

### 🎯 Ý tưởng chính
Thay vì huấn luyện lại toàn bộ mô hình AI (rất tốn tài nguyên), chỉ thêm vào một **lớp bổ sung nhỏ** và huấn luyện lớp đó thôi.

### 🔧 Hình ảnh tương tự
> Giống như mua một chiếc xe có sẵn rồi độ thêm phụ kiện chuyên dụng — thay vì tự chế tạo xe từ đầu.

### ⚙️ Cách hoạt động
1. Lấy một mô hình AI nhỏ đã có sẵn (ví dụ: Qwen 1.5B — mô hình 1,5 tỷ tham số)
2. Thêm vào các "adapter" — các ma trận nhỏ bổ sung
3. Chỉ huấn luyện các adapter này với dữ liệu của mình
4. Kết quả: mô hình gốc + adapter chuyên biệt cho web

**Giải thích từ viết tắt:**
- **LoRA** (Low-Rank Adaptation) = Thích nghi hạng thấp — kỹ thuật thêm lớp nhỏ vào mô hình có sẵn thay vì train lại toàn bộ
- **PEFT** (Parameter-Efficient Fine-Tuning) = Tinh chỉnh hiệu quả tham số — nhóm kỹ thuật bao gồm LoRA, giảm 90%+ tham số cần cập nhật
- **VRAM** = Bộ nhớ của GPU (card đồ họa)

### 📊 Đánh giá
| | |
|---|---|
| Độ khó triển khai | ⭐⭐ Dễ–Trung bình |
| Chi phí phần cứng | 1 GPU thường (8 GB VRAM trở lên) |
| Thời gian train | 1–4 giờ |
| Dữ liệu cần | ~50–500 ví dụ |

### ✅ Ưu điểm
- Tận dụng kiến thức ngôn ngữ có sẵn của mô hình gốc
- Tốn ít tài nguyên hơn nhiều so với train từ đầu
- Dễ thay thế "adapter" khi muốn chuyên biệt hóa cho website khác

### ❌ Nhược điểm
- Cần chọn mô hình gốc phù hợp
- Phức tạp hơn Phương pháp 1 một chút

---

## Slide 5 — Phương Pháp 3: Học Từ Sự Đối Lập (DPO)

### 🎯 Ý tưởng chính
Thay vì chỉ cho xem ví dụ **đúng**, còn cho mô hình thấy cả ví dụ **sai** — để nó học cách phân biệt hành động tốt và hành động tệ.

### 🧑‍⚖️ Hình ảnh tương tự
> Giống như học viết luận bằng cách xem song song một bài tốt và một bài kém — thay vì chỉ đọc bài mẫu tốt. Sự đối chiếu giúp hiểu rõ hơn điều gì tạo ra sự khác biệt.

### ⚙️ Cách hoạt động
1. Tạo cặp dữ liệu: **(task thành công ✅, task thất bại ❌)**
2. Huấn luyện mô hình để nó **ưa thích** trajectory thành công hơn
3. Mô hình học được "tiêu chí chất lượng" thay vì chỉ học thuộc lòng

**Giải thích từ viết tắt:**
- **DPO** (Direct Preference Optimization) = Tối ưu hóa ưu tiên trực tiếp — kỹ thuật dạy AI phân biệt tốt/xấu mà không cần hệ thống điểm thưởng phức tạp
- **Trajectory** = Chuỗi thao tác từ đầu đến cuối một task (ví dụ: click → nhập text → submit)

### 🌟 Điểm đặc biệt của đề tài này
> Pipeline của đề tài đã có sẵn **Phase 3 — Kiểm tra task**: phân loại rõ task nào thành công, task nào thất bại.
>
> Đây chính xác là dữ liệu DPO cần — **không cần thu thập thêm gì cả!**

### 📊 Đánh giá
| | |
|---|---|
| Độ khó triển khai | ⭐⭐ Trung bình |
| Chi phí phần cứng | 1–2 GPU (tương đương Phương pháp 1) |
| Thời gian train | 2–6 giờ |
| Dữ liệu cần | Cặp (thành công, thất bại) — đã có sẵn từ Phase 3 |

### ✅ Ưu điểm
- Tận dụng **trực tiếp** dữ liệu validation đã có trong pipeline
- Dạy mô hình "hiểu" tiêu chí đúng/sai thay vì chỉ ghi nhớ
- Không cần thiết kế hệ thống điểm thưởng phức tạp

### ❌ Nhược điểm
- Cần đủ cặp dữ liệu đối lập (cần Phase 3 chạy tốt trước)
- Phức tạp hơn SFT thuần túy

---

## Slide 6 — Phương Pháp 4: Học Từ Phần Thưởng (Reinforcement Learning)

### 🎯 Ý tưởng chính
Mô hình **tự thử nghiệm** trên website thật, nhận điểm thưởng khi hoàn thành task đúng và phạt khi sai. Giống như cách con người học kỹ năng qua thực hành.

### 🎮 Hình ảnh tương tự
> Giống như chơi game — bạn không cần sách hướng dẫn, chỉ cần thử nhiều lần, quan sát kết quả, và dần dần tìm ra cách chơi tốt nhất.

### ⚙️ Cách hoạt động
1. Mô hình thử thực hiện task trên website
2. Nếu thành công → nhận điểm thưởng (+1)
3. Nếu thất bại → không được thưởng (0)
4. Lặp đi lặp lại hàng nghìn lần → tự tối ưu chiến lược

**Giải thích từ viết tắt:**
- **RL** (Reinforcement Learning) = Học tăng cường — học qua thử-và-sai với điểm thưởng
- **GRPO** (Group Relative Policy Optimization) = Một thuật toán RL hiện đại, hiệu quả hơn PPO cũ, ít tốn bộ nhớ hơn
- **Sparse reward** = Phần thưởng thưa thớt — vấn đề khi mô hình chỉ biết kết quả cuối cùng (thành/bại) mà không biết bước nào đúng/sai

### 📊 Đánh giá
| | |
|---|---|
| Độ khó triển khai | ⭐⭐⭐⭐ Khó |
| Chi phí phần cứng | Cần 4–8 GPU cao cấp (H100) |
| Thời gian train | Vài ngày đến vài tuần |
| Dữ liệu cần | Môi trường sandbox có thể reset được |

### ✅ Ưu điểm
- Mô hình **có thể giỏi hơn** cả AI lớn đã dạy nó
- Tự khám phá các chiến lược mới

### ❌ Nhược điểm
- Tốn tài nguyên rất lớn — không khả thi với máy tính cá nhân
- Khó debug khi huấn luyện
- Cần môi trường thử nghiệm ổn định và có thể reset

---

## Slide 7 — Phương Pháp 5: Kết Hợp SFT + RL (SOTA)

### 🏆 Đây là phương pháp tốt nhất hiện tại

Nghiên cứu "A Statistical Diagnosis" (NeurIPS 2025 — hội nghị AI hàng đầu thế giới) chứng minh:

> Không nên chọn **hoặc** SFT **hoặc** RL — hãy kết hợp cả hai theo đúng tỷ lệ.

**Giải thích từ viết tắt:**
- **NeurIPS** = Neural Information Processing Systems — một trong những hội nghị AI uy tín nhất thế giới
- **SOTA** (State of the Art) = Trạng thái nghệ thuật — tức là phương pháp tốt nhất hiện có

### ⚙️ Công thức tối ưu (theo paper)
```
Bước 1: Train bằng SFT (~55% thời gian)
         ↓  [Mô hình đã có kiến thức nền tảng]
Bước 2: Chuyển sang RL sớm (~45% thời gian còn lại)
         ↓  [Mô hình tự khám phá và cải thiện]
Kết quả: Hiệu suất tương đương train SFT 100% nhưng tiết kiệm 45% tài nguyên
```

### 📊 Đánh giá
| | |
|---|---|
| Độ khó triển khai | ⭐⭐⭐⭐⭐ Rất khó |
| Chi phí phần cứng | 8× GPU H100 (≈ $40,000+/tháng thuê cloud) |
| Thời gian train | Vài tuần |

### ⚠️ Kết luận thực tế
Phương pháp này **không khả thi** cho luận văn cá nhân do yêu cầu tài nguyên quá lớn.
Sẽ được đề cập trong phần "Hướng phát triển tương lai" của thesis.

---

## Slide 8 — So Sánh Tổng Hợp

| Phương pháp | Độ khó | Chi phí | Phù hợp thesis? |
|---|---|---|---|
| 1. Học bắt chước (SFT) | ⭐ Dễ | 💚 Thấp | ✅ Đang dùng |
| 2. Tinh chỉnh nhẹ (LoRA) | ⭐⭐ Dễ–TB | 💚 Thấp | ✅ Nên upgrade |
| 3. Học đối lập (DPO) | ⭐⭐ Trung bình | 💛 Trung bình | ✅ Lợi thế riêng |
| 4. Học thưởng (RL) | ⭐⭐⭐⭐ Khó | 🔴 Cao | ⚠️ Future work |
| 5. Kết hợp SFT+RL | ⭐⭐⭐⭐⭐ Rất khó | 🔴🔴 Rất cao | ❌ Ngoài scope |

---

## Slide 9 — Hướng Đề Xuất Cho Thesis

### Lộ trình thực tế (3 bước)

**Bước 1 — Hoàn thiện SFT (đã có)**
- Giữ nguyên kiến trúc LSTM hiện tại làm baseline
- Fix bug ActionSemantic để khám phá được nhiều màn hình hơn
- Chạy lại trên 3–5 website, ghi lại số liệu rõ ràng

**Bước 2 — Nâng cấp lên LoRA**
- Thay LSTM bằng Qwen2.5 0.5B hoặc Phi-3 mini (mô hình nhỏ có sẵn)
- Fine-tune với LoRA trên dữ liệu đã có
- So sánh kết quả với LSTM baseline

**Bước 3 — Thêm DPO (điểm độc đáo)**
- Tận dụng Phase 3 (validation) để tạo cặp dữ liệu tốt/xấu
- Train thêm với DPO để cải thiện chất lượng phân biệt
- Đây là **đóng góp riêng** của thesis — không paper nào làm tương tự

### Kết quả cần đo và báo cáo
- Tỷ lệ hoàn thành task (Task completion rate): SFT vs LoRA vs LoRA+DPO
- Tốc độ inference (ms/action): SLM vs LLM gốc
- Chi phí vận hành: $/1000 actions

---

## Slide 10 — Tóm Tắt

### Điểm mạnh của hướng tiếp cận này

1. **Thực tế** — Không cần siêu máy tính, chạy được trên laptop thông thường
2. **Độc đáo** — Kết hợp pipeline tự động (Phase 1–3) với huấn luyện AI nhỏ
3. **Có giá trị ứng dụng** — Giải quyết bài toán thật: tự động hóa thao tác web giá rẻ

### Liên hệ với nghiên cứu quốc tế

> Paper "How to Train Your LLM Web Agent: A Statistical Diagnosis" (NeurIPS 2025) xác nhận hướng đi này là đúng — nhưng đòi hỏi tài nguyên 8× GPU H100. Đề tài này chứng minh có thể đạt được kết quả tốt với tài nguyên hạn chế hơn nhiều thông qua thiết kế pipeline thông minh.

---

*Cảm ơn thầy đã lắng nghe — Em sẵn sàng giải thích chi tiết thêm bất kỳ phần nào.*
