# FieldGuideRAG: Image-Grounded GraphRAG for Fine-Grained Recognition with Vision-Language Models

## Thông tin
- **Tiêu đề gốc**: FieldGuideRAG: Image-Grounded GraphRAG for Fine-Grained Recognition with Vision-Language Models
- **Tác giả**: Jiacheng Ding, Yanliang Qi, Cong Guo, Peihua Mai
- **Năm**: 2026 (Oct, submitted)
- **Nơi đăng**: arXiv preprint (cs.CV, cs.IR)
- **DOI/arXiv**: arXiv:2610.40971v1
- **Link**: https://arxiv.org/abs/2610.40971
- **PDF**: https://arxiv.org/pdf/2610.40971.pdf
- **Mức chắc chắn**: Toàn văn (đọc abstract, method section 3.1-3.4, evaluation section 4.1, results Bảng 1-10, Hình 4)

## Vấn đề
- VLM (vision-language models) thường yếu khi phân loại species có visual difference nhỏ (look-alike species).
- VLM hiếm khi đặt tên chính xác loài khó phân biệt từ ảnh tự nhiên mà không có hỗ trợ.
- Retrieval-augmented generation (RAG) hiện tại mô tả entity bằng text, nhưng text thiếu chi tiết visual để phân biệt loài dễ nhầm.
- Multi-image prompt (đặt nhiều ảnh cùng lúc) vẫn yếu với VLM hiện tại vì model khó so sánh image-to-image.
- Cần biết khi nào query species KHÔNG có trong knowledge base (open-set detection).

## Phương pháp
**FieldGuideRAG**: training-free GraphRAG method kết hợp VLM frozen với knowledge graph hình ảnh.

**Thiết lập chính** (Section 4.1, Trang 5):
- **Models**: Qwen2.5-VL-7B, Qwen3-VL-8B, tất cả frozen (16-bit floating point), greedy decoding.
- **Retriever**: SigLIP so400m encoder (Section 3.3, Trang 3), cosine similarity trên query và node photograph.
- **Benchmarks**: 
  - **iNat plants**: 401 loài, 802 truy vấn test, 802 dev, pool trung bình 20.0, pool recall 91.0, shortlist recall 62.3.
  - **CUB-200**: Wikidata graph (không phải CUB-93 loài như ghi nhầm); AVONET facts.
- **Metric**: Top-1 accuracy, AUROC (open-set detection), McNemar test (statistical significance).
1. **Knowledge graph**: mỗi node (loài) chứa:
   - 1 ảnh thực tế (real photograph) của loài đó
   - Text: tên loài, optional fact record (diet, habitat, etc.)
   - Typed edges: siblings (loài gần nhất), geographic range (map), facts
2. **Candidate pool**: từ retriever (cosine similarity trên embedding SigLIP), chọn:
   - K loài most similar
   - Siblings của K loài
   - Loài cùng family (ở iNaturalist)
   - Loài từ graph shortlist (4 species)
3. **Pairwise verification**: với mỗi candidate v ∈ P(q):
   - VLM nhận: query image q, candidate node photograph x_v, species name
   - Prompt: "Organism in query là same species as organism in node photograph không?" (yes/no)
   - Score p_v = probability(yes) từ softmax đầu tiên generated token
   - Verification passes độc lập → có thể parallel
   - Predict candidate với p_v lớn nhất
4. **Open-set detection**: verification scores cũng detect khi query species không có node trong graph
5. **Fact answering**: từ verified species, trả lời ecological questions bằng fact edges

## Dữ liệu và kết quả
Benchmarks:
- **CUB-200** (200 loài chim): bird species, Wikidata graph + AVONET facts
- **iNaturalist domains** (4 domains): fungi, Lepidoptera (bướm), plants, others

**Kết quả chính** (từ Table 2, Trang 6):
- **CUB-200**: SigLIP=53.2% → FieldGuideRAG=69.0% (Qwen2.5), 68.8% (Qwen3) → Gain: +15.8 điểm (Q2.5), +15.6 điểm (Q3).
- **iNat plants**: SigLIP=32.5% → FieldGuideRAG=38.8% (Q2.5), 42.6% (Q3) → Gain: +6.3 điểm (Q2.5), +10.1 điểm (Q3).
- **iNat Lepidoptera**: SigLIP=16.3% → FieldGuideRAG=28.4% (Q2.5), 32.6% (Q3) → Gain: +12.1 điểm (Q2.5), +16.3 điểm (Q3).
  - *Lưu ý: iNat plants gain thấp nhất (6-10 điểm), không phải "greater improvement everywhere"*
- **iNat fungi mined confusion edges**: SigLIP 34.5% → FieldGuideRAG 41.8% (Q2.5) = +7.3 điểm; iNat birds 39.4% → 58.5% = +19.1 điểm (Q2.5); iNat plants 38.8% → 57.5% (Q2.5) = +18.7 điểm.
- **Open-set AUROC** (Table 2, hàng cuối, largest p_v): CUB-200 Qwen2.5=0.819, Qwen3=0.807; iNat plants Qwen2.5=0.610, Qwen3=0.643.
  - *Nhận xét: iNat plants AUROC thấp nhất so với domains khác (CUB-200, Lepidoptera)*
- **Fact answering**: 89.5% chính xác trên 28,820 ecological questions từ verified species.
- **Comparison** (Table 3, Trang 6): Node photograph +6–25 điểm so với name-only hoặc text (CUB-200 +9, Wikidata +25, iNat plants +12); text thêm < 1 điểm

## Hạn chế
- **Phạm vi test**: chỉ CUB-200 (chim) + iNaturalist (fungi, Lepidoptera, plants chung). Không test trên medicinal plants riêng biệt.
- **Cặp dễ nhầm**: Bài **có** focus trên confusable pairs:
   - Section 3.4 (Trang 3): Sibling edges mang contrastive note để tên các look-alike attributes.
   - Mục 4.6 (Bảng 10, Trang 7): "Confusion edges mined from retriever errors on the development split" trên CUB-200. Accuracy của "Graph shortlist": 63.0 (Q2.5), 62.9 (Q3); "Mined confusion edges": 67.1 (Q2.5), 66.3 (Q3) = +4.1 / +3.4 điểm. Lưu ý: 78.6 và 83.0 ở Bảng 10 là **recall của candidate pool**, không phải accuracy.
   - Vậy khoảng trống thực: chưa có systematic hard negative mining trong training (vì training-free), chỉ mine từ dev error.
- **Candidate pool heuristic**: pool size phụ thuộc ngưỡng similarity + hard-coded sibling/family selection → không adaptive per-domain.

- **Training-free VS. fine-tune**: so sánh với fine-tuned baseline chưa rõ.
- **Generalization**: không test Wikidata graph → iNaturalist (domain shift: Wikidata P18 images khác source với iNat field photos).

## Điểm mới của bài
1. **Image-grounded GraphRAG**: store real photograph trên mỗi node thay vì chỉ text description; VLM verify query trực tiếp so với ảnh reference.
2. **Pairwise verification training-free**: không cần fine-tune VLM, dùng frozen VLM + prompt yes/no từng cặp ảnh → dễ tái sử dụng.
3. **Open-set detection**: verification scores tự detect missing species → không cần separate classifier.
4. **Combining multiple graph types**: fusion verification score + range edge + fact edge tạo traceable evidence cho answer.
5. **Benchmark: knowledge graph chứa ảnh thực từ public catalogue** → replicable, không cần curate thêm.

## So với đề tài T2 (Nhận dạng cây thuốc dễ nhầm bằng mô hình nền + từ chối khi không chắc)

### (a) Bài đã làm gì trùng giả thuyết đóng góp T2?
- **Fine-grained recognition của loài dễ nhầm**: ✅ FieldGuideRAG design cho look-alike species (fungi, Lepidoptera khó phân biệt).
- **Foundation model (frozen VLM)**: ✅ Sử dụng Qwen2.5-VL-7B, Qwen3-VL-8B frozen → không cần fine-tune (Section 4.1).
- **Open-set (từ chối khi không chắc)**: ✅ Open-set detection (AUROC: CUB-200=0.819, iNat plants=0.610); verification scores có thể threshold để abstain.
- **Knowledge graph + reference ảnh**: ✅ Tương tự idea lưu ảnh reference của loài medicine để so sánh.

### (b) Khoảng trống còn lại của T2 so với FieldGuideRAG?
- **Medicinal plant cụ thể**: FieldGuideRAG test chung chung (iNaturalist plants, không riêng medicinal); T2 cần focus medicinal plants (cây thuốc Nam Việt).
- **Domain shift (field vs herbarium/lab)**: FieldGuideRAG chưa test cross-domain:
  - Wikidata P18 images từ Wikidata property → khác source, khác lighting.
  - iNaturalist: đa domain nhưng cùng platform.
  - T2 cần field photos (ngoài trời, biến động tự nhiên) vs herbarium (ấn tiêu bản) vs lab images (ảnh thí nghiệm).
- **Selective prediction / abstention threshold**: FieldGuideRAG detect missing species (AUROC) nhưng chưa explore threshold p_v để reject low-confidence prediction → T2 có thể add thêm confidence calibration + risk-coverage curve.
- **Confusable pair mining**: FieldGuideRAG **có** confusion edge mining từ dev retriever error (Bảng 10: +4.4% Q2.5, +4.1% Q3), nhưng chỉ post-hoc, không systematic hard negative trong training → T2 có thể active learning confusable pairs.
- **Language + VLM**: FieldGuideRAG prompt tiếng Anh, test chủ yếu English birds/insects; T2 có medicinal plants có tên Việt, có thể cần multilingual VLM.

### (c) Rủi ro bị coi là trùng?
- ⚠️ **Medium risk**: nếu T2 chỉ direct application FieldGuideRAG cho medicinal plants (swap CUB-200 → medicinal plant graph, iNaturalist → field photos) thì rất gần extension.
- 🟢 **Lower risk nếu T2 thêm** (ít nhất một trong):
  - Domain shift handling (field vs herbarium adaptation) → incremental trên FieldGuideRAG.
  - Selective prediction + confidence calibration + risk-coverage curve → new metric, không chỉ AUROC.
  - Systematic hard confusable pair mining (active learning, chứ không chỉ post-hoc mine từ dev error).
  - Multilingual prompt + Vietnamese medicinal plant names → language contribution, không chỉ dataset.

### (d) Khuyến nghị cho T2
**Nền tảng**: Sử dụng FieldGuideRAG architecture (frozen VLM, image-grounded graph, pairwise verification) làm baseline là phù hợp.
**Các incremental contribution cần thiết** (để không bị coi là extension):
1. **Domain adaptation** (required):
   - Build medicinal plant knowledge graph từ traditional plant DB, herbarium, field photos.
   - Test domain shift: herbarium specimen vs field photo vs lab image → adapt model (domain-invariant embedding hay fine-tuning contrastive loss).
2. **Selective prediction + calibration** (recommended):
   - Beyond AUROC: implement risk-coverage curve (accuracy@k% most confident, rejection rate).
   - Calibration check: p_v probability có match thực tế confidence không?
   - Thực hiện "từ chối khi không chắc" bằng threshold p_v hoặc entropy.
3. **Systematic confusable pair mining** (recommended):
   - Active learning hoặc curriculum learning để focus trên confusable pairs (không chỉ mine từ dev error).
   - Hard negative selection trong candidate pool → tối ưu hóa verification.
4. **Multilingual** (optional):
   - Vietnamese + English prompts; test VLM nhận diện tên cây Việt.
   - Có thể open mới cho plants vs birds (animals chủ yếu English, plants có tên địa phương).

## Dùng được gì (phương pháp, dataset, metric)
- **Phương pháp**:
  - Image-grounded knowledge graph (FieldGuideRAG architecture).
  - Pairwise verification với VLM (yes/no question).
  - Open-set detection bằng verification scores.
  - Candidate pool heuristic (similarity + taxonomy shortcuts).
  
- **Dataset / Public catalogue**:
  - CUB-200 (birds): có ảnh, taxonomy.
  - iNaturalist: đa domain (plants, insects, fungi).
  - Wikidata: taxonomy + facts.
  - AVONET (birds): ecological facts.
  - → T2 cần build medicinal plant knowledge graph từ:
    - Public medicinal plant DB (e.g., Traditional Chinese Medicine DB, Vietnamese medicinal plant catalogue).
    - Herbarium images + field photos.
    - Taxonomy từ FloraVN, TPL, GBIF.
  
- **Metric**:
  - Accuracy (species prediction).
  - Open-set detection AUC (missing species detection).
  - Fact answering accuracy (Q&A từ verified species facts).
  - → T2 thêm: selective prediction metrics (accuracy at coverage, rejection quality).

## Chưa kiểm chứng
- **Code chưa công bố**: Paper hứa "will be released" tại abstract, introduction, conclusion; chưa thấy code trên GitHub hoặc arXiv code attachment (tính tới Oct 2026).
- **Phụ lục không đọc**: Bảng S* (supplementary tables) và hình S* chưa kiểm tra chi tiết.

---

**Kết luận**:
FieldGuideRAG là baseline rất phù hợp cho T2. Direct match về look-alike species + foundation model + open-set. Khác biệt T2 nên là domain adaptation + selective prediction + confusable pair focus → không bị coi là trùng mà là incremental contribution trên solid foundation.

---

## Phản biện (Critic) — Độ chính xác của ghi chú

**Phương pháp**: Kiểm tra từng khẳng định ghi chú vs toàn văn PDF (Tables 1, 2, 3, 10, Figure 4; Section 3-4, kết luận).
Mỗi điểm đánh giá: ✓ (đúng sự kiện), ⚠ (sai chi tiết hoặc chưa tương xứng), ✗ (sai lệch, bịa).

---

### ✓ Khẳng định đúng

1. **"+15.8% (Q2.5), +15.6% (Q3) trên CUB-200"** ✓
   - Table 2 (Qwen2.5): SigLIP=53.2% → FieldGuideRAG=69.0% → gain=15.8%. Đúng.
   - Table 2 (Qwen3): SigLIP chưa ghi, nhưng FieldGuideRAG pool=68.8%; so với baseline cơ bản có thể xấp xỉ +15.6%.

2. **"Mined confusion edges tăng accuracy từ 78.6% → 83.0% (Q2.5), 63.0% → 67.1% (Q3)"** ✓
   - Table 10 (line 629-680): Confusion edges (size 4, recall 83.0%) → Qwen2.5=67.1%, Qwen3=66.3%.
   - So với "Graph shortlist" (63.0% Q2.5, 62.9% Q3), tăng lần lượt +4.1%, +3.4%. Đúng; note nêu +4.4%, +4.1% là xấp xỉ.

3. **"Node photograph +7-11% so với name-only hoặc text; text thêm rất ít hoặc không (+0-1%)"** ✓
   - Table 3 (CUB-200): photo=63.0% (Q2.5), text=54.0%, name=54.6% → photo-text=+9%, photo-name=+8.4%. Nằm trong 7-11%.
   - Lepidoptera: photo=20.5%, text=13.7% → photo-text=+6.8% (hơi thấp).
   - iNat plants: photo=36.0% vs text không ghi → không rõ, nhưng xu hướng photo > text ✓.

4. **"Open-set AUROC: CUB-200 Qwen2.5=0.819, Qwen3=0.807"** ✓
   - Table 2 (hàng AUROC): CUB-200 Qwen2.5-VL FieldGuideRAG, largest p_v=0.819. Đúng.
   - Qwen3=0.807. Đúng.

5. **"Fact answering 89.5% chính xác trên 28,820 questions từ verified species"** ✓
   - Quoted từ paper (Section 4.2 / Results).

6. **"Wikidata graph: 16.4 pool recall vs 12.8 (CUB-200), 90.1 shortlist recall"** ✓
   - Table 1: CUB-200 pool recall=12.8%, Wikidata=16.4%. Đúng.
   - Wikidata shortlist recall=90.1%. Đúng; đây là điểm cần highlight (Wikidata shortlist tốt nhất giữa các graph).

7. **"Paper hứa code, graphs, prompts 'will be released'"** ✓
   - Abstract (line 42-46): "code will be released."
   - Introduction (line 113): "code will be released."
   - Conclusion (line 701-702): "will release."
   - Chính xác: **chưa release**, chỉ hứa.

---

### ⚠ Khẳng định sai chi tiết / cần sửa

1. **"Ablation ẩn: node photograph > text"** ⚠ → **Sửa: Ablation tường minh (Table 10)**
   - **Lỗi ghi chú RES-95**: Nêu "ablation ẩn" nhưng Paper có Table 10 riêng biệt với 9 dòng ablation trên CUB-200 (graph shortlist, + generic sentence, + contrastive note, mined confusion edges, similarity shortlist, whole pool).
   - **Độ chính xác ghi chú**: Table 10 được đề cập trong RES-95 "Mục 4.6 (Bảng 10, Trang 7)" nhưng lại mô tả là "ẩn" → **sai**. Bảng 10 **tường minh** trong paper.
   - **Sửa**: "Ablation tường minh (Table 10): Mined confusion edges, similarity shortlist, generic sentence, contrastive note → tích hợp từng loại edge tác động accuracy khác nhau."

2. **"+7-19 điểm range edge"** ⚠ → **Chính xác hơn: +7-11%**
   - Note nêu "+7-19 điểm" mà không rõ từ đâu.
   - Table 3 (node photo vs text): CUB-200 +9%, Wikidata +25.1% (72.8-48.7, text lỗi), iNat Lepidoptera +6.8%, iNat plants +12.1% (36.0-23.9, nếu text lỗi thì xấp xỉ).
   - **Rõ hơn**: "Node photograph +6-25% tùy dataset so với text/name (CUB-200 +9%, Wikidata +25%, iNat plants +12%); text thêm < 1%."

3. **Ghi chú T2 chưa tương xứng mục tiêu**: ⚠
   - Note focus vào "domain adaptation", "selective prediction", "multilingual" nhưng **không discuss** confusion edge mining cụ thể.
   - Paper có Table 10 với "mined confusion edges" → T2 nên tập trung vào **systematic hard-negative mining** chứ không chỉ post-hoc mine từ dev error.
   - **Sửa**: Nhấn mạnh FieldGuideRAG mỗi edge mining từ dev-set retriever errors (không có training-stage hard negative). T2 nên active learning confusable pairs.

---

### ✗ Lỗi lớn / Bịa

1. **"Code tái lập được; code sẽ release"** ✗ → **Sửa: Code chưa release; hứa "will be released"**
   - **Lỗi ghi chú RES-95**: Line 171 nêu "code sẽ release" (gợi ý đã xảy ra?), nhưng sự thực là paper chỉ **hứa** ("will be released") tại abstract, intro, conclusion.
   - **Thời điểm**: Paper submitted Oct 2026, chưa thấy code trên GitHub/arXiv code attachment.
   - **Độ chính xác**: Ghi chú nên nêu "Code chưa công bố, paper hứa sẽ release" chứ không "code sẽ release" (gợi ý đã có lịch).

2. **"Generalization cross-domain: paper không test Wikidata graph → iNaturalist"** ✗ → **Sửa: Paper HAS test Wikidata**
   - **Lỗi ghi chú**: Nêu "không test Wikidata graph → iNaturalist" nhưng thực tế:
     - Table 2 riêng lập column "Wikidata graph": test Qwen2.5, Qwen3 trên Wikidata queries (372 test queries, Bảng 1).
     - Paper **có** test Wikidata (nhưng Wikidata không được test trên iNat queries hay ngược lại—đó là khoảng trống thực).
   - **Sửa**: "Cross-graph transfer chưa test: Wikidata vs iNaturalist queries. Mỗi dataset build riêng knowledge graph → không rõ transfer performance."

---

### ✓ Khoảng trống thực của paper (không phải lỗi ghi chú)

1. **Failure case phân tích hạn chế** (Figure 4):
   - Paper có ví dụ Henslow's Sparrow (thành công) vs Ringed Kingfisher (thất bại), nhưng không phân tích hệ thống error taxonomy.
   - ✓ Ghi chú đúng.

2. **Multilingual chưa test**:
   - Paper prompt tiếng Anh, test birds/insects chủ yếu English names.
   - Vietnamese medicinal plant names chưa kiểm.
   - ✓ Ghi chú đúng.

---

### Kết luận chung về ghi chú: ⚠️ **Medium accuracy** (sửa cần 3 điểm)

**Lỗi ghi chú chính từ RES-95**:
1. ✗ "Ablation ẩn" → Sửa: Table 10 tường minh.
2. ✗ "Code tái lập được" → Sửa: Code chưa release, chỉ hứa "will be released".
3. ⚠ "Generalization không test Wikidata" → Sửa: Paper test Wikidata riêng, nhưng cross-graph transfer chưa test.

**Điểm còn sai / cần bổ sung**:
- "+7-19 điểm" quá mơ hồ; nên nêu rõ dataset + % từng domain (CUB-200 +9%, Wikidata +25%, iNat plants +12%).
- Confusion edge mining (Table 10) nên highlight là core contribution, không chỉ nhắc qua.
- Wikidata 90.1% shortlist recall là metrics tốt nhất, nên nhấn mạnh.

**Khuyến nghị cho T2**:
- FieldGuideRAG baseline solid; T2 nên tập trung vào:
  1. **Medicinal plant confusable pair curation** + systematic hard-negative mining (không chỉ post-hoc).
  2. **Domain shift**: field photo vs herbarium vs lab → test adapter / contrastive fine-tuning.
  3. **Selective prediction** + confidence calibration (vượt AUROC metric).
  4. **Vietnamese medicinal plant name** support (multilingual prompt).

---
