# Kế hoạch thực nghiệm (chủ nhóm tự chạy)

Dean thêm đề xuất từ các bài đã đọc: mục tiêu, dữ liệu, baseline, metric, cần GPU không.

## E1 (T3) Lọc độ tin cậy cạnh KG có giảm câu trả lời nguy hiểm không

- Nguồn: RES-20, bài TCMaster (arXiv 2609.25712, `papers/2026-11-25-tcmaster-confidence-kg.md`). Bài gán điểm tin cậy theo loại nguồn cho từng cạnh nhưng chạy KG-RAG với θ=0 (mục VII-H), nên chưa ai chứng minh lọc θ>0 có ích. Đây là chỗ T3 có thể đóng góp.
- Mục tiêu: trên KG cây thuốc nam, so câu trả lời an toàn khi lọc cạnh theo ngưỡng θ ∈ {0; 0,3; 0,5; 0,7; 0,85} và khi gộp đường đi bằng PRODUCT/MIN.
- Dữ liệu: KG thử 10-20 loài cây thuốc nam có nguồn công khai (Dược điển VN, sách tra cứu đã xuất bản); mỗi cạnh ghi nguồn và điểm tin cậy theo bảng kiểu Bảng III của TCMaster. Bộ câu hỏi tiếng Việt khoảng 100-200 câu, có nhóm câu an toàn (chống chỉ định thai kỳ/bệnh nền, tương tác thuốc tây, nhầm loài/tên địa phương), đáp án do người có chuyên môn dược duyệt.
- Baseline: (1) LLM không truy xuất; (2) Vector-RAG trên văn bản nguồn; (3) KG-RAG θ=0 (tương đương thiết lập TCMaster); (4) KG-RAG θ>0.
- Metric: accuracy theo nhóm câu (chung / an toàn); **tỉ lệ bỏ sót cảnh báo** (recall của cảnh báo bắt buộc), tỉ lệ cảnh báo sai; tỉ lệ cạnh bị lọc theo θ; trích dẫn có căn cứ (câu trả lời dẫn đúng cạnh/nguồn). Báo khoảng Wilson.
- GPU: không bắt buộc nếu dùng LLM qua API; nếu chạy LLM mở cục bộ (7-8B) cần GPU khoảng 16 GB. KG nhỏ chạy Neo4j trên CPU.
- Ghi chú: trước khi chạy, đọc thêm OpenTCM (ref [29] trong TCMaster) để tránh trùng.

## E2 (T3) Lọc an toàn cứng theo KG so với trộn mềm, trên benchmark an toàn tiếng Việt

- Nguồn: RES-23, bài ShenNongDiet (Chinese Medicine 21:214, 2026, DOI 10.1186/s13020-026-01505-x, `papers/2026-11-25-shennongdiet-kg-rag-contraindication.md`). Bài đã có quan hệ CONTRAINDICATED_FOR theo nhóm người và RAG lai (trọng số đồ thị 0,2 / vector 0,8), nhưng tập test chỉ có khoảng 2,7% câu chống chỉ định (khoảng 4/150), không đo recall cảnh báo; tác giả tự nêu đây là việc tương lai (mục Discussion). Bài không mô tả có lọc cứng trước khi sinh hay không (chưa kiểm chứng). Giả thuyết đóng góp của T3 nên dịch sang: **benchmark an toàn tiếng Việt + lọc cứng có truy vết**.
- Mục tiêu: so tỉ lệ bỏ sót cảnh báo giữa (i) trộn mềm kiểu ShenNongDiet và (ii) lọc cứng: loại/gắn cờ ứng viên vi phạm CONTRAINDICATED_FOR với nhóm người trong câu hỏi trước khi sinh, kèm đường đi KG làm bằng chứng.
- Dữ liệu: dùng chung KG thử và bộ câu hỏi của E1; tăng nhóm câu an toàn lên ít nhất 30-40% (thai kỳ, trẻ em, bệnh nền, tương tác thuốc tây, nhầm loài/tên địa phương), mỗi câu có danh sách cảnh báo bắt buộc do người có chuyên môn dược duyệt. Chỉ nguồn công khai, không dữ liệu bệnh nhân.
- Baseline: (1) Dense-only; (2) BM25; (3) Graph-only; (4) Hybrid trộn mềm w_g=0,2 (thiết lập ShenNongDiet); (5) Hybrid + lọc cứng (của mình); kết hợp lọc θ từ E1 nếu E1 có ích.
- Metric: Hit@1/Hit@3, MRR (so được với ShenNongDiet); **recall cảnh báo bắt buộc**, tỉ lệ khuyến nghị không phù hợp, độ chính xác từ chối (ba chỉ số tác giả đề xuất mà chưa làm); tỉ lệ truy vết bằng chứng; McNemar giữa (4) và (5), bootstrap 95% CI.
- GPU: không bắt buộc nếu dùng LLM qua API và embedding nhỏ; nếu chạy LLM mở 7-8B hoặc embedding lớn cục bộ cần GPU khoảng 16-24 GB. Không fine-tune ở bước này.
- Ghi chú: E1 và E2 chạy chung một KG và một bộ câu hỏi để tiết kiệm công gán nhãn.

## E5 (T1) Bộ câu hỏi đối chứng: cố định câu hỏi, chỉ đổi mốc áp dụng

- Nguồn: RES-73/RES-75/RES-77, bài *GlobalHRBench* (arXiv 2611.29852, `papers/2026-11-30-globalhr-bench-legal-qa.md`). Bài cố định sự kiện, luật và kết luận, chỉ đổi ngôn ngữ câu hỏi để đo riêng ảnh hưởng của ngôn ngữ (1.920 prompt); thêm ablation bằng chứng: có đoạn luật quyết định / thêm đoạn khu vực khác gây nhiễu / bỏ đoạn quyết định. Bài không có trục thời gian, nên giả thuyết T1 không đổi; chỉ mượn thiết kế đối chứng.
- Mục tiêu: đo riêng ảnh hưởng của **mốc áp dụng** (ngày hỏi, khoá tuyển sinh) lên câu trả lời quy chế: cùng một câu hỏi, đáp án đúng đổi theo phiên bản văn bản còn hiệu lực.
- Dữ liệu: văn bản **công khai** của Bộ GD&ĐT (quy chế đào tạo và văn bản sửa đổi/thay thế); mỗi câu hỏi gốc nhân thành 2-4 biến thể mốc áp dụng (trước/sau sửa đổi), đáp án và Điều căn cứ do người duyệt. Không dùng văn bản nội bộ trường.
- Baseline: (1) LLM closed-book; (2) RAG không thời gian; (3) RAG + đưa đúng đoạn văn bản còn hiệu lực (trần trên); (4) của mình (đồ thị phiên bản, E3). Ablation kiểu GlobalHRBench: thêm đoạn phiên bản cũ làm nhiễu; bỏ đoạn phiên bản quyết định.
- Metric: strict pass theo rubric (đúng kết luận + đúng Điều căn cứ còn hiệu lực); **mức giảm tương đối giữa mốc tốt nhất và kém nhất** (như chỉ số language decline của bài); tỉ lệ trích Điều đã hết hiệu lực; khoảng tin cậy bootstrap 95%.
- GPU: không cần nếu dùng LLM qua API; LLM mở 7-8B cục bộ cần GPU khoảng 16 GB.
- Ghi chú: E3 nằm trên nhánh `agent/RES-33`, E4 trên `agent/RES-53-taxonet` (chưa vào `develop`); E5 dùng chung bộ câu hỏi thời gian với E3. Số liệu Bảng 1-4 của GlobalHRBench chưa kiểm chứng toàn văn, không trích khi viết bài.
