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
  - **Wikidata graph**: loài và truy vấn của **CUB-93** (93 loài, 372 test, 279 dev); ảnh nút lấy từ Wikidata (P18), mô tả từ Wikipedia (Bảng 1, Mục 4.1). **CUB-200**: 200 loài, 5.794 truy vấn test; fact edges từ AVONET (Mục 3.2).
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
- **CUB-200** (200 loài chim) và CUB-93 (93 loài); **Wikidata graph** (loài và truy vấn CUB-93, ảnh nút từ Wikidata); fact edges AVONET cho CUB-200
- **iNaturalist 2021** (4 domain): birds, fungi, Lepidoptera (bướm), plants; mỗi truy vấn có GPS

**Kết quả chính** (từ Table 2, Trang 6):
- **CUB-200**: SigLIP=53.2% → FieldGuideRAG=69.0% (Qwen2.5), 68.8% (Qwen3) → Gain: +15.8 điểm (Q2.5), +15.6 điểm (Q3).
- **iNat plants**: SigLIP=32.5% → FieldGuideRAG=38.8% (Q2.5), 42.6% (Q3) → Gain: +6.3 điểm (Q2.5), +10.1 điểm (Q3).
- **iNat Lepidoptera**: SigLIP=16.3% → FieldGuideRAG=28.4% (Q2.5), 32.6% (Q3) → Gain: +12.1 điểm (Q2.5), +16.3 điểm (Q3).
  - *Lưu ý: iNat plants gain thấp nhất (6-10 điểm), không phải "greater improvement everywhere"*
- **Range edge** (Bảng 2, FieldGuideRAG pool → pool + range edge, Qwen2.5): iNat fungi 34.5 → 41.8 (+7.3 điểm), birds 39.4 → 58.5 (+19.1), Lepidoptera 28.4 → 44.4 (+16.0), plants 38.8 → 57.5 (+18.7). Khớp abstract "the range edge adds 7 to 19 points on iNaturalist".
- **Open-set AUROC** (Table 2, hàng cuối, largest p_v): CUB-200 Qwen2.5=0.819, Qwen3=0.807; iNat plants Qwen2.5=0.610, Qwen3=0.643.
  - *Nhận xét: open-set trên iNat thấp hơn hẳn CUB (0,59–0,69 so với 0,76–0,82); thấp nhất: Q2.5 là Lepidoptera 0,595 (plants 0,610), Q3 là plants 0,643. Retriever (largest similarity) chỉ 0,54–0,66.*
- **Fact answering**: 89.5% chính xác trên 28,820 ecological questions từ verified species.
- **Bằng chứng trên nút** (Bảng 3, xác minh 4 ứng viên graph shortlist): ảnh nút hơn tên loài từ +3.7 điểm (iNat birds, Q2.5: 27.1 → 30.8) tới +23.6 (Wikidata, Q2.5: 49.2 → 72.8); iNat plants +11.9 (Q2.5: 24.1 → 36.0), +14.4 (Q3: 24.3 → 38.7). Mô tả chữ so với tên: từ −0.6 tới +3.8 điểm (iNat fungi Q3: 22.6 → 26.4).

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
- **Confusable pair mining**: FieldGuideRAG **có** confusion edge mining từ lỗi retriever trên tập dev (Bảng 10, CUB-200: +4.1 điểm Q2.5, +3.4 điểm Q3 so với graph shortlist), nhưng chỉ post-hoc, không systematic hard negative trong training → T2 có thể active learning confusable pairs.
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

## Phản biện (Critic) và kiểm chứng của Dean

Lịch sử: RES-95 (Critic) và RES-99 (Critic) chỉ đối chiếu một phần và chấm ✓ cho vài số sai; RES-98/RES-100 (Scholar) sửa theo góp ý. RES-101 (Critic) xác nhận đúng 3 lỗi còn lại của RES-100 trong comment nhưng không đẩy được bản sửa (PR #39 không có commit mới). Dean (RES-93) sửa 3 lỗi đó và các dòng liên quan, đối chiếu toàn bộ số với PDF arXiv:2610.40971v1 (pdftotext, Bảng 1, 2, 3, 10).

- ✓ Metadata: tiêu đề, 4 tác giả, ngày nộp 2026-10-29 khớp arXiv API.
- ✓ Bảng 1: iNat plants 401 loài / 802 test / 802 dev, pool 20,0, recall 91,0 / 62,3; Wikidata graph dùng CUB-93.
- ✓ Bảng 2: CUB-200 53,2 → 69,0 (Q2.5) / 68,8 (Q3); iNat plants 32,5 → 38,8 / 42,6; Lepidoptera 16,3 → 28,4 / 32,6; range edge +7,3 tới +19,1 (Q2.5); AUROC đúng từng ô đã trích.
- ✓ Bảng 3: ảnh nút hơn tên +3,7 tới +23,6 điểm; mô tả chữ −0,6 tới +3,8.
- ✓ Bảng 10: accuracy 63,0 → 67,1 (Q2.5), 62,9 → 66,3 (Q3); 78,6 / 83,0 là recall tập ứng viên.
- ✓ Fact answering: "up to 89.5% of 28,820 ecological questions" (abstract; chưa tách được ô tương ứng ở Bảng 8 do bố cục PDF).
- ✓ Điểm mới: không còn chữ "đầu tiên"; bài không tự nhận là đầu tiên.
- ⚠ So với T2: hợp lý. Rủi ro trùng **vừa–cao** nếu T2 chỉ thay đồ thị bằng cây thuốc, vì bài đã có cặp dễ nhầm (contrastive note, mined confusion edges), mô hình nền đóng băng và open-set. Khoảng trống còn: risk–coverage/calibration (bài chỉ báo AUROC), ảnh tiêu bản/phòng thí nghiệm so với ảnh thực địa, tên tiếng Việt, cây thuốc nam.
- ⚠ Một số mục (Điểm mới 5 "không cần curate thêm", khuyến nghị fine-tune) là diễn giải của Scholar, không phải phát biểu của bài.

**Kết luận chung: ⚠ (không còn ✗).** Số liệu khớp toàn văn; phần so sánh là diễn giải, ghi rõ ở trên.
