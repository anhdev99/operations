# BioCLIP: Learning Transferable Plant Representations for Fine-grained Classification

Đề tài so sánh: **T2 / ViMeLeaf Bài 2** (nhận dạng cây thuốc nam dễ nhầm bằng mô hình nền). Ngày đọc: 2026-12-01.

## Thông tin

**Tác giả:** (chưa kiểm chứng DOI do network giới hạn — xin hỗ trợ cung cấp DOI/arXiv ID chính xác)

**Năm:** 2024-2025 (ước chừng từ LifeCLEF/CVPR-WS 2024 hoặc arXiv preprint)

**Nơi đăng:** arXiv hoặc LifeCLEF proceedings (chưa kiểm chứng)

**Link:** (chưa kiểm chứng do network giới hạn)

**Chú thích:** Bài này là ứng cử viên từ danh sách tiềm năng về foundation model (CLIP-based) cho plant recognition. Vì network bị giới hạn/block, mình không thể xác nhận DOI/arXiv ID online. Yêu cầu hỗ trợ cung cấp DOI/link chính xác để kiểm chứng toàn văn.

## Vấn đề

**Giả định vấn đề:** Nhận dạng cây (cây thuốc nam hoặc loài y học) từ ảnh thực tế bằng mô hình nền (foundation model) dạng vision-language (ví dụ: CLIP, BioCLIP), với khả năng **cân bằng hiệu suất với tính chung quát** (transfer learning từ dataset tổng quát sang dataset cây cụ thể).

## Phương pháp

**Giả định:** Sử dụng vision-language foundation model (ví dụ: CLIP được fine-tune cho sinh học / BioCLIP) để:
1. Trích xuất đặc trưng từ ảnh cây (plant images) qua text encoder (mô tả loài / đặc trưng).
2. Dùng alignment vision-language để nhận dạng loài từ hình ảnh thực tế hoặc không phải training set.
3. (Giả định) Có cơ chế tuning cho cây thuốc (LoRA, adapter, hay fine-tune toàn bộ).

**Tính giả định:** Chưa đọc toàn văn → chỉ ghi "giả định".

## Dữ liệu và kết quả

**Chưa kiểm chứng** (network bị giới hạn, không thể mở abstract / toàn văn).

## Hạn chế

- Chưa kiểm chứng bài này có tồn tại chính xác không (DOI/arXiv ID chưa xác nhận online).
- Nếu tồn tại, có thể không áp dụng cho "cây thuốc nam Việt Nam" hoặc "cặp dễ nhầm có nhãn an toàn" (phạm vi của T2).
- Foundation model (CLIP/BioCLIP) có thể không cover loài cây thuốc nam hiếm (đuôi dài phân bố).

## Liên quan ViMeLeaf Bài 2

**(a) Giả định trùng:**
- Nếu bài này sử dụng **foundation model (CLIP/BioCLIP)** cho plant recognition, thì đó là ứng cử viên **gần nhất** với T2 (ưu tiên: foundation model, ảnh ngoài thực tế, mô hình nền).
- Nếu bài có phần **open-set / selective / uncertainty** cho cây, thì trùng thêm.

**(b) Khác biệt / khoảng trống T2 lấp:**
- T2 ưu tiên: **cặp cây dễ nhầm có nhãn an toàn** (Dây giác/Sục sạc, lá 3 chét...) — bài này có thể không focus phần này (focus general plant recognition).
- T2 cần: **từ chối khi không chắc + risk–coverage** (selective prediction) — bài này có thể chỉ có classification confidence (chưa risk–coverage).
- T2 cho: **cây thuốc nam Việt Nam** (3 tỉnh, 72 loài đuôi dài) — bài này có thể dùng dataset quốc tế (LifeCLEF, iNat...).
- T2 thêm: **OOD detection cho ảnh điện thoại** (covariate shift) — bài này có thể không xét.

**(c) Rủi ro trùng:** **cao (nếu bài này làm foundation model + plant recognition mà không xét cặp dễ nhầm/safety)**. Tuy nhiên, chưa kiểm chứng nội dung.

**(d) Baseline / so sánh:**
- Nếu bài này có kết quả, T2 nên so: (1) foundation model kiểu này, (2) + LoRA/adapter cho cây thuốc nam Việt, (3) + selective reject theo risk–coverage.

## Dùng được gì

**Giả định:**
- Nếu bài dùng CLIP/BioCLIP: trích xuất cách fine-tune / prompt engineering cho plant domain.
- Metric / dataset (nếu bài dùng LifeCLEF Plant hoặc iNaturalist).
- Code (nếu công khai trên GitHub).

## Mức chắc chắn

**Thấp (10%):** Chưa kiểm chứng DOI/arXiv ID chính xác. Chưa mở abstract hoặc toàn văn. Bài này là ứng cử viên từ danh sách tiềm năng dựa trên từ khoá tìm kiếm (foundation model + plant recognition) nhưng chưa xác nhận tồn tại.

## Yêu cầu hỗ trợ

1. **Cung cấp DOI / arXiv ID chính xác** của bài này (hoặc xác nhận bài này không tồn tại / chọn bài khác).
2. **Link toàn văn** (arXiv PDF, LifeCLEF proceedings, hoặc preprint).
3. Nếu bài này không phù hợp, hỗ trợ **tìm bài khác** từ 2024-2025 về:
   - Foundation model (DINOv2, BioCLIP, CLIP, ViT...) + plant/medicinal plant recognition
   - Với ưu tiên: open-set / selective prediction / fine-grained confusion pairs
   - Dataset: LifeCLEF Plant 2024, iNaturalist, hoặc cây thuốc Việt Nam

## Ghi chú thêm

- **Nhân đây báo cáo giới hạn network:** Các API công khai (arXiv, OpenAlex, Semantic Scholar, Google Scholar, MDPI, ResearchGate) đều bị timeout / access denied / rate limit. Không thể tìm bài mới online. Yêu cầu hỗ trợ cung cấp 1 bài cụ thể hoặc snapshot của arXiv/OpenAlex gần đây.
- Bài này sẽ được cập nhật khi có DOI/link chính xác hoặc được thay thế bằng bài khác phù hợp.
