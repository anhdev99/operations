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

## E7 (T2) Từ chối có kiểm soát trên điểm xác minh cặp ảnh kiểu FieldGuideRAG, cây thuốc nam dễ nhầm

- Nguồn: RES-93, bài FieldGuideRAG (arXiv 2610.40971, `papers/2026-12-04-fieldguidera-vlm-species.md`). Bài đã có VLM đóng băng xác minh yes/no từng cặp ảnh truy vấn – ảnh nút, cạnh nhầm lẫn khai thác từ lỗi retriever (Bảng 10) và AUROC open-set (Bảng 2: CUB 0,82, iNat 0,60–0,69). Bài không báo risk–coverage, accuracy@coverage hay calibration của p_v, không có ảnh tiêu bản/phòng thí nghiệm. Giả thuyết T2 nên dịch sang: **điểm xác minh cặp ảnh có calibration tốt hơn softmax của bộ phân loại không, và từ chối theo ngưỡng có giảm lỗi trên cặp cây thuốc dễ nhầm không**.
- Mục tiêu: so accuracy@coverage và AURC giữa (i) bộ phân loại + softmax (E4), (ii) xác minh cặp ảnh kiểu FieldGuideRAG với ngưỡng trên max p_v, (iii) (ii) + conformal (APS) trên p_v; đo riêng trên tập cặp dễ nhầm và khi ảnh nút là ảnh phòng thí nghiệm còn truy vấn là ảnh thực địa.
- Dữ liệu: ViMeLeaf / VNMedPlant-Clean (ảnh công bố được); mỗi loài 1 ảnh nút + 2 truy vấn test + 2 dev như thiết lập iNat của bài; tập cặp dễ nhầm do người có chuyên môn duyệt; open-set bằng cách bỏ nút của một số loài. Không dùng dữ liệu bệnh nhân.
- Baseline: (1) SigLIP retriever; (2) zero-shot VLM chọn tên; (3) multi-image RAG K=4; (4) FieldGuideRAG pool (cài lại theo Mục 3, chưa có mã thì ghi rõ); (5) (4) + confusion edges khai thác từ tập dev; (6) bộ phân loại tốt nhất của E4.
- Metric: top-1, accuracy@coverage 80/90%, AURC, ECE của p_v trước/sau temperature scaling, AUROC open-set; McNemar giữa (5) và bản có từ chối. Báo 3 lần bốc ảnh nút như Bảng 6 của bài.
- GPU: có. Qwen2.5-VL-7B / Qwen3-VL-8B 16-bit cần khoảng 18–20 GB, không vừa RTX 3060 12GB (cần lượng tử 4-bit, ghi rõ nếu dùng) hoặc chạy trên Colab (chủ nhóm tự chạy). Bài báo 0,67 giây/truy vấn trên H100 (Bảng 6).
- Ghi chú: E4 (nhánh `agent/RES-53-taxonet`, chưa merge) và E7 dùng chung dữ liệu và tập cặp dễ nhầm.
