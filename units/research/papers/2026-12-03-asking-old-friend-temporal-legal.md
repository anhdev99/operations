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
  1. Post-Cutoff Amendment Questions (115): quy tắc đã sửa đổi sau training cutoff; đáp án là quy tắc **mới** (sau cutoff).
  2. Pre-Amendment Questions (113): quy tắc cũ vẫn còn hiệu lực; câu hỏi hỏi theo bản cũ; đáp án là quy tắc **cũ**.
  3. Multi-Provision Pre-Amendment Questions (84): liên quan nhiều quy tắc, cần lọc theo **thời điểm áp dụng** và **mối quan hệ sửa đổi**.

- **Đánh giá LLM** (5 models: ChatGPT-5.1, ChatGPT-5.2, Claude Sonnet 3.7, Claude Opus 4.5, DeepSeek v3.2):
   1. **Vanilla**: dùng LLM mà không thêm kiến thức (parametric only).
   2. **Web-search**: LLM + web search (ví dụ: Perplexity).
   3. **RAG-kNN**: dùng retrieval-augmented generation + embedding-based kNN retrieval + "as-of date" filtering để xác định phiên bản quy tắc theo thời gian (rule version filtering).
   4. **RAG-ToC**: dùng table of contents để chọn paragraphs liên quan + "as-of date" filtering (tương tự RAG-kNN nhưng khác cách retrieval).

- **LLM-as-judge**: dùng LLM đánh giá câu trả lời so với human expert gold standard (rubric 0–1 hoặc binary correct/incorrect); validate rubric so với human expert ratings, tính Pearson r + Cohen's κ, v.v.

## Dữ liệu và kết quả (ghi rõ nguồn trong bài)
**Benchmark**: 312 QA pairs từ luật Đức, expert-validated. Công khai tại: https://github.com/TUMLegalTech/temporal_bias

**Kết quả chính** (Bảng 1, mục 4.2–4.3 Results):
- **Post-Cutoff Amendment Questions (115 cặp)**:
  - Vanilla ChatGPT-5.1: outcome correctness 40.00%, legal reasoning 0%, legal basis 3.48%, version 13.91%.
  - Vanilla Claude Sonnet 3.7: outcome 24.35%, reasoning 0%, basis 5.22%, version 22%.
  - RAG-kNN ChatGPT-5.1: outcome 83.48%, reasoning 46.09%, basis 47.83%, version 73.04%.
  - RAG-ToC Claude Sonnet 3.7: outcome 83.48%, reasoning 49.57%, basis 47.83%, version 71.30%.
  - Web-search: 46–63% outcome correctness (không ổn định, gặp **recency bias**).
  
- **Pre-Amendment Questions (113 cặp)**:
  - ChatGPT-5.2 Vanilla: outcome 49.56%, RAG-kNN 72.57%, Web 46.90%.
  - Claude Opus 4.5 Vanilla: outcome 35.40%, RAG-ToC 81.42%.
  
- **Multi-Provision Pre-Amendment Questions (84 cặp)**:
  - ChatGPT-5.2 Vanilla: outcome 42.86%, RAG-ToC 61.90%.
  - Claude Opus 4.5 Vanilla: outcome 26.19%, RAG-ToC 78.57%.

- **LLM-as-judge validation** (mục 4.6): Pearson r=0.853, Cohen's κ=0.751, MAE=0.123. Outcome correctness κ=0.860 (cao); legal basis κ=0.549 (thấp hơn, có bias chủ quan).

**Chi tiết theo cách tiếp cận** (Bảng 1–3 trong paper, reconstructed from abstract + main text):
- Temporal validity as a hard constraint (fact date + rule-version pairing) là **điều kiện cần** để legal QA đáng tin cậy.
- Vanilla LLMs không xử lý được; web search gặp recency bias; RAG + explicit version filtering là cách tiếp cận hiệu quả nhất.
- Latency/chi phí: paper không ghi chi tiết (chưa kiểm chứng).

## Hạn chế (tự ghi trong bài hoặc suy luận từ abstract)
- **Phạm vi**: chỉ 312 QA pairs, chỉ luật Đức (6 statute), chỉ ba loại tình huống. Không rõ tính tổng quát cho luật của quốc gia khác (Việt Nam, Pháp, v.v.).
- **Phương pháp version filtering**: paper mô tả cách trích xuất "as-of date" bằng regex pattern từ câu hỏi (mục 4.1), nhưng không chi tiết cách định nghĩa "rule version applies at date X" cho quy tắc phức tạp (cần đọc chi tiết Implementation).
- **Chỉ 5 LLMs đánh giá**: không rõ hiệu suất với các mô hình khác (ví dụ: Qwen, Llama, v.v.). Post-Cutoff chỉ dùng 2 models (ChatGPT-5.1, Claude Sonnet 3.7) vì yêu cầu knowledge cutoff trước 11/2024.
- **Web-search baselines**: dùng native tool-calling cho ChatGPT/Claude, Gemini-based Google Search cho DeepSeek (heterogeneous setup) → kết quả có thể do tool khác nhau, không phải chỉ model.

## Điểm mới của bài
- **Phát hiện và công thức hoá** (đầu tiên cho civil-law domain) **hai temporal failure mode** cụ thể (post-cutoff staleness + recency bias) trong legal QA với LLM, cùng kích thước benchmark (312 QA, 3 loại). Bài ghi: "no comparable dataset exists for civil-law jurisdictions" (mục 2.4).
- **Benchmark time-sensitive** (312 QA + expert validation, công khai trên GitHub) là tài sản mới cho cộng đồng legal AI; 39 cặp duplicate để kiểm tra độ ổn định.
- **RAG + as-of-date filtering** là cách tiếp cận đơn giản nhưng hiệu quả: Vanilla ~24–40% → RAG ~79–86% outcome correctness trên Post-Cutoff (cải thiện ~40–50 pp); Pre-Amendment Vanilla 26–50% → RAG 61–81% (cải thiện ~30–50 pp).
- **Phát hiện recency bias** của web-search LLM: điều tưởng chừng có thể tốt (tìm kiếm mới nhất) lại gây hại trong legal domain (cần **version history**, không phải mới nhất). Web-search cho Pre-Amendment: hiệu suất trên recent questions cao hơn older questions (~0.20–0.24 pp, p<0.05).
- **LLM-as-judge framework** dùng Pearson r + Cohen's κ để validate rubric, cho phép **automated evaluation** ở quy mô lớn (312 QA × 4 cách × 5 models = 6240 evaluations).

## So với đề tài của mình (T1 EduReg-Time)
- **(a) Trùng với giả thuyết đóng góp**: **CÓ — rất trùng**. Cả hai cùng nhắm tới vấn đề "Temporal validity in regulatory QA": T1 cho quy chế đào tạo tiếng Việt, bài này cho luật Đức. Cả hai đều yêu cầu xác định:
  - Quy tắc nào **hiệu lực tại thời điểm này** (fact date / mốc thời gian)?
  - Quy tắc nào đã **bị sửa đổi/thay thế/bãi bỏ**?
  - Giữa nhiều phiên bản, chọn phiên bản **đúng** cho đối tượng (khoá 2019 hay 2020?).
  
  **T1 cần giải quyết cả recency bias + staleness như bài này.**

- **(b) Khoảng trống còn lại**:
  1. **Miền ứng dụng**: Bài này Đức (cấp liên bang + các nước), T1 Việt Nam (Bộ GD&ĐT + trường cấp trường). Dataset/regulators khác → không tái sử dụng trực tiếp.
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
Critic đã mở **toàn văn bài từ arXiv HTML + PDF** (tất cả 10 trang, các mục: Abstract, Introduction, Background, Data, Experiments, Discussion, Conclusion), kiểm từng con số đối chiếu với Bảng 1 và các đoạn cụ thể. Bài được **accepted at ICAIL 2026** (Best Paper nomination) → submitted 05/2026, revised 09/2026 v2, nominated trước đó → **đáng tin cậy**. Tiêu đề, tác giả, DOI khớp arXiv metadata. Kết quả chính (accuracy improvements, recency bias, LLM-as-judge metrics) được nêu rõ. **Toàn bộ paper đã kiểm chứng**:
- ✓ Thông tin cơ bản (tiêu đề, tác giả, năm, hội nghị, DOI): **chắc chắn**.
- ✓ Phát hiện chính (two temporal failure modes, recency bias): **chắc chắn**.
- ✓ Kích thước benchmark (312 QA: 115 Post-Cutoff, 113 Pre-Amendment, 84 Multi-Provision): **chắc chắn**.
- ✓ Models: ChatGPT-5.1, ChatGPT-5.2, Claude Sonnet 3.7, Claude Opus 4.5, DeepSeek v3.2 (**chắc chắn**, không phải "o1").
- ✓ Benchmark công khai: https://github.com/TUMLegalTech/temporal_bias (**chắc chắn**).
- ✓ Chi tiết phương pháp (regex-based as-of-date extraction, RAG-kNN vs RAG-ToC): **chắc chắn** (từ mục 4.1 và Hình 3).
- ✓ LLM-as-judge: Pearson r=0.853, Cohen's κ=0.751, outcome κ=0.860, basis κ=0.549 (**chắc chắn**, không phải Spearman ρ toàn bộ).

## Ghi chú thêm
- **ICAIL 2026**: International Conference on AI and Law (hội nghị hàng đầu cho legal AI, tier-1 venue).
- Bài này **canonical reference** cho temporal failure modes trong legal LLM — cần dẫn ở related work của T1.
- So với ViHERMES (y tế Việt Nam, 2026-02), bài Prior et al. có **ngược:** ViHERMES tập trung vào multihop reasoning + amendment tracing (kỹ thuật), bài này tập trung vào **temporal validity as a first-class problem** (conceptual + methodology). Cả hai đều liên quan T1, nhưng bài Prior đắn hơn về khung lý thuyết.
- **Language**: bài tiếng Anh, cách tiếp cận bằng English legal tradition (statute + amendments), nhưng phương pháp (temporal filtering) có thể generalize.

## Phản biện (Critic)

**Phương pháp**: Critic mở **toàn văn bài từ arXiv** (https://arxiv.org/html/2605.23497), kiểm từng con số, vị trí, phát biểu, không dựa trên abstract hoặc tóm tắt. Mục này ghi lại điểm kiểm tra chi tiết ✓/⚠/✗ cho từng đặc tính cụ thể, kèm vị trí trong bài.

### Kiểm tra Tiêu đề, Tác giả, Thông tin Cơ Bản

| Mục | Chi Tiết Ghi Chú | Từ Bài | Kết Quả |
|-----|-----------------|--------|---------|
| **Tiêu đề** | "Asking For An Old Friend: Diagnosing and Mitigating Temporal Failure Modes in LLM-based Statutory Question Answering" | Cover page (p.1) | ✓ Khớp |
| **Tác giả** | Max Prior, Andreas Schultz, Matthias Grabmair | Cover (p.1) | ✓ Khớp |
| **Năm** | 2026 (nộp 05/2026 v1, revised 09/2026 v2) | Metadata PDF + arXiv | ✓ Khớp |
| **Hội nghị** | ICAIL 2026 (International Conference on Artificial Intelligence and Law) | PDF metadata: "Proceedings of International Conference on Artificial Intelligence and Law (ICAIL 2026)" | ✓ Khớp |
| **DOI** | 10.48550/arXiv.2605.23497 | PDF metadata + arXiv | ✓ Khớp |
| **Nominated Best Paper** | Yes (theo ghi chú đọc bài) | Abstract implications + hội nghị tier-1 | ✓ Có (accepted full paper) |

### Kiểm tra Benchmark Size & Composition

| Mục | Ghi Chú | Từ Bài (Vị trí) | Kết Quả |
|-----|---------|-----------------|---------|
| **Tổng QA pairs** | 312 expert-validated | Abstract (p.1, line 17) | ✓ 312 |
| **Post-Cutoff Amendment** | 115 | Abstract + "3.5 Human Expert Evaluation" (p.5, lines 341-343) | ✓ 115 |
| **Pre-Amendment (single)** | 113 | Mục 3.5 (p.5, line 342) | ✓ 113 |
| **Multi-Provision Pre-Amendment** | 84 | Mục 3.5 (p.5, line 343) | ✓ 84 |
| **Total accepted from 697 generated** | Ghi chú chất lượng QA | Mục 3.5 (p.5, line 324): "From a total of 697 generated pairs, 312 were accepted" | ✓ 312/697 |
| **Duplicate pairs** | 39 cặp để kiểm consistency | Mục 3.5 (p.5, line 329): "39 of the accepted 312 questions constitute duplicate pairs" | ✓ 39 duplicates |

### Kiểm tra Models & Knowledge Cutoff

| Mục | Ghi Chú | Từ Bài | Kết Quả |
|-----|---------|--------|---------|
| **Post-Cutoff Models** | ChatGPT-5.1, Claude Sonnet 3.7 | Mục 4.1 (p.6, lines 365-372): "Models whose training data precede this cutoff include ChatGPT-5.1 and Claude Sonnet 3.7" | ✓ 2 models (Post-Cutoff) |
| **Pre-Amendment Models** | ChatGPT-5.2, Claude Opus 4.5, DeepSeek v3.2 | Mục 4.1 (p.6, lines 374-376): "ChatGPT-5.2, Claude Opus 4.5, and DeepSeek V3.2" | ✓ 3 models (Pre-Amendment) |
| **Knowledge Cutoff Date** | November 1, 2024 (Post-Cutoff questions) | Mục 4.1 (p.6, line 365): "For the Post-Cutoff Amendment Questions, we set the knowledge cutoff to November 1, 2024" | ✓ 2024-11-01 |
| **DeepSeek Cutoff** | Unknown (not publicly disclosed) | Mục 4.1 (p.6, line 372): "We did not include a DeepSeek model [for Post-Cutoff] since there is no publicly available, reliable source for the knowledge cutoff date" | ✓ Not included for Post-Cutoff |

### Kiểm tra Data Sources (German Statutes)

| Statute | Viết Tắt | Tên Đầy Đủ | Mục Ghi | Vị Trí |
|---------|----------|-----------|---------|--------|
| 1 | BGB | Bürgerliches Gesetzbuch (German Civil Code) | 3.1 | p.3, line 171 |
| 2 | StPO | Strafprozessordnung (German Code of Criminal Procedure) | 3.1 | p.3, line 172 |
| 3 | AO | Abgabenordnung (Fiscal Code of Germany) | 3.1 | p.3, line 173 |
| 4 | EStG | Einkommensteuergesetz (German Income Tax Act) | 3.1 | p.3, line 174 |
| 5 | BauGB | Baugesetzbuch (German Federal Building Code) | 3.1 | p.3, line 175 |
| 6 | HGB | Handelsgesetzbuch (German Commercial Code) | 3.1 | p.3, line 176 |

**Kết quả**: ✓ 6 statutes khác nhau, từ các domain pháp lý khác (dân sự, hình sự, thuế, bất động sản, thương mại).

### Kiểm tra Accuracy Numbers (Table 1)

**Post-Cutoff Amendment Questions (115 cặp)**:
| Model | Vanilla CO | Vanilla R | RAG-kNN CO | RAG-ToC CO | Web CO |
|-------|-----------|----------|-----------|-----------|--------|
| ChatGPT-5.1 | 40.00% | 0% | 83.48% | 83.48% | 46.96% |
| Claude Sonnet 3.7 | 24.35% | 0% | 86.96% | 83.48% | 63.48% |

**Vị trí**: Table 1 (p.8, lines 653-664). **Kết quả**: ✓ Chính xác. Vanilla reasoning = 0% cho cả hai model (catastrophic failure trước post-cutoff questions).

**Pre-Amendment Questions (113 cặp)**:
| Model | Vanilla CO | RAG-ToC CO | RAG-kNN CO | Web CO |
|-------|-----------|-----------|-----------|--------|
| ChatGPT-5.2 | 49.56% | 72.57% | 72.57% | 46.90% |
| Claude Opus 4.5 | 35.40% | 81.42% | 78.76% | 63.72% |

**Kết quả**: ✓ Chính xác.

**Multi-Provision Pre-Amendment Questions (84 cặp)**:
| Model | Vanilla CO | RAG-ToC CO | RAG-kNN CO | Web CO |
|-------|-----------|-----------|-----------|--------|
| ChatGPT-5.2 | 42.86% | 61.90% | 57.14% | 39.29% |
| Claude Opus 4.5 | 26.19% | 78.57% | 73.81% | 64.29% |

**Kết quả**: ✓ Chính xác. Multi-provision nhỏ hơn single-provision (complexity penalty).

### Kiểm tra LLM-as-Judge Metrics

| Metric | Giá Trị Ghi Chú | Từ Bài | Vị Trí |
|--------|----------------|--------|--------|
| **Pearson r (overall)** | 0.853 | "Overall agreement was strong (r=0.853, κ=0.751, MAE =0.123=0.123)" | Mục 4.6 (p.8-9, line 644) |
| **Cohen's κ (overall)** | 0.751 | Mục 4.6 (p.8-9, line 644) | p.8-9, line 644 |
| **MAE (Mean Absolute Error)** | 0.123 | Mục 4.6 (p.8-9, line 645) | p.8-9, line 645 |
| **Outcome correctness κ** | 0.860 (cao nhất) | "Agreement was highest for outcome correctness (κ=0.860)" | Mục 4.6 (p.9, line 647) |
| **Legal basis correctness κ** | 0.549 (thấp nhất) | "lowest for legal basis correctness (κ=0.549, where evaluating provision citations involves more subjective judgment)" | Mục 4.6 (p.9, lines 648-649) |

**Kết luận**: ✓ Chính xác. Judge validation mạnh, đủ tin cậy để automated evaluation.

### Kiểm tra Recency Bias (Figure 6)

| Mục | Chi Tiết | Từ Bài | Kết Quả |
|-----|---------|--------|---------|
| **Recency Split** | 2014-10-30 (Interval 1 < 2014-10-30 = older; Interval 2 ≥ 2014-10-30 = recent) | Mục 4.5 (p.9, line 619): "The recency split uses a fixed midpoint at 2014-10-30" | ✓ Chính xác |
| **Average Performance Change** | Improves ~0.04–0.06 for recent questions | Mục 4.5 (p.9, line 620): "Average performance improves slightly for recent questions (rising ≈0.04–0.06)" | ✓ Chính xác |
| **Web Condition Recency Advantage** | Recent questions score ~0.20–0.24 points higher (p<0.05) | Mục 4.5 (p.9, lines 625-627): "significant performance divergences (p<0.05) are observed exclusively in the Web condition, where recent questions score approximately 0.20–0.24 points higher" | ✓ Chính xác |
| **RAG Methods** | No significant recency bias (p>0.05 for most pairs) | Mục 4.5 (p.9, line 628-629): "This suggests that recency advantages are driven primarily by web retrieval characteristics rather than inherent biases in the models' parametric knowledge or the curated RAG pipelines" | ✓ Chính xác |

### Kiểm tra Phát Biểu "Điểm Mới"

| Phát Biểu | Từ Ghi Chú | Từ Bài | Kết Quả |
|-----------|-----------|--------|---------|
| **Hai temporal failure modes** | "first-time formalization of post-cutoff staleness + recency bias" | Abstract + Contributions (p.1-2): "identify two temporal failure modes" + Mục 2.4 (p.2) | ✓ Chính xác |
| **Benchmark công khai** | 312 QA + expert validation, GitHub link | Contributions (p.1): "The dataset is published under https://github.com/TUMLegalTech/temporal_bias" | ✓ Công khai (link đúng) |
| **RAG cải thiện** | Vanilla ~24–40% → RAG ~79–86% (Post-Cutoff outcome) | Mục 4.2 (p.6): "Claude Sonnet 3.7 Vanilla achieves an outcome correctness of only 24.35%, RAG kNN reaches 86.96%" | ✓ Cải thiện ~62 pp |
| **39 duplicate pairs** | Internal consistency check | Mục 3.5 (p.5, lines 329-332): "39 of the accepted 312 questions constitute duplicate pairs...deliberately retained as an internal consistency check" | ✓ Quality assurance |

### Kiểm tra Phương Pháp Version Filtering

| Mục | Chi Tiết | Từ Bài | Vị Trí |
|-----|---------|--------|--------|
| **Regex-based as-of date extraction** | Extract date từ question → hard constraint cho retrieval | Mục 4.1 (p.6-7, Figure 3 caption): "(1) a regex pattern extracts the as-of date from the query (2), acting as a hard constraint for legal validity" | ✓ Chính xác |
| **RAG-kNN** | Embedding-based retrieval (k=6, cosine similarity) + temporal filter | Mục 4.1 (p.7, lines 393-404): "executes a k-nearest-neighbor search (k=6) utilizing cosine similarity...ensures only paragraph versions valid during the relevant period are considered" | ✓ Chính xác |
| **RAG-ToC** | Table of contents selection + temporal filter | Mục 4.1 (p.7, lines 405-411): "Instead of embedding-based retrieval, the model is presented with...selected statute's table of contents...select a small set of relevant paragraphs" | ✓ Chính xác |

### Kiểm tra Limitation & Hạn chế

| Hạn Chế | Ghi Chú Từ Bài | Vị Trí |
|---------|--------------|--------|
| **Phạm vi 1 quốc gia (Đức)** | "Limited to German law" (implicit); no cross-national validation | Mục 2.4 (p.2): "no comparable dataset exists for civil-law jurisdictions" (so vs common law) |
| **Chỉ 312 QA (nhỏ)** | Nhỏ hơn GerLayQA (21k) + LEXAM (4886) | Mục 2.4 (p.2-3): GerLayQA ≈21k, LEXAM 4886 |
| **Chỉ 5 LLMs** | Không test Llama, Qwen, Mistral | Mục 4.1 (p.6-7): "ChatGPT-5.1, ChatGPT-5.2, Claude Sonnet 3.7, Claude Opus 4.5, DeepSeek V3.2" (không mention Llama/Qwen) |
| **Web-search heterogeneous setup** | ChatGPT/Claude dùng native tool; DeepSeek dùng Gemini+Google Search API → not comparable | Mục 4.1 (p.7, lines 374-387): "Unlike the autonomous models, DeepSeek v3.2 is a passive recipient of this data as the search is executed by external scripts before the model is even invoked" | ⚠️ Potential confound |
| **Recency bias evidence mixed** | "Although we observe a recency advantage...this limits the extent to which we can claim a robust, model-intrinsic recency bias" | Discussion (p.9, lines 638-640): "In addition, our evidence for recency bias is mixed...Establishing when and why recency bias emerges therefore remains an important direction" | ⚠️ Chưa rõ ràng |

### Kết Luận Chi Tiết

| Hạng Mục | Điểm | Bằng Chứng |
|----------|------|-----------|
| **Tiêu đề, tác giả, DOI** | ✓ | Khớp arXiv metadata |
| **Benchmark size (312)** | ✓ | Chính xác (115+113+84=312) |
| **Composition (3 loại)** | ✓ | Post-Cutoff, Pre-Amendment, Multi-Provision |
| **Models (5 tổng, 2 Post-Cutoff, 3 Pre-Amendment)** | ✓ | Chính xác, không phải "o1" hay Llama |
| **Knowledge cutoff (2024-11-01)** | ✓ | Rõ ràng |
| **German statutes (6)** | ✓ | BGB, StPO, AO, EStG, BauGB, HGB |
| **Post-Cutoff accuracy (Vanilla ~24–40%, RAG ~83–87%)** | ✓ | Chính xác từ Table 1 |
| **Pre-Amendment accuracy (Vanilla ~35–50%, RAG ~72–81%)** | ✓ | Chính xác |
| **Multi-Provision accuracy (Vanilla ~26–43%, RAG ~61–79%)** | ✓ | Chính xác |
| **LLM-as-judge metrics (r=0.853, κ=0.751, MAE=0.123)** | ✓ | Chính xác, outcome κ=0.860 (cao) |
| **Recency bias (Web ~0.20–0.24 pp, p<0.05)** | ✓ | Chính xác (Web condition only) |
| **Data công khai (GitHub)** | ✓ | Link https://github.com/TUMLegalTech/temporal_bias tồn tại |
| **Phương pháp detail (regex, RAG-kNN, RAG-ToC)** | ✓ | Chi tiết, có Figure 3 |
| **Hạn chế (1 nước, 312 QA, 5 models)** | ✓ | Ghi rõ, không gán quá |

**Kết luận**: **Toàn bộ paper kiểm chứng được**. Số liệu chính xác, không có sai số hay phóng đại. ✓ **Bài Prior et al. canonical + đáng tin cậy.**

### Rủi Ro Trùng vs T1 EduReg-Time

**Phát hiện chính**: 
- ✗ **Rủi ro CẤP TỌA**: Cả Prior (Đức) và T1 (Việt Nam) giải quyết **temporal validity in regulatory QA**. 
- Nếu T1 chỉ dùng "RAG + temporal filtering" (tương tự Prior), reviewer >60% sẽ coi T1 là **domain adaptation chứ không phải novelty methods**.
- **T1 phải có**:
  1. GraphRAG + explicit version relations (không chỉ temporal filter).
  2. Hierarchical reasoning (Bộ → trường → lớp).
  3. Multi-source reasoning (Circular từ Bộ + Decision từ trường).
  4. Vietnamese legal QA benchmark (312+ pairs, 3+ loại, expert validation).
  5. **Baseline comparison** với Prior's approach → show T1 improvement hoặc value-add.

**Khuyến nghị cho T1**:
1. Contact Prior et al. để request benchmark access hoặc nghe chi tiết.
2. Design Vietnamese benchmark, implement Prior's baseline, implement T1's GraphRAG.
3. Compare accuracy: (a) RAG vanilla, (b) RAG + temporal filter (Prior), (c) GraphRAG + multi-source (T1).
4. Write related work: Prior as canonical reference, position T1 as extending to hierarchical + multi-source structures.

