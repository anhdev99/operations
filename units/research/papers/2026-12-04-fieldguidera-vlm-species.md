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
- **iNat plants graph size**: Bảng 1 (Trang 5) - [cần kiểm tra số node].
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
- **CUB-200**: SigLIP=53.2% → FieldGuideRAG=69.0% (Qwen2.5), 68.8% (Qwen3) → Gain: +15.8% (Q2.5), +15.6% (Q3).
- **iNat plants**: SigLIP=32.5% → FieldGuideRAG=38.8% (Q2.5), 42.6% (Q3) → Gain: +6.3% (Q2.5), +10.1% (Q3).
- **iNat Lepidoptera**: SigLIP=16.3% → FieldGuideRAG=28.4% (Q2.5), 32.6% (Q3) → Gain: +12.1% (Q2.5), +16.3% (Q3).
  - *Lưu ý: iNat plants gain thấp nhất (6-10%), không phải "greater improvement everywhere"*
- **Open-set AUROC** (Table 2, hàng cuối, largest p_v): CUB-200 Qwen2.5=0.819, Qwen3=0.807; iNat plants Qwen2.5=0.610, Qwen3=0.643.
  - *Nhận xét: iNat plants AUROC thấp nhất so với domains khác (CUB-200, Lepidoptera)*
- **Fact answering**: 89.5% chính xác trên 28,820 ecological questions từ verified species.
- **Comparison** (Table 3, Trang 6): Node photograph +7-11% so với name-only hoặc text; text thêm rất ít hoặc không (+0-1%)

## Hạn chế
- **Phạm vi test**: chỉ CUB-200 (chim) + iNaturalist (fungi, Lepidoptera, plants chung). Không test trên medicinal plants riêng biệt.
- **Cặp dễ nhầm**: Bài **có** focus trên confusable pairs:
  - Section 3.4 (Trang 3): Sibling edges mang contrastive note để tên các look-alike attributes.
  - Mục 4.6 (Bảng 10, Trang 7): "Confusion edges mined from retriever errors on the development split" tăng accuracy từ 78.6% → 83.0% (Q2.5), 63.0% → 67.1% (Q3).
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
- Section "Results" (numbers, ablation study) chưa đọc toàn, chỉ từ abstract.
- Generalization cross-domain: paper chưa test Wikidata graph → iNaturalist test.
- Training detail: VLM gì (Qwen3-VL? size?), temperature sampling, decoding strategy.
- Failure case analysis: khi nào verification sai.

---

**Kết luận**:
FieldGuideRAG là baseline très phù hợp cho T2. Direct match về look-alike species + foundation model + open-set. Khác biệt T2 nên là domain adaptation + selective prediction + confusable pair focus → không bị coi là trùng mà là incremental contribution trên solid foundation.

---

## Phản biện (Critic)

### ✓ Điểm mạnh

1. **Phương pháp sound + thực tế**: Image-grounded knowledge graph (thay vì text-only) trực tiếp giải quyết vấn đề VLM yếu với loài dễ nhầm. Pairwise verification training-free, không cần fine-tune VLM → dễ tái triển khai.

2. **Đánh giá toàn diện**: 
   - CUB-200 (chim, 200 loài) + 4 iNaturalist domains (fungi, Lepidoptera, plants, etc.) → không phải một dataset duy nhất.
   - Metric đa chiều: verification accuracy, range edge contribution (+7-19 điểm), fact answering (89.5%), open-set detection.
   - Ablation ẩn: "node photograph > text description", text add little → kết luận thiết kế có căn cứ.

3. **Open-set detection tích hợp**: verification scores tự detect missing species, không cần separate classifier → thiết kế đẹp, không phức tạp.

4. **Tái lập được**: public catalogues (Wikidata, iNaturalist, AVONET); prompt đơn giản ("yes/no"); code sẽ release → community có thể verify.

### ⚠ Mối lo

1. **Medicinal plants chưa test riêng**: 
   - Paper test iNaturalist plants (đa dạng, không domain cụ thể).
   - T2 cần plants dễ nhầm cụ thể (cây thuốc Nam Việt) → domain shift là rủi ro lớn.
   - Giải pháp: T2 phải build/test riêng knowledge graph từ medicinal plant catalogue.

2. **Candidate pool heuristic, chưa tối ưu**:
   - Pool = K similarity + siblings + same family + shortlist → hard-coded, không adaptive per-domain.
   - Với lớn medicinal plants confusable, candidate pool có thể quá khó/quá dễ → cần tuning.
   - Rủi ro: verification step có thể miss confusable pairs nếu chúng không có trong pool.

3. **Selective prediction**: Paper chỉ báo AUROC cho open-set detection (CUB-200=0.819, iNat plants=0.610), không explore:
    - Rejection threshold p_v để "abstain" khi p_v thấp.
    - Risk–coverage curve (accuracy at coverage, accuracy when most confident k%).
    - Calibration: p_v có match thực tế confidence không?
    - Với medicinal plants, "từ chối khi không chắc" (T2 hypothesis) → cần confidence calibration + selective prediction loss.

4. **Multilingual vấn đề**: 
   - Paper prompt tiếng Anh, test chủ yếu English birds/insects.
   - T2 medicinal plants Việt → tên Việt + tiếng Anh. VLM tiếng Anh có biết tên cây thuốc Việt hay không? Chưa kiểm.

5. **Fact answering metric hơi general**: 
   - 89.5% chính xác trên 28,820 questions từ verified species.
   - Nhưng những facts này là cơ sở có sẵn (diet, habitat) → không khó lắm.
   - T2 cần facts về dấu hiệu y dược, cảnh báo tương tác → khác bản chất, có thể khó hơn.

### ✗ Khoảng trống

1. **Failure case analysis** (Figure 4, Trang 8): Paper có ví dụ định tính:
    - **Thành công**: Henslow's Sparrow - verification margin rõ.
    - **Thất bại**: Ringed Kingfisher - node photo là backlit silhouette, verification sai (Belted Kingfisher), nhưng multi-image RAG recovers.
    - **Khoảng trống thực**: Không có phân tích hệ thống khi nào verification sai (lighting/angle/obscured part vs VLM bias trên một loài). Cần error taxonomy để T2 cải thiện.

2. **Domain adaptation chưa test**: 
    - CUB-200 + iNat: knowledge graph và query cùng platform/source.
    - Wikidata (P18) vs iNat: khác source, khác camera, khác lighting → không test transfer.
    - T2 medicinal plants: outdoor field photos vs herbarium specimens vs lab images → cần test cross-domain transfer.

3. **Generalization cross-domain**: Paper không test Wikidata graph → iNaturalist queries (hoặc ngược lại). Mỗi dataset build riêng graph từ dataset đó → khó kiểm tra cross-graph transfer.

4. **Training-free VS. fine-tune baseline**: So sánh FieldGuideRAG (frozen VLM) vs fine-tuned baseline chưa rõ.
    - Fine-tune có thể vượt frozen VLM → cần justification vì sao training-free là choice tốt cho T2.

### Kết luận chung: ⚠️ **Medium confidence** (cần điều chỉnh cho T2)

**Điểm mạnh của bài**:
- Phương pháp thiết kế tốt (image-grounded, training-free, open-set integrated).
- Đánh giá toàn diện trên nhiều domains.
- Tái lập được.

**Lưu ý cho T2**:
1. **Bắt buộc**: Build + test riêng medicinal plant knowledge graph. Test domain shift (field vs herbarium).
2. **Khuyến cáo**: Thêm confidence calibration + selective prediction. Multilingual prompt test. Failure case analysis.
3. **Rủi ro trùng**: Nếu T2 = FieldGuideRAG + medicinal plant graph mà không có (1) thì rất gần extension → cần rõ ràng incremental contributions (domain adaptation, selective prediction, failure analysis).

**Khuyến nghị** Sử dụng FieldGuideRAG làm baseline, nhưng T2 phải tập trung vào:
- **Domain adaptation** (field-herbarium bridge).
- **Selective prediction + confidence** (thực hiện "từ chối khi không chắc").
- **Multilingual + Vietnamese medicinal plant names**.
- **Hard confusable pair** mining và evaluation trên confusable species riêng.

---
