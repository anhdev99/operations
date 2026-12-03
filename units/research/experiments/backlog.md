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

## E6 (T1) Đồ thị phiên bản so với RAG lọc theo ngày (Prior et al.) trên benchmark thời gian Đức và bộ câu hỏi quy chế Việt Nam

- Nguồn: RES-88 → RES-89/RES-91/RES-92, bài *Asking For An Old Friend: Diagnosing and Mitigating Temporal Failure Modes in LLM-based Statutory Question Answering* (Prior, Schultz, Grabmair; arXiv 2605.23497, ICAIL 2026; `papers/2026-12-03-asking-old-friend-temporal-legal.md`). Bài đã làm phần "trả lời theo đúng phiên bản còn hiệu lực": trích ngày áp dụng bằng regex rồi lọc phiên bản (RAG-kNN, RAG-ToC), outcome correctness tăng mạnh so với Vanilla (ví dụ Claude Sonnet 3.7 câu sau cutoff 24,35% → 86,96% với RAG-kNN, Bảng 1). **Giả thuyết T1 phải đổi**: "RAG biết hiệu lực văn bản" không còn mới; đóng góp phải nằm ở đồ thị quan hệ sửa đổi/thay thế/bãi bỏ (nhiều văn bản, nhiều cấp Bộ → trường) và bộ câu hỏi tiếng Việt, và phải thắng RAG lọc theo ngày.
- Mục tiêu: chứng minh đồ thị phiên bản (E3) hơn RAG lọc theo ngày ở các câu mà lọc theo ngày không đủ: nhiều điều khoản cùng lúc (giống nhóm Multi-Provision của bài, nơi RAG thấp nhất), văn bản sửa đổi một phần, văn bản cấp trường thay đổi theo văn bản cấp Bộ.
- Dữ liệu: (1) benchmark công khai của bài, https://github.com/TUMLegalTech/temporal_bias (312 câu luật Đức: 115 / 113 / 84; kiểm license trước khi dùng) để tái lập baseline; (2) bộ câu hỏi thời gian tiếng Việt dùng chung với E3/E5, chỉ từ văn bản **công khai** của Bộ GD&ĐT, chia đúng 3 nhóm như bài để so được. Không dùng văn bản nội bộ trường.
- Baseline: (1) Vanilla; (2) RAG không lọc thời gian; (3) RAG-kNN + lọc ngày (k=6, như bài); (4) RAG-ToC + lọc ngày; (5) của mình: đồ thị phiên bản + lọc theo mốc áp dụng (E3).
- Metric: theo rubric của bài, tách 4 phần (outcome, reasoning, legal basis, version), báo theo từng nhóm câu; tỉ lệ trích phiên bản đã hết hiệu lực; LLM-as-judge kiểm lại với người chấm trên mẫu con (bài báo r=0,853, κ=0,751, mục 4.6), báo κ của mình.
- GPU: không cần nếu dùng LLM qua API; embedding chạy CPU được (bài nhỏ, 312 câu). Chạy LLM mở 7-8B cục bộ cần GPU khoảng 16 GB.
- Ghi chú: E3 (nhánh `agent/RES-33`) và E5 (PR #25) chưa vào `develop`; E6 dùng chung bộ câu hỏi với hai mục đó. Nhóm Multi-Provision là chỗ RAG của bài yếu nhất (ChatGPT-5.2 RAG-ToC 61,90%), nên nhắm điểm khác biệt ở đây.
