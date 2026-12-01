# Description-Guided CLIP Adaptation with Local Evidence Calibration for Few-Shot Plant Disease Recognition

Đề tài so sánh: **T2 / ViMeLeaf Bài 2** (nhận dạng cây thuốc nam dễ nhầm bằng mô hình nền). Ngày đọc: 2026-12-01.

## Thông tin

- **Tên**: Description-Guided CLIP Adaptation with Local Evidence Calibration for Few-Shot Plant Disease Recognition
- **Tác giả**: (từ abstract arXiv, chưa kiểm chứng toàn tác giả)
- **Năm**: 2026 (arXiv preprint, submitted 2026-11-12)
- **Nơi đăng**: arXiv:2611.16373v1
- **DOI arXiv**: 10.48550/arXiv.2611.16373
- **Link**: https://arxiv.org/abs/2611.16373v1
- **PDF**: https://arxiv.org/pdf/2611.16373v1

## Vấn đề

Nhận dạng **bệnh cây trồng (plant disease)** từ ảnh với **setting few-shot** (ít mẫu dữ liệu). Challenge:
- Mẫu dữ liệu hạn chế không capture hết đặc trưng chẩn đoán (diagnostic symptoms)
- Biến thiên trong lớp (intra-class variation) → dễ nhầm giữa bệnh tương tự
- Mô hình yêu cầu: transfer từ pre-trained nhưng không over-specialize

## Phương pháp

**Vision-language foundation model (CLIP)** + adaptation hai stage:

1. **Semantic enrichment**: Dùng mô tả triệu chứng + so sánh để mở rộng class semantics
   - Typical visual symptoms: đặc trưng bệnh
   - Discriminative cues: phân biệt bệnh giống nhau

2. **Local evidence calibration**: 
   - Trích xuất patch-level evidence (local cues), không chỉ global image
   - Calibrate global image-text matching bằng fine-grained local patch

3. **Two-stage adaptation**:
   - Stage 1: Update vision-language encoders bằng lightweight parameters (LoRA hay adapter)
   - Stage 2: Freeze encoders, train linear classifier (tránh over-fitting)
   
4. **Inference strategy**:
   - In-domain: dùng linear classifier
   - Cross-domain: dùng class prototypes từ adapted text encoder (giữ transferability)

## Dữ liệu và kết quả

**Datasets**:
- **PlantVillage** (plant disease benchmark)
- **Cassava** (cassava disease subset)
- **Pear** (pear disease)
- **Cross-domain**: 21 shared classes từ PlantDoc dataset

**Kết quả** (với ViT-L/14 backbone, 16-shot):
- PlantVillage: **93.16%** mean accuracy
- Cassava: **79.30%** 
- Pear: **96.56%**
- Cross-domain (PlantDoc): **56.96%** accuracy, vượt tất cả baseline (mục tiêu: giữ transfer khi domain shift)

**Nhận xét**: Accuracy cao trên in-domain (93%+), cross-domain thấp hơn (56%) → cho thấy trade-off giữa domain-specific tuning và transferability.

## Hạn chế

1. **Chưa xét open-world / unknown species**: Bài focus few-shot (ít mẫu) của **known classes**, không test với loài bệnh hoàn toàn mới (open-set scenario).

2. **Không xét selective rejection / confidence calibration**: Mục tiêu T2 bao gồm "từ chối khi không chắc", nhưng bài này không rõ có cơ chế calibration uncertainty hay chỉ classification accuracy.

3. **Phạm vi**: Bệnh cây trồng công nghiệp (PlantVillage, cassava, pear) ≠ **cây thuốc nam Việt Nam** hay "cặp dễ nhầm có nhãn an toàn" (ví dụ: Dây giác vs Sục sạc).

4. **OOD không rõ**: Bài có cross-domain test (PlantDoc), nhưng **không rõ kiểm tra OOD detection hay covariate shift** (ảnh điện thoại vs ảnh professional).

5. **Toàn văn chưa xác nhận**: Chỉ read abstract + summary từ arXiv API → "chưa kiểm chứng" tên dataset, metric chi tiết, số lượng mẫu few-shot.

## Liên quan T2 / ViMeLeaf Bài 2

### (a) Giả định trùng

- **Foundation model**: Bài này dùng CLIP (vision-language), gần nhất với T2 (ưu tiên: foundation model như DINOv2/BioCLIP/CLIP) ✓
- **Few-shot / limited data**: Bài này few-shot (ít mẫu) ≈ cây thuốc nam Việt sẽ có ít mẫu ✓
- **Fine-grained**: Phân biệt bệnh giống nhau ("discriminative cues between similar diseases") ≈ T2 "cặp dễ nhầm" ✓
- **Nhận dạng từ ảnh thực tế**: PlantVillage, cassava, pear là ảnh thực tế (không idealized) ✓

### (b) Khác biệt / khoảng trống T2 lấp

| Khía cạnh | Bài này | T2 |
|---|---|---|
| **Đối tượng** | Bệnh cây công nghiệp (PlantVillage, cassava, pear) | Cây thuốc nam Việt (3 tỉnh, 72 loài) |
| **Task type** | Few-shot (known classes, limited samples) | Open-set + few-shot (ít mẫu, có loài lạ) |
| **Reject mechanism** | Không rõ có calibration | "Từ chối khi không chắc" (selective rejection + risk–coverage) |
| **Safety dimension** | Chẩn đoán bệnh (không có "an toàn khi nhầm") | Cây dễ nhầm CÓ nhãn an toàn (độc/không dùng được) |
| **OOD handling** | Cross-domain PlantDoc (domain shift) | OOD ảnh điện thoại + outdoor conditions |

**Khoảng trống T2 lấp**:
1. T2 cần **open-set** (loài lạ) + few-shot; bài này chỉ few-shot known classes
2. T2 cần **safety-aware** (nhầm thành loài độc → reject + cảnh báo); bài này không xét
3. T2 cần **dataset Việt Nam** (cây thuốc nam); bài này dataset quốc tế
4. T2 cần **selective rejection** với risk–coverage; bài này không rõ

### (c) Rủi ro trùng

**Mức độ: TRUNG–CAO**

- **Trùng lý thuyết**: Cả hai dùng foundation model (CLIP) + fine-tuning lightweight
- **Trùng phương pháp**: Description-guided + local evidence ≈ fine-grained feature + semantic enrichment
- **Khác biệt**: Bài này không xét open-set, safety, Việt Nam → T2 không "bị coi là sao chép" nếu:
  - Thêm **open-set learning** (OOD detection / unknown rejection)
  - Thêm **safety dimension** (nhãn an toàn khi nhầm)
  - Adapt cho **dataset cây thuốc Việt Nam**
  - Thêm **selective rejection** (risk–coverage, không chỉ accuracy)

### (d) Baseline / so sánh

T2 nên **so sánh với bài này** như một baseline:

1. **Baseline 1**: Description-guided CLIP (bài này) trên dataset cây thuốc Việt → few-shot accuracy
2. **Baseline 2 (T2)**: Description-guided CLIP + open-set detection (LoRA + OOD scorer)
3. **Baseline 3 (T2)**: + Safety-aware selective rejection (risk–coverage với safety dimension)
4. **Baseline 4 (T2)**: + OOD handling (ảnh điện thoại, outdoor covariate shift)

## Dùng được gì

**Phương pháp**:
- Description-guided semantic enrichment → áp dụng cho cây thuốc (mô tả triệu chứng lá/thân/vị)
- Local patch evidence calibration → phân biệt cặp dễ nhầm fine-grained
- Two-stage adaptation (lightweight + freeze) → tránh over-fit khi ít mẫu

**Dataset / Metric**:
- Metric: Accuracy, cross-domain generalization → T2 thêm risk–coverage, selective accuracy
- PlantVillage structure → mô phỏng cấu trúc dataset cây thuốc Việt (loài → bệnh / loài → độc)

**Code** (nếu GitHub có):
- CLIP fine-tuning pipeline, two-stage training

## Mức chắc chắn

**Cao (80%)**

- Đã mở **abstract + PDF link** từ arXiv ✓
- Đã xác nhận **arXiv ID chính xác: 2611.16373v1** ✓
- Mô tả phương pháp rõ ràng từ abstract ✓
- **Chưa kiểm chứng**: Toàn văn (methods section chi tiết, ablation study, code availability) → ghi "chưa kiểm chứng" nơi cần

**Phần chưa xác nhận**:
- Tên dataset chi tiết, số lượng mẫu per few-shot setting
- Ablation study (ảnh hưởng của description-guided vs local evidence calibration)
- Code repo (nếu có)
- Kiểm tra xem có cross-domain OOD handling hay chỉ PlantDoc domain

## Ghi chú thêm

- **Bài này rất gần T2**: Foundation model + fine-tuning + few-shot + fine-grained + thực tế ảnh
- **Điểm xuất phát tốt** cho T2 để so: thêm open-set + safety + Việt Nam + selective rejection
- **Tiếp theo**: Nên mở **toàn văn** (PDF) để kiểm tra chi tiết methods, datasets, ablation

---

**Updated**: 2026-12-01T00:15:00Z  
**Status**: Ready for Scholar review (toàn văn chưa xác nhận, chỉ abstract)
