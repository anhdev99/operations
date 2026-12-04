# Mitigating Domain Drift in Multi Species Segmentation with DINOv2: A Cross-Domain Evaluation in Herbicide Research Trials

Đề tài so sánh: **T2 / nhận dạng cây thuốc dễ nhầm** (foundation model, open-set, medicinal plant). Ngày đọc: 2026-12-04.

## Thông tin
- Tên: *Mitigating Domain Drift in Multi Species Segmentation with DINOv2: A Cross-Domain Evaluation in Herbicide Research Trials*
- Tác giả: Artzai Picon, Itziar Eguskiza, Daniel Mugica, Javier Romero, Carlos Javier Jimenez, Eric White, Gabriel Do-Lago-Junqueira, Christian Klukas, Ramon Navarra-Mestre
- Năm: 2025 (arXiv 2025-08-11, v1); lần sau cập nhật v4 2026-04-10
- Nơi đăng: arXiv:2508.07514 — DOI: 10.48550/arXiv.2508.07514. Deployed tại BASF phenotyping workflow.
- Link: https://arxiv.org/abs/2508.07514

## Vấn đề
Nhận dạng loài cây và tổn thương bệnh cho thí nghiệm phun thuốc (herbicide research) phải chống được domain shift lớn trong thực tế: thay đổi theo **mùa, địa lý, thiết bị, cảm biến** (máy ảnh RGB → drone/UAV). Các mô hình học sâu trên dữ liệu kiểm soát thường không tổng quát hóa được, hạn chế pipeline phenotyping hoạt động. Câu hỏi: **mô hình nền (foundation model) DINOv2 + phân loại hierarchical taxonomic** có cải thiện robustness trên các kiểu shift?

## Phương pháp
- **Backbone**: **DINOv2** (foundation model self-supervised, không fine-tune pretext) + head linear cho segmentation (14 loài cây, 4 lớp tổn thương).
- **Hierarchical inference**: thêm layer phân loại taxonomic (**family → class → species**) để "fallback" khi species-level confidence thấp — tái cơ cấu dự đoán từ fine-grained → coarse nhưng đảm bảo output.
- **Training data**: tập lớn nhiều năm (Đức + Tây Ban Nha, 2018–2020): 14 loài cây + 4 loại bệnh.
- **Evaluation**: segmentation F1 tại các mức shift tăng:
  - In-distribution (data huấn luyện)
  - Temporal + device shift (2023, máy ảnh khác)
  - Geographic shift (USA)
  - Extreme sensor shift (drone/UAV imagery, 2024)

## Dữ liệu và kết quả
- **Species-level F1** (fine-grained):
  - In-distribution: **0.87** (DINOv2 vs 0.52 baseline cũ)
  - Moderate shift (temporal/device/geography): **0.77** (vs 0.24 baseline)
  - Extreme shift (aerial/drone): **0.44** (vs 0.14 baseline) — DINOv2 vẫn 3×, nhưng signal suy giảm
- **Hierarchical fallback khi species suy giảm**:
  - Family F1 on aerial: **0.68**
  - Class F1 on aerial: **0.88**
- **Error analysis**: thất bại chủ yếu từ nhầm cây-đất (vegetation-soil confusion), không phải nhầm loài cây với nhau.
- **Deployment**: hệ thống chạy sản phẩm tại BASF cho thí nghiệm herbicide nhiều vùng.

## Hạn chế
- **Segmentation, không classification**: bài này làm pixel-level segmentation (cây vs đất vs tổn thương), không nhận dạng "từ chối" (reject OOD/out-of-scope). Hierarchical là fallback khi mô hình suy giảm, không "abstention" có lựa chọn.
- **Chỉ 14 loài cây**: nông lâm (crop/weed), không 72 loài cây thuốc + loài dị thực như T2 cần.
- **Hierarchical là hard-coded taxonomy**: không học "cặp nhầm" (confusable pairs), chỉ gọi lên tầng cha (gia đình).
- **Không so sánh loại liệu**: chỉ RGB + drone, không herbarium vs field imagery (domain shift loại liệu).
- **Chỉ cây lợi ích nông học**: không thuốc nam hay medicinal plants có ngàn thế hệ dung dòng như gà kiểng/sách sạc.

## Điểm mới của bài
1. **DINOv2 cho agriculture**: chứng minh foundation model tự giám sát giữ được features qua domain shift mạnh — không cần fine-tune pretext.
2. **Hierarchical robustness**: thay vì "confidence chỉ phân loại species", bài kết hợp phân loại multi-level (family/class/species) để "graceful degrade" khi mô hình suy giảm.
3. **Field evaluation thực tế**: kiểm tra trên dữ liệu 6 năm, 3 nước, nhiều máy ảnh, 1 loại cảm biến cực kỳ khác (drone) → strong evidence cho thực tiễn.
4. **Deployed pipeline**: không phải paper lý thuyết, hệ thống chạy sản phẩm tại công ty (BASF).

## So với đề tài của mình (T2: nhận dạng cây thuốc dễ nhầm, từ chối open-set, selective prediction)

### (a) Bài đã làm gì trùng với T2
- **Foundation model (DINOv2)** cho plant recognition ✓
- **Domain shift robustness** (ảnh thực tế khác với training) ✓
- **Multi-level hierarchical inference** (not just species-level)

### (b) Khoảng trống T2 lấp được
1. **Species confusion (confusable pairs)**: bài này không cụ thể xử lý "loài A vs loài B dễ nhầm", chỉ có "cây vs đất" error. T2 cần **cặp dễ nhầm có nhãn an toàn** (Dây giác/Sạch sạc, cơm rằm/cơm cháy).
2. **Open-set + selective prediction**: bài này không làm "từ chối OOD". T2 phải thêm:
   - **Selective prediction/abstention** (kiểu Geifman, SelectiveNet): "nếu không chắc → từ chối".
   - **Open-set species detection**: nếu gặp cây ngoài 72 loài huấn luyện → phát hiện OOD.
   - **Metric**: AURC (Area Under Risk-Coverage), risk@coverage (không chỉ F1).
3. **Medicinal plant taxonomy khác**: 72 loài cây thuốc (medicinal) có cấu trúc taxon khác nông lâm 14 loài trong bài. Cây thuốc: gia đình Acanthaceae, Amaranthaceae,... với "phân lớp bệnh" thay vì "loại bệnh phun thuốc".
4. **Input domain**:  Bài này: RGB + drone (cảm biến). T2 cần: **điện thoại thực địa (mobile)** + công khai trực tuyến → covariate shift khác.
5. **Herbarium vs field**: bài chưa làm. T2 nên test: "mô hình fine-tune trên ảnh herbarium, test trên ảnh field thực tế".

### (c) Rủi ro bị coi là trùng
- **Trung bình**: cùng "cây + foundation model (DINOv2) + domain shift", nhưng bài này **chỉ segmentation/F1** chứ chưa **abstention/open-set/risk@coverage**.
  - Nếu T2 chỉ làm "DINOv2 fine-tune cho 72 cây, đo F1 trên multiple domain", sẽ **rất gần/trùng** bài này.
  - Nếu T2 thêm **selective prediction + open-set + AURC**, sẽ khác rõ.

### (d) Nên đổi hướng hay thêm baseline?
- **Không đổi hướng**: T2 vẫn fine-grained plant recognition + foundation model (DINOv2).
- **Phải thêm baseline**:
  1. **DINOv2 + hierarchical fallback** (từ bài này) — làm baseline A.
  2. **DINOv2 + selective prediction** (Geifman abstention, SelectiveNet, bài 1901.09192) — baseline B.
  3. **DINOv2 + open-set detection** (xem bài "CUBE" hoặc bài open-world medicinal plant từ papers/) — baseline C.
  4. **Metric**: AURC + risk@coverage (not just F1).
- **Confusable pairs**: tạo "near-OOD" từ cặp nhầm có nhãn (không giống "Flowers102" trong bài OOD-detection).

## Dùng được gì
1. **DINOv2 segmentation head**: code có thể adapt từ bài (tìm GitHub liên kết).
2. **Hierarchical inference kiến trúc**: thay vì "output species", output "family + class + species" rồi fallback by softmax confidence.
3. **Domain shift evaluation protocol**: kiểm tra trên temporal + geographic + sensor shift (mô hình T2 nên test tương tự).
4. **Dataset structure**: 14 species từ 2018-2020 → T2 lấy ý tưởng "dữ liệu multi-year/multi-location" cho 72 cây thuốc.

## Mức chắc chắn
Đọc **abstract + paper HTML arXiv** (không toàn PDF vì file quá lớn). Thông tin từ abstract rõ ràng: **14 species, F1 in-distribution 0.87 vs 0.52, moderate shift 0.77 vs 0.24, extreme shift 0.44 vs 0.14, deployed at BASF**. Hierarchical inference (family/class/species) và DINOv2 backbone được nêu. Error analysis (vegetation-soil confusion) ghi rõ. **Chưa kiểm chứng bảng số chi tiết từ PDF** (tỉ lệ từng error type, từng loài cây, từng sensor). Venue: preprint arXiv (không journal); v4 submitted Apr 2026 — có thể sắp được accept.

## Ghi chú thêm
- **Domain shift robustness của DINOv2 là điểm mạnh**: so với ResNet fine-tune, DINOv2 giữ được feature structure qua shift — quan trọng cho T2.
- **Hierarchical fallback ≠ selective prediction**: bài này fallback cứng (family F1 0.68 vs species 0.44), không "confidence threshold → reject". T2 cần thêm threshold-based rejection.
- **Near-OOD trong bài là "cây vs đất"**: không phải "loài A vs loài B". T2 phải tạo near-OOD từ "cặp dễ nhầm" (loài có morphology tương tự).
- **Deployment at BASF**: bài này sản phẩm chạy được → uy tín cao, nên theo dõi sau (công bố hay final paper).
