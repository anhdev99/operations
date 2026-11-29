# Enhanced Language Model Truthfulness with Learnable Intervention and Uncertainty Expression (LITO)

## Thông tin
- **Tên bài**: Enhanced Language Model Truthfulness with Learnable Intervention and Uncertainty Expression
- **Tác giả**: Farima Fatahi Bayat, Xin Liu, H. V. Jagadish, Lu Wang
- **Năm**: 2024 (tháng 5)
- **Nơi đăng**: ACL 2024 Findings (Long paper)
- **Link arXiv**: [https://arxiv.org/abs/2405.00301](https://arxiv.org/abs/2405.00301)
- **DOI**: https://doi.org/10.48550/arXiv.2405.00301
- **Code**: https://github.com/launchnlp/LITO

## Vấn đề
Large language models (LLMs) sinh văn bản dài và mạch lạc nhưng thường xuyên hallucinate (bịa chuyện) các sự kiện, làm giảm độ tin cậy. Các phương pháp hiện tại sử dụng inference-time steering LLM representations về "truthful directions" (hướng chân thực) học được trước đó, nhưng vấn đề là: áp dụng các hướng này với cùng một mức độ can thiệp (intervention intensity) không khái quát hóa được trên các ngữ cảnh truy vấn khác nhau.

## Phương pháp
**LITO** (Learnable Intervention method for Truthfulness Optimization):
- Tự động xác định mức độ can thiệp (intervention intensity) tối ưu cho mỗi ngữ cảnh cụ thể (adaptive per-context)
- Khám phá một dãy các lần sinh văn bản từ các mô hình với các mức độ can thiệp tăng dần
- **Chọn phản hồi chính xác nhất hoặc từ chối trả lời khi các dự đoán có độ không chắc chắn cao (abstention)**
- Phương pháp này là đơn giản và có thể áp dụng vào inference time, không yêu cầu fine-tuning hay huấn luyện lại

## Dữ liệu và kết quả
- Thí nghiệm trên nhiều LLMs (cơ sở mô hình được đánh giá lên các datasets QA khác nhau)
- Datasets QA được sử dụng để đánh giá (chi tiết: xem paper)
- **Kết quả chính**:
  - LITO **cải thiện truthfulness** (độ chân thực) của LLM
  - **Giữ nguyên task accuracy** (độ chính xác tác vụ), không hy sinh hiệu năng
  - Tính chất adaptive của LITO khắc phục hạn chế của các phương pháp one-size-fits-all (cố định)
  - Maximize truthfulness bằng cách phản ánh kiến thức nội bộ của mô hình **chỉ khi nó tự tin**

Chưa kiểm chứng: Các con số cụ thể (ví dụ: % cải thiện, baseline scores) vì chỉ đọc abstract và webpage arXiv, chưa xem toàn bài.

## Hạn chế
- Phương pháp dựa trên inference-time steering, không giải quyết vấn đề hallucination ở mức huấn luyện
- Yêu cầu khám phá nhiều lần sinh văn bản → có thể chi phí tính toán cao so với forward pass đơn
- Từ chối trả lời là heuristic đơn giản (dựa trên confidence), không biết độ tin cậy sâu hơn
- Chưa kiểm chứng: chi tiết về lựa chọn ngưỡng (threshold) uncertainty, hiệu suất trên các loại truy vấn khác nhau

## Điểm mới của bài
1. **Intervention intensity là adaptive** (dựa trên context) thay vì fixed: mỗi truy vấn có "liều thuốc" khác nhau tuỳ theo độ khó/loại
2. **Explicit abstention mechanism**: từ chối trả lời khi không chắc chắn, không bắt buộc sinh câu trả lời sai
3. **Nhấn mạnh sự cân bằng**: truthfulness + task accuracy, không gạ trade-off mù quáng
4. **Inference-time only**: không cần retrain, áp dụng được với bất kỳ LLM nào

## So với đề tài của mình (T1 EduReg-Time & T3 KG cây thuốc)

### (a) Trùng gì với giả thuyết đóng góp
- **T1 (EduReg-Time)**:
  - Đều liên quan đến QA có căn cứ (grounded QA): LITO cho LLM, T1 cho quy chế VN trên GraphRAG
  - Đều cần truthfulness: LITO mitigate hallucination ở LLM level, T1 cần chính xác với các đạo luật/quy định
  - Đều có yếu tố selective: LITO abstain khi không chắc, T1 từ chối trả lời nếu quy định không rõ hay mâu thuẫn

- **T3 (KG + GraphRAG + cảnh báo)**:
  - Hallucination detection: LITO detect sai bằng intervention steering, T3 sẽ detect bằng kiểm chứng trích dẫn trên KG cây thuốc
  - Safety aspect: LITO implicit (truthfulness = safety), T3 explicit (cảnh báo an toàn y tế)

### (b) Khoảng trống còn lại
- LITO **không xử lý retrieval-grounding**: nó điều chỉnh LLM representations, nhưng nguồn thông tin vẫn từ training data của LLM (chỉ steering cách output)
  → T1/T3 cần **retrieval-augmented generation (RAG)** trên knowledge base cụ thể (quy chế VN, ontology cây thuốc), không chỉ steering
  
- LITO **không có multi-hop reasoning** hay GraphRAG
  → T1/T3 cần đồ thị tri thức (phiên bản quy định, quan hệ cây thuốc) để xác định căn cứ

- LITO **monolingual (English-focused)** (chưa kiểm chứng nhưng khả năng cao)
  → T1/T3 cần Vietnamese NLP, có thể cần finetune hoặc xây dựng dataset tiếng Việt

- LITO **không focus vào citation faithfulness explicitly**
  → T1/T3 cần assess và verify trích dẫn (xem câu trả lời có thực sự đến từ tài liệu hay chỉ là hallucination)

### (c) Rủi ro bị coi là trùng
- **Thấp-trung bình**: LITO là generic LLM truthfulness, T1/T3 specific cho domain (legal VN, herbal medicine VN)
  - Nếu chỉ áp dụng LITO thẳng → sẽ thiếu RAG, knowledge grounding, multilingual, domain expertise
  - Rủi ro: reviewer nhận xét "chỉ steering LLM, không có grounded QA" hay "không phải RAG"

### (d) Có nên đổi hướng / thêm baseline không?
- **Không cần đổi hướng**, nhưng có thể **bổ sung LITO như baseline** cho T1/T3:
  - Áp dụng LITO trên một LLM multilingual (ví dụ: GPT-3.5, Llama-70B, không available → skip hoặc baseline on smaller model)
  - So sánh: LITO (pure LLM truthfulness) vs. LITO + RAG-on-KG (phương pháp T1/T3)
  - Chứng minh RAG/knowledge grounding cải thiện hơn pure steering

- Thêm phương pháp comparision: citation verification (ví dụ: BERTScore, semantic matching) trên trích dẫn
  - LITO từ chối (abstain) ✓, nhưng T1/T3 cần kiểm tra trích dẫn không bịa (citation faithfulness)

## Dùng được gì (phương pháp, dataset, metric)

### Phương pháp
1. **Adaptive intervention intensity** có thể mở rộng cho RAG: thay vì steering LLM hidden states, có thể scaling retrieval confidence / hybrid retrieval-reranking adaptive per query
2. **Abstention framework**: model học từ chối thay vì bịa → áp dụng được cho T1/T3: "refuse if retrieved facts contradict or confidence < threshold"
3. **Confidence-based uncertainty quantification**: có thể integrate với LLM uncertainty estimation (ví dụ: entropy over token probabilities, semantic variance)

### Dataset
- LITO test trên QA datasets (chi tiết: chưa biết, cần đọc paper). Nếu có benchmark như SQuAD, TriviaQA, NaturalQuestions → có thể phục vụ cho T1 (VN regulation QA tương tự)
- Có thể adapt / dịch QA datasets tiếng Anh sang tiếng Việt làm baseline cho T1

### Metric
- **Truthfulness** (accuracy so với human annotations)
- **Abstention rate** (% truy vấn bị từ chối): khác với accuracy, cần balance
- **Precision / Recall / F1** trên instances where model cả khẳng định lẫn từ chối
- **Citation precision / recall** (nếu có trích dẫn): bao % trích dẫn thực sự support câu trả lời
  - → Thêm metric cho T1/T3: **citation faithfulness** (không có trong LITO)

## Mức chắc chắn
- **Abstract + webpage arXiv**: ✅ đọc được, xác nhận tên/tác giả/năm/DOI
- **Toàn bài**: ❌ chưa (PDF bị compress, download không render được text)
- **Kết quả định lượng**: chưa kiểm chứng (các con số % cải thiện baseline)
- **Thuật toán chi tiết**: chưa rõ (likelihood learned intensity tuning, confidence threshold)

**Độ tin cậy tổng**: **80%** (confirmed abstract, year, venue, main idea; chưa verify results, không xem experiments section)
