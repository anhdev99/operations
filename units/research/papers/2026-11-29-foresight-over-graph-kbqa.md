# Foresight-over-Graph (FoG): Reasoning Beyond Local Horizons for KBQA

## Thông tin
- **Tiêu đề**: Foresight-over-Graph: Reasoning Beyond Local Horizons for Knowledge Base Question Answering
- **Tác giả**: Yang Hong, Yajun Yang, Xin Wang, Liping Jing, Qinghua Hu
- **Năm**: 2026 (tháng 10)
- **Nơi đăng**: arXiv:2610.08388 (cs.CL) | NeurIPS 2026 (accepted)
- **Link**: https://arxiv.org/abs/2610.08388
- **DOI**: 10.48550/arXiv.2610.08388

## Vấn đề
Large Language Models (LLM) gặp **ảo giác** (hallucination) trên các tác vụ chuyên sâu về kiến thức (knowledge-intensive tasks). Knowledge graphs (KG) cung cấp grounding có cấu trúc, có thể diễn giải và cập nhật được, nhưng các phương pháp dùng LLM để suy luận trên đồ thị hiện tại phụ thuộc vào **tìm kiếm tham lam** (hop-wise greedy) hoặc **beam search** trong quá trình lấy bằng chứng.

**Vấn đề lõi**: Quyết định cục bộ (local decision) là "ngó cận" (myopic) — bằng chứng yếu gần nguồn có thể trở nên quan trọng sau khi khám phá sâu hơn, dẫn tới loại bỏ sớm các nhánh chứa câu trả lời và khó phục hồi chuỗi suy luận.

## Phương pháp
**Foresight-over-Graph (FoG)** — framework lấy bằng chứng có nhận thức "tiền kiến" (foresight-aware) cho KBQA:

1. **Far-to-near feedback**: Thay vì quyết định cục bộ từ gần nguồn, FoG sử dụng phản hồi từ xa đến gần để hướng dẫn tìm kiếm đường dẫn.
2. **Question-relevant evidence subgraph**: Xây dựng lặp đi lặp lại một đồ thị con bằng chứng có liên quan đến câu hỏi, không loại bỏ sớm.
3. **Memory subgraph**: Duy trì một đồ thị con bộ nhớ nhỏ gọn hỗ trợ tiếp tục tìm kiếm và phục hồi các nhánh đã "cắt".

## Dữ liệu và kết quả

### Benchmark
- WebQSP, CWQ (Compositional Web Questions)
- KBQA benchmarks tiêu chuẩn

### Kết quả số
- **CWQ Hit@1**: cải tiến 16.58% so với baseline cùng quy mô
- **State-of-the-art** trên các benchmark KBQA rộng rãi
- **Giảm LLM calls**: tiết kiệm cuộc gọi LLM và mã thông báo
- **Token usage**: giảm đáng kể (chưa kiểm chứng mức độ chính xác từ toàn văn)

## Hạn chế
- **Chỉ có abstract**: toàn văn chưa quyết được; số liệu chi tiết từ toàn văn chưa xác minh.
- **Phạm vi KG không rõ**: abstract không nêu rõ có thử trên KG y tế hay chỉ trên DBpedia/Wikidata.
- **Thời gian suy luận**: phương pháp có độ phức tạp tính toán (iterative subgraph construction) chưa thấy phân tích runtime chi tiết.

## Điểm mới của bài
1. **Far-to-near feedback**: Điểm nút — suy luận từ xa hướng lại gần (thay vì cục bộ), khác với greedy/beam search truyền thống.
2. **Memory subgraph**: Khả năng "nhớ" các nhánh đã cắt để phục hồi — độc đáo so với pruning tiêu chuẩn.
3. **Giảm ảo giác qua KG grounding**: Rõ ràng mục tiêu là giảm hallucination của LLM bằng cách buộc suy luận theo cấu trúc KG.

## So với đề tài của mình (T1 và T3)

### (a) Trùng gì với giả thuyết đóng góp
- **T1 (EduReg-Time)**: Hỏi-đáp trên KG biết thời gian/phiên bản (temporal graph QA), cách suy luận từ xa của FoG có thể áp dụng: truy vấn trong không gian phiên bản (temporal graph variants).
- **T3 (Herbal KG + GraphRAG)**: Vấn đề lõi — KG để grounding LLM và giảm ảo giác y tế — **trực tiếp trùng**. Far-to-near feedback có thể áp dụng để tìm cảnh báo an toàn từ các tính chất hiếm (rare properties) trong KG cây thuốc.

### (b) Khoảng trống còn lại
- **Tiếng Việt**: FoG test trên Wikidata/DBpedia (Anh), chưa rõ hiệu quả trên KG tiếng Việt.
- **Ontology constraint**: Bài không nêu tường minh cách ràng buộc ontology (ví dụ: miền giá trị, loại thực thể tiếng Việt).
- **Safety warning**: Chưa có cơ chế cảnh báo an toàn y tế tích hợp (cần custom cho T3).

### (c) Rủi ro bị coi là trùng
- **Trung bình**: Nếu chỉ dùng FoG để suy luận trên KG cây thuốc tiêu chuẩn mà không thêm cảnh báo, có nguy hiểm bị cho là "áp dụng FoG, chứ không phải đóng góp" → Cần thêm **lớp cảnh báo an toàn** (safety layer) riêng cho TN y tế.

### (d) Có nên đổi hướng/thêm baseline?
- **Không đổi hướng**: FoG là baseline tốt cho GraphRAG ontology-aware.
- **Thêm baseline**: So sánh với RAG tiêu chuẩn (không KG-guided), GraphRAG vanilla, và FoG → chứng minh far-to-near cải tiến bao nhiêu trên dữ liệu cây thuốc/quy chế.

## Dùng được gì (phương pháp, dataset, metric)

### Phương pháp
- **Far-to-near feedback mechanism**: Có thể mở rộng cho temporal graph (T1) hoặc domain-specific KG (T3).
- **Memory subgraph for recovery**: Duy trì các nhánh suy luận để có thể quay lại (trace explainability).
- **LLM-guided graph traversal**: Mô hình thiết kế nhắm đúng vấn đề mình gặp.

### Dataset
- Chưa đề xuất dataset tiếng Việt; sẽ cần xây dựng KBQA tiếng Việt hoặc adapter cho DBpedia tiếng Việt.

### Metric
- **Hit@K**: tiêu chuẩn KBQA (kiểm tra câu trả lời chính xác).
- **Hallucination rate** / **correctness rate**: cần đo lường trên QA y tế tiếng Việt.

## Mức chắc chắn
**Chỉ abstract** — toàn văn chưa quyết được từ arXiv (PDF chưa tải). Thông tin từ abstract và ghi chú NeurIPS. Số liệu cụ thể từ toàn văn chưa kiểm chứng.
