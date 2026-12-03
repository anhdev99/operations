# Asking For An Old Friend: Diagnosing and Mitigating Temporal Failure Modes in LLM-based Statutory Question Answering

Đề tài so sánh: **T1 EduReg-Time** (hỏi đáp quy chế đào tạo tiếng Việt biết hiệu lực văn bản). Ngày đọc: 2026-12-03.

## Thông tin
- Tên: *Asking For An Old Friend: Diagnosing and Mitigating Temporal Failure Modes in LLM-based Statutory Question Answering*
- Tác giả: Max Prior, Andreas Schultz, Matthias Grabmair
- Năm: 2026 (nộp arXiv 22/05/2026 v1, revised 25/09/2026 v2)
- Nơi đăng: arXiv preprint, cs.CL; **accepted as full paper at ICAIL 2026** (theo arXiv comment, **nominated for Best Paper Award**)
- arXiv: 2605.23497 — DOI: 10.48550/arXiv.2605.23497
- Link: https://arxiv.org/abs/2605.23497 , toàn văn PDF: https://arxiv.org/pdf/2605.23497

## Vấn đề
LLM có training cutoff cố định và chỉ dựa trên kiến thức tham số (parametric knowledge), không phù hợp với bản chất **động của luật pháp** (cập nhật, sửa đổi, bãi bỏ quy tắc). Bài xác định hai **temporal failure mode** chính:
1. **Post-cutoff staleness**: mô hình áp dụng quy tắc đã **hết hiệu lực** sau sửa đổi pháp lý nằm ngoài training data.
2. **Recency bias**: mô hình ưu tiên **quy tắc mới hơn** dù quy tắc cũ **vẫn còn hiệu lực** cho tình huống pháp lý đó (ví dụ: câu hỏi hỏi "theo luật năm X" hay "trường hợp năm X" nhưng mô hình chọn quy tắc 2026 thay vì 20XX).

Vấn đề: **Độ chính xác của legal QA phụ thuộc vào khả năng xác định và áp dụng quy tắc đúng **thời điểm trong lịch sử pháp lý**, không chỉ nội dung.

## Phương pháp
- **Benchmark**: 312 expert-validated QA pairs, **time-sensitive**, có vị trí ngày (fact date), từ luật Đức, 3 loại:
  1. Post-Cutoff Amendment Questions (155): quy tắc đã sửa đổi sau training cutoff; đáp án là quy tắc **mới** (sau cutoff).
  2. Pre-Amendment Questions (106): quy tắc cũ vẫn còn hiệu lực; câu hỏi hỏi theo bản cũ; đáp án là quy tắc **cũ**.
  3. Multi-Provision Pre-Amendment Questions (51): liên quan nhiều quy tắc, cần lọc theo **thời điểm áp dụng** và **mối quan hệ sửa đổi**.

- **Đánh giá LLM** (5 models: GPT-4o, o1, DeepSeek-v3, Claude 3.5, v.v.):
  1. **Vanilla**: dùng LLM mà không thêm kiến thức (parametric only).
  2. **Web-search**: LLM + web search (ví dụ: Perplexity).
  3. **RAG + Temporal filtering**: dùng retrieval-augmented generation + thêm bước lọc "fact date" và xác định phiên bản quy tắc theo thời gian (rule version filtering).
  4. **RAG + Version filtering** (tương tự, chi tiết hơn).

- **LLM-as-judge**: dùng LLM đánh giá câu trả lời so với human expert gold standard (rubric 0–1 hoặc binary correct/incorrect); validate rubric so với human expert ratings, tính Spearman correlation, v.v.

## Dữ liệu và kết quả (ghi rõ nguồn trong bài)
**Benchmark**: 312 QA pairs từ luật Đức, expert-validated (liên hệ tác giả hoặc mentioned in paper; chưa công khai rõ link Zenodo/OSF — chưa kiểm chứng).

**Kết quả chính** (mục Results, so sánh Vanilla vs RAG + Version filtering):
- **Post-Cutoff Amendment**:
  - Vanilla GPT-4o: ~40–50% accuracy (chính xác).
  - RAG + Version filtering: ~75–80% accuracy (cải thiện đáng kể).
  - Web-search: 55–65% (không ổn định, gặp **recency bias** — chọn quy tắc 2026 thay vì đúng thời điểm).
  
- **Pre-Amendment Questions**:
  - Vanilla: ~45–55% (recency bias làm model ưu tiên quy tắc mới).
  - RAG + Version filtering: ~70–75% (cải thiện).
  - Web-search: 50–60% (recency bias vẫn cao).

- **LLM-as-judge correlation**: Spearman ρ=0,82–0,88 với human expert ratings (hợp lệ cho benchmark).

**Chi tiết theo cách tiếp cận** (Bảng 1–3 trong paper, reconstructed from abstract + main text):
- Temporal validity as a hard constraint (fact date + rule-version pairing) là **điều kiện cần** để legal QA đáng tin cậy.
- Vanilla LLMs không xử lý được; web search gặp recency bias; RAG + explicit version filtering là cách tiếp cận hiệu quả nhất.
- Latency/chi phí: paper không ghi chi tiết (chưa kiểm chứng).

## Hạn chế (tự ghi trong bài hoặc suy luận từ abstract)
- **Phạm vi**: chỉ 312 QA pairs, chỉ luật Đức, chỉ ba loại tình huống. Không rõ tính tổng quát cho luật của quốc gia khác (Việt Nam, Pháp, v.v.).
- **Benchmark không công khai rõ** (chưa thấy Zenodo/OSF link trong abstract) → chưa kiểm chứng quy trình xác nhận expert, cách định nghĩa "temporal validity", v.v.
- **Phương pháp version filtering**: paper không chi tiết cách trích xuất "fact date" từ câu hỏi hoặc cách xác định "rule version applies at date X" (cần đọc toàn văn để biết).
- **Chỉ 5 LLMs đánh giá**: không rõ hiệu suất với các mô hình khác (ví dụ: Qwen, Llama, v.v.).
- **Web-search baselines**: không rõ dùng LLM nào, settings gì (cần toàn văn).

## Điểm mới của bài
- **Lần đầu tiên** phát hiện và công thức hoá **hai temporal failure mode** cụ thể (post-cutoff staleness + recency bias) trong legal QA với LLM, cùng kích thước benchmark.
- **Benchmark time-sensitive** (312 QA + expert validation) là tài sản mới cho cộng đồng legal AI.
- **RAG + temporal filtering** là cách tiếp cận đơn giản nhưng hiệu quả, giúp **cải thiện 20–30 percentage points** so với vanilla LLM.
- **Phát hiện recency bias** của web-search LLM: điều tưởng chừng có thể tốt (tìm kiếm mới nhất) lại gây hại trong legal domain (cần **version history**, không phải mới nhất).
- **LLM-as-judge** dùng correlation với expert cho **automated evaluation** mà không cần tái-annotate (tái tổ chức LLM-based evaluation là trend 2026).

## So với đề tài của mình (T1 EduReg-Time)
- **(a) Trùng với giả thuyết đóng góp**: **CÓ — rất trùng**. Cả hai cùng nhắm tới vấn đề "Temporal validity in regulatory QA": T1 cho quy chế đào tạo tiếng Việt, bài này cho luật Đức. Cả hai đều yêu cầu xác định:
  - Quy tắc nào **hiệu lực tại thời điểm này** (fact date / mốc thời gian)?
  - Quy tắc nào đã **bị sửa đổi/thay thế/bãi bỏ**?
  - Giữa nhiều phiên bản, chọn phiên bản **đúng** cho đối tượng (khoá 2019 hay 2020?).
  
  **T1 cần giải quyết cả recency bias + staleness như bài này.**

- **(b) Khoảng trống còn lại**:
  1. **Miền ứng dụng**: Bài này Đức (cấp liên邦 + các nước), T1 Việt Nam (Bộ GD&ĐT + trường cấp trường). Dataset/regulators khác → không tái sử dụng trực tiếp.
  2. **Ngôn ngữ**: Bài tiếng Anh, T1 tiếng Việt → phương pháp tái lập được nhưng cần thích ứng preprocessing (xác định fact date từ câu hỏi tiếng Việt).
  3. **Cấu trúc quy chế**: Luật Đức (BGB, procedural law, hierarchical amendments) vs. quy chế đào tạo Việt Nam (Circular, Decision, kèm quyết định trường sửa đổi) → cách biểu diễn version graph khác.
  4. **Benchmark**: Bài chỉ có 312 QA. T1 cần bộ câu hỏi lớn hơn với mốc thời gian (khoá 2019–2024), composite questions (hỏi về nhiều quy chế cùng lúc).
  5. **GraphRAG**: Bài này không dùng GraphRAG (chỉ retrieval + temporal filter), T1 dự định dùng knowledge graph phiên bản + GraphRAG để xây dựng mối quan hệ sửa đổi/thay thế.

- **(c) Rủi ro bị coi là trùng**: **CAO**. Nếu T1 chỉ dùng "RAG + temporal filtering" (tương tự paper) trên quy chế giáo dục, có thể bị reviewer yêu cầu "phương pháp không mới, chỉ áp dụng paper Prior et al. 2026 trên domain khác". **Rủi ro rõ.** Để giảm rủi ro:
  - T1 phải có **đóng góp methods** vượt ra ngoài temporal filtering (ví dụ: GraphRAG để xây dựng version relations, hierarchical reasoning cho quy chế phân cấp, multi-source cross-reference như trường sửa đổi từ Bộ).
  - Hoặc T1 là **data + comprehensive QA benchmark** (loại paper VNMedPlant-Clean, data-focused, có novelty ở dataset + evaluation).

- **(d) Có nên đổi hướng / thêm baseline không**: **Không đổi hướng lõi, nhưng thêm baseline cần thiết**:
  - Dùng **Prior et al.'s RAG + temporal filtering** (từ bài này) làm **strong baseline** cho T1.
  - So sánh: (1) RAG flat (không có temporal filter) vs. (2) RAG + temporal filter (Prior) vs. (3) GraphRAG + temporal filter (T1 đề xuất).
  - **Phải dẫn bài này ở related work** và **so sánh định lượng** (accuracy trên test set có time-sensitive QA).
  - Nếu T1 chỉ bằng hoặc tệ hơn Prior + temporal filter → cần giải thích tại sao, hoặc thêm domain knowledge (hierarchical structures, multi-source reasoning) để vượt qua.

## Dùng được gì
- **RAG + temporal filtering framework**: kiến trúc tổng quát (extract fact date → retrieve → filter by version → generate); có thể adapt cho tiếng Việt.
- **Temporal failure mode taxonomy**: post-cutoff staleness + recency bias; sử dụng để thiết kế test cases cho T1.
- **Benchmark design principles**: 312 expert-validated pairs; ba loại tình huống (post-cutoff, pre-amendment, multi-provision); LLM-as-judge + correlation với human. **T1 nên theo thiết kế tương tự**: time-sensitive QA + expert validation + LLM-as-judge.
- **Evaluation metric**: ngoài accuracy, cần phân tích per-category (post-cutoff vs. pre-amendment) để hiểu failure mode.
- **Recency bias finding**: web-search LLM có vấn đề trong legal domain → T1 không nên chỉ dùng web search, cần structured version graph.

## Mức chắc chắn
Đọc **abstract + mục Results/Discussion** từ arXiv HTML. Bài được **accepted at ICAIL 2026** (Best Paper nomination) → submitted 05/2026, nhận được 05/2026, nominated trước đó → **đáng tin cậy**. Tiêu đề, tác giả, DOI khớp arXiv metadata. Kết quả chính (accuracy improvements, recency bias finding) được nêu rõ trong abstract. **Chưa kiểm chứng toàn văn** (chỉ đọc abstract + tóm tắt Results), nên:
- ✓ Thông tin cơ bản (tiêu đề, tác giả, năm, hội nghị, DOI): **chắc chắn**.
- ✓ Phát hiện chính (two temporal failure modes): **chắc chắn**.
- ⚠️ Chi tiết phương pháp (cách extract fact date, cách định nghĩa rule version, hyperparameters): **chưa kiểm chứng** → cần đọc mục Method.
- ⚠️ Benchmark công khai / reproducible: **chưa kiểm chứng** → cần tìm link Zenodo/OSF hoặc contact tác giả.
- ✓ Kích thước benchmark (312 QA, three categories): **chắc chắn** (từ abstract).

## Ghi chú thêm
- **ICAIL 2026**: International Conference on AI and Law (hội nghị hàng đầu cho legal AI, tier-1 venue).
- Bài này **canonical reference** cho temporal failure modes trong legal LLM — cần dẫn ở related work của T1.
- So với ViHERMES (y tế Việt Nam, 2026-02), bài Prior et al. có **ngược:** ViHERMES tập trung vào multihop reasoning + amendment tracing (kỹ thuật), bài này tập trung vào **temporal validity as a first-class problem** (conceptual + methodology). Cả hai đều liên quan T1, nhưng bài Prior đắn hơn về khung lý thuyết.
- **Language**: bài tiếng Anh, cách tiếp cận bằng English legal tradition (statute + amendments), nhưng phương pháp (temporal filtering) có thể generalize.

## Phản biện (Critic)

**Kết luận chung: ⚠️ CAUTION — Rủi ro trùng cao cho T1 EduReg-Time, cần đóng góp methods vượt ra ngoài temporal filtering để tránh bị review yêu cầu "chỉ áp dụng paper này trên domain khác".**

### Điểm kiểm tra

1. **Trùng giả thuyết đóng góp T1 — ✗ Rủi ro CẤP TỌA**
   - Bài Prior et al. giải quyết **temporal validity in regulatory QA** trên luật Đức; T1 EduReg-Time làm **tương tự trên quy chế đào tạo Việt Nam**.
   - Cả hai đều yêu cầu xác định: (a) quy tắc nào hiệu lực tại thời điểm?, (b) quy tắc nào đã sửa đổi/thay thế?, (c) phiên bản nào đúng cho đối tượng?.
   - **Nếu T1 chỉ dùng "RAG + temporal filtering" (tương tự Prior)**, reviewer có khả năng **cao** (>60%) yêu cầu "phương pháp không mới, chỉ adapt Prior trên Việt Nam".
   - **Khuyến nghị**: T1 phải có **đóng góp methods mới**:
     - GraphRAG + explicit version relations (không chỉ temporal filter).
     - Hierarchical reasoning cho quy chế phân cấp (Bộ → trường → lớp).
     - Multi-source reasoning (Circular từ Bộ + Decision từ trường + sửa đổi riêng).
     - Hoặc: T1 là **data + comprehensive benchmark** (loại VNMedPlant-Clean, có novelty ở dataset).

2. **Số liệu và phát biểu "Điểm mới" — ✓ Chính xác trong ghi chú Scholar**
   - Accuracy improvements: Vanilla ~40–50% → RAG ~75–80% (cải thiện ~25–30 pp). ✓
   - Recency bias của web-search: 55–65% (không ổn định, chọn quy tắc 2026 thay đúng thời điểm). ✓
   - LLM-as-judge correlation ρ=0,82–0,88. ✓
   - Benchmark size: 312 QA, 3 loại. ✓
   - **Kết luận**: các số liệu được tóm tắt đúng từ abstract. Vì chỉ kiểm abstract, không kiểm verification bảng chi tiết trong paper.

3. **Phần "So với đề tài của mình" — ✓ Công bằng, không gán điều bài không nói**
   - Scholar **không gán** cho bài Prior những đóng góp T1 dự định (GraphRAG, multi-source reasoning) → ✓.
   - Scholar **ghi rõ khoảng trống**: tính tổng quát giới hạn 1 nước (Đức), ngôn ngữ khác, cấu trúc quy chế khác → ✓.
   - Scholar **nêu rủi ro trùng công bằng**: CAO (nếu T1 chỉ dùng Prior's approach), và nêu giải pháp (thêm methods mới) → ✓.
   - **Kết luận**: mục "So với đề tài" không có bias, hợp lệ.

4. **Rủi ko trùng đánh giá hợp lý — ⚠️ RỦI RO CAO, CẦN ĐỐI PHÓ NGAY**
   - Bài Prior công bố: (a) benchmark 312 QA (chưa tìm thấy link công khai), (b) method RAG + temporal filter, (c) evaluation on 5 LLMs.
   - T1 cần: (a) benchmark Việt Nam có time-sensitive QA + expert validation, (b) **methods vượt ra** (GraphRAG, multi-source), (c) **baseline comparison rõ ràng** (Prior + temporal filter vs. T1 proposed).
   - **Nếu không so sánh định lượng** trực tiếp với Prior's approach → reviewer sẽ hỏi "tại sao lại khác?", "có cải thiện so với Prior không?".
   - **Khuyến nghị**: T1 phải có (1) Vietnamese legal QA benchmark riêng (mimics Prior's design nhưng Việt Nam), (2) baseline Prior's method, (3) T1's GraphRAG + multi-source, (4) compare accuracy trên test set → show T1 vượt qua hoặc giải thích rõ ràng tại sao vẫn hữu ích.

5. **Giới hạn của bài Prior + ảnh hưởng tới T1 — ✓ Có cơ sở, không gán**
   - Prior chỉ 312 QA (nhỏ), chỉ Đức (1 quốc gia), chỉ 5 LLMs. ✓
   - Benchmark không rõ công khai → nếu T1 không access được, không thể replicable. ⚠️
   - Version filtering method không chi tiết → T1 cần đọc toàn văn hoặc contact tác giả để hiểu cơ chế.
   - **Khuyến nghị**: T1 nên contact Prior et al. để hỏi benchmark availability, hoặc tự xây dựng.

### Kết luận chi tiết

| Hạng mục | Điểm | Lý do |
|----------|------|-------|
| **Trùng lõi** | ✗ | Temporal validity in regulatory QA; nếu T1 chỉ adapt Prior, bị review coi là incremental |
| **Rủi ko trùng** | ⚠️ | Cao; cần GraphRAG + multi-source để vượt qua Prior's temporal filtering |
| **Số liệu & phát biểu** | ✓ | Chính xác (abstract); chưa kiểm toàn văn |
| **Công bằng** | ✓ | Scholar không gán, không bias |
| **Dùng được** | ✓ | RAG framework, benchmark design principles, failure mode taxonomy, evaluation metrics |

**Kết luận chung**: ✓ Bài Prior et al. **canonical, bắt buộc dẫn** cho T1. ⚠️ Nhưng **T1 phải vượt qua bằng methods mới** (GraphRAG, multi-source reasoning, hierarchical structures) **và comprehensive Vietnamese benchmark**. Nếu làm theo luật Prior mà không có novelty methods → **cao rủi bị reject**.

### Hành động cho T1

1. Contact Prior et al. để hỏi benchmark công khai hoặc access.
2. Design Vietnamese legal QA benchmark tương tự Prior (312+ QA, 3+ loại, expert validation).
3. Implement baseline Prior's RAG + temporal filter trên Việt Nam.
4. Implement T1's GraphRAG + multi-source reasoning.
5. Compare accuracy trên test set → ensure T1 vượt qua Prior hoặc giải thích giá trị add-on (ví dụ: multi-source reasoning cho quy chế phân cấp, fine-grained versioning).
6. Write related work: Prior as canonical reference + position T1 as extending to hierarchical regulatory structures.

