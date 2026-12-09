# CHANGELOG - Kế Hoạch Luận Văn Thạc Sĩ

## [1.1.0] - 2026-12-09

### ✅ CẬP NHẬT THEO PHẢN HỒI TRƯỜNG

#### Phản hồi 1: Làm rõ đóng góp nghiên cứu
**Nội dung:** Đề cương thiên về đánh giá thực nghiệm so sánh hơn là đề xuất cơ chế hay giải pháp mới, HV nên làm rõ đóng góp của đề tài với định hướng nghiên cứu.

**Thay đổi:**
- **File:** `S01.QuiTrinh.Mẫu 2_De cuong LVThS.md`
- **Vị trí:** Mục 1 - Giới thiệu
- **Nội dung:** Thêm đoạn "Đóng góp nghiên cứu" sau "Lý do chọn đề tài"
  - Nhấn mạnh: nghiên cứu đánh giá thực nghiệm (empirical benchmarking), KHÔNG đề xuất phương pháp LogAD mới
  - Liệt kê 4 đóng góp cụ thể:
    1. Benchmark thống nhất và công bằng
    2. Phân tích đa chiều có cấu trúc
    3. Cẩm nang khuyến nghị thực tiễn
    4. Tái sử dụng và mở rộng (mã nguồn, unified splits)

---

#### Phản hồi 2: Tiền xử lý chung vs. tối ưu riêng
**Nội dung:** HV cũng nên cân nhắc việc áp dụng chung một bước tiền xử lý Drain và chia dữ liệu tĩnh cho cả ba họ kỹ thuật (ML, Transformer, LLM-RAG) có thể làm lệch điều kiện tối ưu riêng của từng phương pháp.

**Thay đổi:**
- **File:** `S01.QuiTrinh.Mẫu 2_De cuong LVThS.md`
- **Vị trí:** Nội dung 1, Phương pháp ND3, Kế hoạch T3, Sản phẩm 4, 8
- **Nội dung:**
  - Phân biệt rõ **Drain baseline chung** vs. **tiền xử lý tối ưu riêng**
  - Drain baseline (depth=4, similarity=0.5) → tạo unified splits công bằng
  - Mỗi phương pháp được phép tối ưu riêng: parsing parameter, feature engineering, embedding
  - Thêm **ablation study** so sánh baseline vs. optimized
  - Ghi nhận đầy đủ cấu hình tối ưu riêng trong báo cáo

- **File:** `ke_hoach_thuc_hien.md`
- **Vị trí:** T3 Tuần 3
- **Nội dung:** Thay "Mở rộng LogRAG cho HDFS_v3" → "Ablation study: So sánh Drain baseline vs. tối ưu riêng"

---

#### Phản hồi 3: Kiểm soát rò rỉ dữ liệu với RAG
**Nội dung:** Chưa làm rõ cách kiểm soát rò rỉ dữ liệu với cơ chế truy xuất ngữ cảnh của RAG.

**Thay đổi:**
- **File:** `S01.QuiTrinh.Mẫu 2_De cuong LVThS.md`
- **Vị trí:** Nội dung 3, Phương pháp ND3, Kế hoạch T3, Sản phẩm 3
- **Nội dung:**
  - **Knowledge base chỉ xây dựng từ train set + validation set** (không bao gồm test set)
  - Mỗi mẫu test được đánh giá theo retrieval context từ train+val
  - Ghi nhận **metadata retrieval**: số lượng retrieved samples, cosine similarity score
  - Validation set cho tuning threshold, test set hoàn toàn độc lập

- **File:** `ke_hoach_thuc_hien.md`
- **Vị trí:** T3 Tuần 2 (task 3.4, 3.5)
- **Nội dung:** Thêm chi tiết "xây dựng KB chỉ từ train+val; config retrieval metadata"

- **File:** `gantt-chart.html`
- **Vị trí:** T3 task description và deliverables
- **Nội dung:** Thêm "RAG KB (train+val)" và "metadata"

---

#### Phản hồi 4: Cấu hình phần cứng/LLM cụ thể
**Nội dung:** Cần nêu rõ cấu hình phần cứng/mô hình LLM dự kiến cụ thể.

**Thay đổi:**
- **File:** `S01.QuiTrinh.Mẫu 2_De cuong LVThS.md`
- **Vị trí:** Phương pháp ND3, Công cụ và môi trường, Kế hoạch T3
- **Nội dung:**
  - **Phần cứng cụ thể:** GPU NVIDIA RTX 3090 (24 GB VRAM), CPU AMD Ryzen 9 5950X (16 cores), RAM 64 GB, SSD NVMe 1 TB
  - **Môi trường phần mềm:** Ubuntu 22.04, Python 3.10, PyTorch 2.1, CUDA 12.1
  - **Cấu hình LLM:** LogRAG sử dụng Mistral-7B-Instruct-v0.2 (quantized 4-bit với bitsandbytes, ~4.5 GB VRAM, chạy local)

- **File:** `ke_hoach_thuc_hien.md`
- **Vị trí:** Tổng quan, T2 Tuần 3, T3 Tuần 2
- **Nội dung:** 
  - Cập nhật metadata header với "Mistral-7B-Instruct-v0.2 4-bit quantized"
  - Cập nhật task 2.6-2.9 với Python 3.10, PyTorch 2.1, CUDA 12.1
  - Cập nhật task 3.4 với "Setup Mistral-7B-Instruct-v0.2 (4-bit local)"

- **File:** `gantt-chart.html`
- **Vị trí:** Metadata header, T3 task
- **Nội dung:** "LogRAG w/ Mistral-7B" và "Mistral-7B 4-bit"

---

#### Phản hồi 5: Xử lý bất định khi so sánh độ trễ và chi phí
**Nội dung:** Cách xử lý bất định khi so sánh độ trễ và chi phí tính toán trên hai tập dữ liệu lớn.

**Thay đổi:**
- **File:** `S01.QuiTrinh.Mẫu 2_De cuong LVThS.md`
- **Vị trí:** Phương pháp ND3 (Kiểm soát công bằng + Giao thức đánh giá), Kế hoạch T4, Sản phẩm 4-5
- **Nội dung:**
  - **5 seeds:** 42, 43, 44, 45, 46 (mỗi thực nghiệm chạy lặp 5 lần)
  - **Báo cáo:** mean ± std cho tất cả chỉ số
  - **Độ trễ suy luận:** warmup 10 samples + đo 100 samples tiếp theo → báo cáo 95th percentile
  - **Bộ nhớ đỉnh:** nvidia-smi (GPU) + psutil (RAM) với polling interval 0.1s
  - **Kiểm định:** Mann-Whitney U (non-parametric, α=0.05) để xác nhận sự khác biệt có ý nghĩa
  - **Efficiency ratio:** F1/latency, F1/memory với khoảng tin cậy 95%

- **File:** `ke_hoach_thuc_hien.md`
- **Vị trí:** Tổng quan, T3 Tuần 1-4, T4 Tuần 1-4
- **Nội dung:**
  - Header: "5 seeds (42-46), Mann-Whitney U test"
  - Task 3.1-3.2: "chạy 5 seeds"
  - Task 3.9: "3×2×5 = 30 runs"
  - Task 4.5: "mean±std qua 5 runs"
  - Task 4.6: "warmup 10 samples + đo 100 samples, 95th percentile"
  - Task 4.8: "polling 0.1s"
  - Task 4.9: Thay "chi phí API LLM" → "Mann-Whitney U test"
  - Task 4.13: Mới thêm "Tính efficiency ratio với CI 95%"

- **File:** `gantt-chart.html`
- **Vị trí:** Metadata, T3 task, T4 task, Deliverables T4
- **Nội dung:**
  - Metadata: "6 × 5 seeds"
  - T3: "6 cấu hình × 5 seeds"
  - T4: "độ trễ 95th, RAM/GPU polling 0.1s, 5 seeds, Mann-Whitney U, Efficiency ratio"
  - Deliverables T4: "mean±std, Kiểm định Mann-Whitney U, Efficiency ratio"

---

### 📝 BẢNG GIẢI TRÌNH CHỈNH SỬA

**File:** `S01.QuiTrinh.Mẫu 2_De cuong LVThS.md`  
**Vị trí:** Cuối tài liệu (sau Kế hoạch)

Thêm bảng đầy đủ với 2 cột:
- **Ý kiến của ĐVCM/Trường:** 5 ý kiến phản hồi
- **Giải trình chỉnh sửa của HV:** Giải thích chi tiết từng thay đổi đã thực hiện

---

### 📊 TÓM TẮT CÁC FILE ĐÃ CẬP NHẬT

| File | Số thay đổi | Nội dung chính |
|---|---|---|
| `S01.QuiTrinh.Mẫu 2_De cuong LVThS.md` | 11 | Đóng góp, tiền xử lý, RAG, phần cứng, bất định, giải trình |
| `ke_hoach_thuc_hien.md` | 8 | Metadata, T1-T5 tasks, risks, checklist |
| `gantt-chart.html` | 5 | Metadata, T3-T4 tasks, deliverables |
| `SUMMARY_AGENT_PLAN.md` | Mới | Tổng quan cập nhật đầy đủ |
| `CHANGELOG.md` | Mới | File này |

**TỔNG:** 5 files cập nhật/tạo mới

---

## [1.0.0] - 2026-11-17

### Added
- File đề cương chính thức: `S01.QuiTrinh.Mẫu 2_De cuong LVThS.md`
- Kế hoạch chi tiết: `ke_hoach_thuc_hien.md`
- Kế hoạch agent-executable: `ke_hoach_agent_executable.md`
- Hướng dẫn sử dụng: `README_KE_HOACH.md`
- Gantt chart HTML: `gantt-chart.html`

### Features
- 73 tasks chi tiết với input/output/acceptance criteria
- 3 levels kế hoạch: chính thức, chi tiết, executable
- Mapping đầy đủ giữa các file
- Risk analysis và mitigations
- Deliverables rõ ràng cho 6 tháng

---

## Tóm tắt phiên bản

| Version | Ngày | Nội dung chính |
|---|---|---|
| 1.1.0 | 2026-12-09 | Cập nhật theo phản hồi trường (5 ý kiến) |
| 1.0.0 | 2026-11-17 | Khởi tạo kế hoạch đầy đủ |

---

**Trạng thái hiện tại:** ✅ Đã đáp ứng đầy đủ phản hồi của trường  
**Sẵn sàng:** Thực hiện ngay
