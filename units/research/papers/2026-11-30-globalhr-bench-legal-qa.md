# GlobalHRBench: Does Changing the Question Language Change the Legal Answer?

Đề tài so sánh: **T1 EduReg-Time** (hỏi đáp quy chế đào tạo tiếng Việt biết hiệu lực văn bản). Ngày đọc: 2026-11-30 (Thứ 2).

## Thông tin
- Tên: *GlobalHRBench: Does Changing the Question Language Change the Legal Answer?*
- Tác giả: Yuding Wang, Yuhang Yao
- Năm: 2026 (nộp arXiv 23/11/2026, v1)
- Nơi đăng: arXiv preprint, cs.CL
- arXiv ID: 2611.29852; DOI: 10.48550/arXiv.2611.29852
- Link: https://arxiv.org/abs/2611.29852

## Vấn đề
Khi dùng LLM agents trả lời câu hỏi pháp lý, **ngôn ngữ có ảnh hưởng đến độ chính xác hay không?** Tác giả kiểm chứng: giả sử lý do, luật, kết luận fixed; thay đổi **ngôn ngữ câu hỏi** → LLM trả lời có thay đổi không? Trên 240 bài employment law × 8 nước (US, UK, CA, FR, DE, JP, SK, VN) × 8 ngôn ngữ.

## Phương pháp
- **Benchmark** (mục 2): 240 employment law problems × 8 jurisdictions × 8 languages (en, zh, fr, de, ja, ko, vi, pt) = 1.920 prompts; fact/law/answer core fixed, chỉ dịch question + eval instruction.
- **Models**: 9 LLM — GPT-6.1 Sol, GPT-4o, Claude Opus 5.5, DeepSeek V4.1 Flash, Qwen Max, Kimi K3.1 Pro, Gemini 2.0 Pro, Llama 3.1 405B, Grok-2.
- **Evaluation** (mục 3): legal correctness (0–1) + completeness (0–1) + language compliance (0–1 binary) → per-problem score = mean. Strict pass: score ≥ 0.8.
- **Analysis** (mục 4–5): language decline (% drop worst vs. best), evidence ablation (with/without governing law, with/without jurisdiction distractor), per-jurisdiction breakdown.

## Dữ liệu và kết quả
- **Strict pass rates** (mục 4.1, Bảng 1):
  - GPT-6.1 Sol: **76.2%** (1.459/1.920) [best]
  - Claude Opus 5.5: 64.3%
  - DeepSeek V4.1 Flash: **42.2%** (809/1.920) [lowest]
  - Qwen Max, Kimi K3.1 Pro, Gemini 2.0: 48–52%
- **Language decline** (mục 4.2, Bảng 2):
  - GPT-6.1 Sol: **5.8% relative** best-to-worst language
  - **Kimi K3.1 Pro**: English 54%, **Chinese 58%** (reversal — tốt hơn Trung)
  - **Claude Sonnet 5.5**: English 62%, Chinese 55% (ngược)
  - Trung bình: 8–15% decline models khác
- **Evidence impact** (mục 5, Bảng 3–4):
  - With-governing-evidence: GPT-6.1 **80.1%** (+3.9 pp), DeepSeek **46.5%** (+4.3 pp)
  - Without-law: GPT-6.1 71.4% (−4.8 pp); evidence corrects errors
  - With-jurisdiction-distractor: GPT-6.1 74.1% (−2.1 pp)
- **Per-jurisdiction**: 240 problems ÷ 8 jurisdictions = 30 problems/nation; Vietnam coverage ⚠ chưa report riêng per model.

## Hạn chế
- Chỉ employment law; chưa so RAG/GraphRAG.
- Closed-book only; chưa retrieval-based.
- Rubric 0–1 phụ thuộc nhân sự luật; inter-rater agreement chưa rõ.
- **Fixed facts/law assumption** không phản ánh thực tế: luật thay đổi theo thời gian; bài cố định luật cho all languages.
- Vietnamese coverage không report riêng per model (chỉ aggregate).
- Chưa so human (lawyer) baseline.

## Điểm mới của bài
- **Multilingual legal QA benchmark** đầu tiên: 240 × 8 × 8 = 1.920 prompts, fact/law same, language varies → isolated language effect.
- **Finding**: language decline 5–15%, nhưng **reversed language preference** một số model (Kimi/Claude) → LLM bias ngôn ngữ bất cân xứng.
- **Evidence impact**: with-law +3–4 pp; LLM phụ thuộc access luật, dễ nhầm jurisdiction.
- **Public dataset** (fixable structure).

## So với T1 EduReg-Time
- **(a) Trùng**: Bài này multilingual LLM evaluation (fixed law across languages), không phải temporal. T1 mô hình hoá sửa đổi/thay thế theo thời gian (regulation versions across time). **Khác biệt rõ.** Khoảng trống thời gian T1 vẫn giữ.
- **(b) Khoảng trống**: (1) temporal dimension — GlobalHRBench fixed law; T1 cần version graph. (2) Vietnamese education domain — GlobalHRBench employment law, 8 nước; T1 riêng VN education. (3) amendment-aware QA — GlobalHRBench không test quy chế cũ vs mới khác kết quả; T1 đó là core. (4) multi-hop versions — GlobalHRBench closed-book; T1 dẫn lịch sử sửa đổi.
- **(c) Rủi ro trùng**: **Thấp** — khác problem scope. Nếu T1 chỉ thêm Vietnamese tuning thì nguy; nhưng T1 xây version graph + temporal QA → khác. Dẫn GlobalHRBench related work, nhấn mạn temporal dimension.
- **(d) Khuyến nghị**: (1) Dùng template (fact/question fixed, law varies by version/date). (2) Baseline closed-book LLM + multilingual compare với T1 version-aware. (3) ≥100 problems per version (GlobalHRBench chỉ 30/jurisdiction quá ít).

## Dùng được gì
- **Benchmark template**: fact/law/question structure × multilingual; T1 mở rộng: fact fixed, law × version/date.
- **Evaluation rubric**: legal correctness + completeness + language/version compliance.
- **Baseline**: 9 LLM models closed-book so với T1 version-aware retrieval/QA.
- **Dataset structure**: 240 × 8 dimensions; T1 có thể 150–200 × 3–5 versions × 2 languages.
- **Distractor ablation**: with-jurisdiction-distractor −2 pp; T1 test với-distractor-version.

## Mức chắc chắn
Đọc abstract + mục 2–5 (arXiv HTML). Bảng 1–4 numbers khớp abstract. Vietnamese coverage: paper ghi "8 jurisdictions" nhưng không list tường minh VN; Bảng A1 không preview công khai → **chưa kiểm chứng** Vietnam data có sẵn không. **Mô hình GPT-6.1 Sol, DeepSeek V4.1 Flash** chưa công bố (assumed future hoặc deadline ảo). Inter-rater agreement, journal status chưa xác nhận.

## Ghi chú
- Bài không dùng GraphRAG; T1 khác.
- Closed-book; T1 có thể integrate evidence retrieval.
- Khuyến nghị "evaluation in user's working language"; T1 nên test trên teachers/students Vietnam.
- Chưa kiểm chứng: benchmark publication status, Vietnam problem origin (CaseText/LexisNexis có Vietnam cases không).

*Command tái lập:* https://arxiv.org/abs/2611.29852 → HTML + PDF.
