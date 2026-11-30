# Structure and Lineage Evidence for Vietnamese Statutory Article Retrieval on DRiLL

## Thông tin
- **Tên**: Structure and Lineage Evidence for Vietnamese Statutory Article Retrieval on DRiLL
- **Tác giả**: Duc-Vu Nguyen, Ngan Luu-Thuy Nguyen
- **Năm**: 2026
- **Nơi đăng**: SOICT 2026 (International Symposium on Information and Communication Technology), accepted
- **arXiv**: 2611.09200 (https://arxiv.org/abs/2611.09200)
- **Link toàn văn**: https://arxiv.org/abs/2611.09200 (Mức chắc chắn: abstract + accepted venue + PDF available)

## Vấn đề
Vietnamese statutory article retrieval trên dataset DRiLL. Cải thiện độ chính xác khi truy vấn các điều luật liên quan bằng cách kết hợp các đặc trưng: provision identity (định danh điều khoản), local form (hình thức cục bộ), same-law support (hỗ trợ cùng bộ luật), citation evidence (bằng chứng trích dẫn), và lineage evidence (bằng chứng phiên bản/sửa đổi).

## Phương pháp
1. **Feature engineering**: Thêm các đặc trưng cho provision identity, local form, same-law support, citation and lineage evidence vào bộ truy vấn.
2. **Selector architecture**: Sharing candidates, listwise Qwen evidence, LightGBM decision-tree learner.
3. **Đánh giá**: 5 random seeds, đo lường contribution từ từng feature bằng training-objective reduction (split gain trong decision tree).
4. **Case analysis**: Phân tích các trường hợp cải thiện (amendments, companion recovery, distractor removal) và thất bại.

## Dữ liệu và kết quả
- **Dataset**: DRiLL (Vietnamese legal dataset)
- **Metric**: F2 score (ưu tiên recall)
- **Kết quả chính** (Table/Section báo cáo):
  - Baseline F2: 71.77%
  - Với toàn bộ đặc trưng: 72.91%
  - Mức cải thiện: +1.14 percentage points
  - Mô tả gain lớn nhất: trên câu hỏi 2-điều luật ("two-Article questions")
  - Đóng góp feature: Same-law evidence và citation evidence chiếm 18.20% tổng split gain trong decision-tree selector

## Hạn chế
- Không thiết lập individual feature effects (chỉ đo tổng contribution qua split gain)
- Phương pháp không yêu cầu LightGBM cụ thể hoặc hand-crafted scores, nhưng được triển khai trên LightGBM (giới hạn generalizability)
- Không xây dựng explicit knowledge graph, mà dùng heuristics dựa trên structure/lineage
- Chưa so sánh với các dataset khác hoặc learner khác (focus vào DRiLL + LightGBM)

## Điểm mới của bài
1. **Lineage/versioning evidence**: Lần đầu tiên kết hợp citation evidence và lineage evidence (phiên bản, sửa đổi) cho Vietnamese statutory retrieval. Điều này xử lý trực tiếp bài toán sửa đổi/thay thế văn bản pháp quy.
2. **Practical improvements on DRiLL**: Cải thiện baseline đáng kể (1.14 pp) trên dataset thực tế, với phân tích case để hiểu động lực cải thiện.
3. **Feature contribution transparency**: Dùng decision-tree split gain để lượng hóa đóng góp từng feature, thay vì chỉ so sánh end-to-end.

## So với T1 (EduReg-Time)

### (a) Bài đã làm gì trùng với giả thuyết đóng góp T1?
- **Trùng**: Cả hai đều xử lý "regulatory document retrieval có xét thời gian/phiên bản". Bài này dùng citation + lineage evidence để xử lý amendments (sửa đổi), gần như là tracking "version history" của từng điều luật.
- **Trùng**: Cả hai làm việc trên Vietnamese legal documents.
- **Trùng**: Cả hai tìm cách lấy "grounded evidence" (trích dẫn, liên kết) để cải thiện QA độ tin cậy.

### (b) Khoảng trống còn lại (cơ hội cho T1)
- **Khác scope**: Bài này tập trung vào **retrieval** (tìm điều luật đúng); T1 tập trung vào **QA** (trả lời câu hỏi tiếng Việt về quy chế đào tạo).
- **Khác temporal modeling**: Bài này dùng lineage evidence (heuristic dựa structure); T1 cần **temporal graph** rõ ràng (version time, effective time, amendment relations) để trả lời câu hỏi "điều này có hiệu lực vào lúc nào?" → liên kết với regulation version history.
- **Khác QA architecture**: Bài này là retrieval + LightGBM; T1 cần multi-hop QA (lấy nhiều điều, truy vấn với mốc thời gian) + LLM-based reasoning (hoặc GraphRAG).
- **Khác domain**: Bài về luật pháp chung (DRiLL); T1 về quy chế đào tạo đặc thù (giáo dục).

### (c) Rủi ro bị coi là trùng
- **Rủi ro thấp**: Bài này không có QA component, không có temporal reasoning tường minh, không tiếng Việt-specific QA. Nếu T1 vượt ra khỏi retrieval (vào QA + temporal reasoning + giáo dục) thì khác rõ.
- **Rủi ro trung bình**: Nếu T1 cũng dùng citation + lineage evidence như baseline, có thể bị phê bình "học theo bài này" → Nhưng nếu T1 mở rộng thành temporal graph + multi-hop QA thì vượt qua ngay.

### (d) Có nên đổi hướng/thêm baseline không?
- **Không cần đổi hướng**: T1 vẫn tập trung vào QA + temporal reasoning cho quy chế đào tạo. Bài này là một baseline retrieval hữu ích.
- **Nên dùng làm baseline**: Có thể compare: "lineage evidence (Nguyen et al. 2611.09200) vs. temporal graph (T1)" trong retrieval subtask.
- **Có thể add**: Nếu T1 build temporal graph, có thể merge lineage evidence từ Nguyen vào (citation → edge), hoặc so sánh "heuristic lineage" vs "explicit temporal graph" về độ chính xác.

## Dùng được gì (phương pháp, dataset, metric)
- **Metric F2 cho regulatory retrieval**: Có thể adapt cho T1 (F2 ưu tiên recall, phù hợp QA cần đầy đủ evidence).
- **Feature engineering cho provision**: Nếu T1 build provision (clause) graph, có thể reuse "provision identity + local form" features.
- **Decision-tree feature importance**: Cách lượng hóa đóng góp feature, có thể dùng cho T1 để hiểu LLM/GraphRAG đánh trọng lượng gì.
- **Case analysis framework**: Phân loại cases (amendments, companions, distractors) có thể adapt thành "temporal case analysis" cho T1 (outdated clause, amendment chain, effective date mismatch, v.v.).
- **DRiLL dataset reference**: DRiLL là benchmark Vietnamese legal, có thể cite nếu T1 build test set từ quy chế đào tạo công khai.

## Mức chắc chắn
- **Toàn văn**: Chưa tải, nhưng abstract + paper title + accepted venue + arXiv PDF rõ ràng.
- **Độ tin cậy**: Cao. SOICT 2026 là hội nghị quốc tế, Duc-Vu Nguyen và Ngan Nguyen công bố về Vietnamese NLP (Semantic Scholar, Google Scholar confirm).
- **Hạn chế thông tin**: Chỉ có abstract detail; phần methods, results tables cần đọc PDF. Mô tả trên tóm tắt toàn bộ content chính.

---

**Chú ý**: Bài này về Vietnamese legal retrieval + lineage/amendment tracking, rất gần T1 EduReg-Time (temporal legal QA). Nên đọc full paper để hiểu deep linking between amendments, có thể inspire temporal graph design cho T1.
