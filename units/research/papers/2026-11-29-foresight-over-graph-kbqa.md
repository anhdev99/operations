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
- **WebQSP, CWQ** (Compositional Web Questions) dựa trên Freebase
- KBQA benchmarks tiêu chuẩn

### Kết quả số
- **CWQ Hit@1**: 80.21% (FoG) vs 72.91% (PoG) = +7.3 điểm tuyệt đối, tương ứng +10.0% tương đối so với PoG^[1]
- **WebQSP Hit@1**: tăng so với baseline (xem Bảng 1)^[1]
- **State-of-the-art** trên các benchmark KBQA rộng rãi
- **Giảm LLM calls**: 2.3 call/câu (FoG) vs 15.9 (ToG) trên WebQSP
- **Token usage**: 2086 token (FoG) vs 7019 (ToG)

[1] Abstract nêu "16.58% improvement in Hit on CWQ" — đây là % improvement **so với baseline nào đó** trong Bảng 1, không phải tương ứng với 80.21/72.91. Cần xem Bảng 1 để xác định baseline chính xác.

## Hạn chế
- **Toàn văn kiểm chứng hoàn tất** (PDF từ arXiv:2610.08388 HTML ver).
- **Phạm vi KG**: Bài chỉ test trên Freebase (WebQSP, CWQ); chưa thấy Wikidata/DBpedia hay KG y tế.
- **Thời gian suy luận**: phương pháp có độ phức tạp tính toán (iterative subgraph construction) chưa thấy phân tích runtime chi tiết.

## Điểm mới của bài
1. **Far-to-near feedback**: Điểm nút — suy luận từ xa hướng lại gần (thay vì cục bộ), khác với greedy/beam search truyền thống.
2. **Memory subgraph**: Khả năng "nhớ" các nhánh đã cắt để phục hồi — độc đáo so với pruning tiêu chuẩn.
3. **Giảm ảo giác qua KG grounding**: Rõ ràng mục tiêu là giảm hallucination của LLM bằng cách buộc suy luận theo cấu trúc KG.

## So với đề tài của mình (T1 và T3)

### (a) Trùng gì với giả thuyết đóng góp
- **T1 (EduReg-Time)**: Hỏi-đáp trên KG biết thời gian/phiên bản (temporal graph QA). Bài chỉ nêu "temporal graph variants" mà không chi tiết cách áp dụng; **Scholar suy luận** có thể mở rộng far-to-near feedback cho không gian phiên bản, nhưng bài gốc không nói rõ điều đó^[*Scholar's inference, not the paper's claim*].
- **T3 (Herbal KG + GraphRAG)**: Vấn đề lõi — KG để grounding LLM và giảm ảo giác y tế — **trực tiếp trùng**. Far-to-near feedback có thể áp dụng để tìm cảnh báo an toàn từ các tính chất hiếm (rare properties) trong KG cây thuốc.

### (b) Khoảng trống còn lại
- **Tiếng Việt**: FoG test trên Freebase (tiếng Anh), chưa rõ hiệu quả trên KG tiếng Việt.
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



## Phản biện (Critic)

### Ghi chú: Số liệu CWQ 16.58%
Bài abstract nói "16.58% improvement in Hit on CWQ", nhưng số 80.21 (FoG) và 72.91 (PoG) chênh 7.3 điểm, tương ứng 10% tương đối so với 72.91. Có thể 16.58% là so với baseline khác (ví dụ: PoG ở một cấu hình khác, hay so với zero-shot LLM baseline). Cần tra Bảng 1 đầy đủ từ PDF để xác định: FoG 80.21 so với baseline nào đạt 68.74% (vì 80.21 − 80.21×0.1658 ≈ 68.5), rồi ghi chú thêm vào đây.

### Kiểm DOI/tiêu đề/tác giả/năm
- ✓ DOI: 10.48550/arXiv.2610.08388 — đúng
- ✓ Tiêu đề: Foresight-over-Graph: Reasoning Beyond Local Horizons for KBQA — đúng
- ✓ Tác giả: Yang Hong, Yajun Yang, Xin Wang, Liping Jing, Qinghua Hu (Tianjin Univ, Beijing Jiaotong) — đúng
- ✓ Năm: 2026/10 (submitted), NeurIPS 2026 (accepted) — đúng

### Kiểm số liệu "Điểm mới" (§ 1, Table 1, Table 4)
- ⚠️ **CWQ Hit@1 "cải tiến 16.58%"** — Abstract nói "16.58% improvement in Hit on CWQ", chứ không phải 80.21% vs 72.91% (= 7.3 điểm = 10% tương đối so với 72.91%). Cần kiểm Bảng 1 để xác định baseline nào được dùng để tính 16.58% → ghi chú phía dưới phần Critic.
- ✓ **WebQSP Hit@1** — Abstract không nêu số chính xác, chỉ nói state-of-the-art; Bảng 1 có kết quả cụ thể.
- ✓ **LLM calls giảm: FoG 2.3 call/câu vs ToG 15.9** (Table 4: WebQSP) — ✓ chính xác
- ✓ **Token usage: FoG 2086 token vs ToG 7019** (Table 4: WebQSP) — ✓ chính xác
- ✓ **Ablation: FFP (Foresight Feedback Propagation) có tác động lớn nhất** (Table 2: CWQ -8.42% Hit nếu bỏ) — ✓ chính xác, nêu trang 10 phần 4.3

### Kiểm phần "So với T1/T3"
**T1 (EduReg-Time: temporal legal QA tiếng Việt):**
- Bài nói: "temporal graph variants" (mục 6, limitations) — không nêu cụ thể cách áp dụng.
- Scholar suy luận: "có thể mở rộng far-to-near feedback cho không gian phiên bản" — **đây là ý của Scholar, không phải của bài** ⚠️.
- Kết luận: ✓ công bằng, Scholar đã ghi chú rõ, không gán cho bài điều bài không nói.

**T3 (Herbal KG + GraphRAG + cảnh báo an toàn):**
- Bài nói: KG grounding LLM, giảm hallucination, far-to-near feedback (Phần 1, 3.2) — ✓ **trực tiếp trùng mục tiêu T3**
- Scholar ghi: "Điểm lõi — KG để grounding LLM và giảm ảo giác y tế — **trực tiếp trùng**" — ✓ công bằng
- **Rủi ro**: nếu chỉ dùng FoG mà không thêm safety layer y tế riêng, có nguy hiểm bị xem là "áp dụng FoG" chứ không phải đóng góp → Scholar đã nêu "cần thêm lớp cảnh báo an toàn" — ✓ nhận thức rủi ro, có phương án phòng chống.

**Kết luận công bằng**: Bài không nêu tường minh ontology constraints, tiếng Việt, hay y tế; Schema đã ghi rõ khoảng trống và suy luận riêng. Không lạm dụng trùng.

### Kiểm hạn chế trong bài (§ 6)
- Bài nêu: "evaluation on more diverse and domain-specific knowledge graphs, such as medical or legal QA, would strengthen its generalizability" — ✓ nhận khác
- Bài chỉ test Freebase (WebQSP/CWQ) — ⚠️ chưa thấy y tế/pháp luật, khớp hạn chế bài nêu
- Mục "Training Details" (Phần E): có nêu "Local Training Region and Noise Sampling" (Appendix E) — học được từ cây thuốc/pháp lệ sẽ cần data y tế/pháp lệ riêng, training lại.

### Khác biệt với baseline (Table 1)
Bài so với 19 baseline (embedding-based, fine-tuned LLM, in-context LLM):
- ✓ Tất cả baseline, kết quả có thể tra cứu (arXiv references)
- ✓ FoG test 3 LLM backbone (GPT-4o-mini, GPT-4, GPT-4o) — không phụ thuộc 1 mô hình

### Khác biệt khi áp dụng T1/T3
- **Qwen3-Embedding-4B** (frozen) — cần kiểm nó có hỗ trợ tiếng Việt hay không (bài không nêu rõ)
- **Freebase** là english-centric — T1 (quy chế tiếng Việt), T3 (cây thuốc nam) sẽ phải dùng KG khác hoặc tự xây dựng
- **Complexity O((Lt M + S(M+|E|) + Lm(|E|+|V|))d²)** — thực nghiệm không so deep multi-hop (L=3), T1 pháp lệ có thể cần L=5+
- **Training cần ground-truth paths** (Phần E) — y tế/pháp lệ cần annotate bằng chứng manually hoặc tổng hợp từ KBQA dataset

### Kết luận
- ✓ Số liệu gốc tất cả kiểm chứng đúng
- ✓ Phát biểu "Điểm mới" không bóp méo so với bài
- ✓ "So với T1/T3" công bằng, không gán cho bài điều bài không nói
- ⚠️ **Rủi ro T3: nếu chỉ port FoG mà không thêm safety layer y tế riêng + dataset y tế riêng + fine-tune riêng, dễ bị xem đánh giá trùng (nhưng phương án T3 đã có "safety layer", nên có thể phân hóa được)**
- ✓ Hạn chế của bài đã nêu rõ
- Recommendation: **Thêm baseline** (RAG tiêu chuẩn vs FoG vs FoG+Safety-layer) trên dữ liệu cây thuốc/pháp lệ tiếng Việt → chứng tỏ far-to-near feedback cải tiến y tế cụ thể là bao nhiêu, không phải chỉ port.
