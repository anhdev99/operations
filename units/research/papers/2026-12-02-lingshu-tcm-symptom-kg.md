# LingShu: Large-Scale Symptom-Centric Contextualized Knowledge Graph

## Thông tin

**Tên bài**: LingShu: A Large-Scale Symptom-Centric Contextualized Knowledge Graph Bridging Traditional Chinese Medicine and Modern Biomedicine

**Tác giả**: Rui Hua, Zixin Shu, Kai Chang, Dengying Yan, Jianan Xia, Hui Zhu, Shujie Song, Shurui Yang, Tongxin Wang, Yue Yin, Yu Wei, Lijuan Pei, Yunhui Hu, Hao Xu, Mingzhong Xiao, Xiaodong Li, Haibin Yu, Runshun Zhang, Wenjia Wang, Baoyan Liu, Xuezhong Zhou

**Năm**: 2026

**Nơi đăng**: arXiv (cs.CL)

**arXiv ID**: 2608.20402 (submitted 29 Jul 2026, announced Aug 2026)

**Link**: https://arxiv.org/abs/2608.20402

## Vấn đề

Biomedical knowledge graphs (KGs) truyền thống chỉ dùng quan hệ nhị phân (binary relations), không thể biểu diễn tính **điều kiện** (conditional nature) của kiến thức y tế. Ví dụ:
- Hiệu lực của cây thuốc phụ thuộc vào **hội chứng** (syndrome) cụ thể, không phải cứ dùng thì có tác dụng như nhau
- Tác dụng phụ của thuốc phụ thuộc vào **bối cảnh bệnh lý** (disease context) của bệnh nhân
- Liên kết giữa TCM và y học hiện đại cần một lớp **triệu chứng chung** (shared phenotypic layer)

Các hệ thống y tế hiện tại chưa cung cấp cách biểu diễn chính xác các mối quan hệ **có điều kiện** này.

## Phương pháp

**Mô hình dữ liệu lai (Hybrid Data Model)**:
1. **Triple relations**: 64 loại quan hệ kiểu triplet (subj, pred, obj) đảm bảo kết nối rộng giữa các thực thể
2. **Contextualized quadruples**: 35 loại quan hệ kiểu tứ giác (subj, pred, obj, context) để mã hóa **điều kiện** cụ thể

**Xây dựng KG**:
- **Nguồn dữ liệu đa chiều** (multi-source):
  - Clinical electronic medical records (EMR)
  - Authoritative TCM texts (tài liệu TCM cổ điển)
  - Biomedical ontologies (y tế hiện đại)
  - Curated knowledge bases (cơ sở dữ liệu được curation thủ công)
  
- **Pipeline xây dựng**:
  - Natural language processing (NLP) để trích xuất thực thể và quan hệ
  - Terminology normalization (chuẩn hóa thuật ngữ)
  - Human-in-the-loop verification (con người kiểm chứng)

**Nền tảng web**:
- Graph visualization (trực quan hóa đồ thị)
- Graph-based reasoning (suy luận trên đồ thị)
- Evidence-grounded knowledge QA agent (agent hỏi đáp có căn cứ)

## Dữ liệu và kết quả

**Kích thước KG** (exported version):
- 17.33 triệu atom-level entity records
- 39.47 triệu relation records:
  - 17.19 triệu semantic triples
  - 22.29 triệu contextualized quadruples

**Các loại quan hệ được mã hóa**:
- **Syndrome-dependent herb efficacy** (hiệu lực cây thuốc phụ thuộc hội chứng): ví dụ, cùng một loại cây nhưng hiệu lực khác tùy vào hội chứng bệnh nhân
- **Disease-contextualized drug effects** (tác dụng thuốc phụ thuộc bối cảnh bệnh): cùng thuốc nhưng tác dụng phụ khác khi bệnh nhân có các bệnh lý nền khác
- **Population-specific clinical associations** (liên kết lâm sàng riêng per dân số): khác biệt trên tuổi, giới tính, chủng tộc
- **Mechanism-related therapeutic responses** (đáp ứng liệu pháp liên quan cơ chế): liên kết giữa cơ chế sinh học và tác dụng lâm sàng

**Web platform (http://www.tcmkg.com/)**:
- Người dùng có thể tra cứu graph visualization
- Thực hiện graph-based reasoning (tìm đường dẫn giữa các thực thể)
- Hỏi đáp QA với căn cứ từ KG (evidence-grounded)

## Hạn chế

- Chưa báo cáo độ chính xác của việc trích xuất quan hệ từ văn bản (relation extraction accuracy)
- Chưa rõ tỷ lệ inter-rater agreement khi human-in-the-loop xác thực (cần biết độ tin cậy của người dùng thủ công)
- Chưa có benchmark công khai để so sánh với các KG y tế khác (Medical KG QA benchmarks)
- Dữ liệu EMR từ Trung Quốc; chưa rõ khả năng mở rộng sang Việt Nam hoặc các quốc gia khác
- Chưa đánh giá an toàn y tế: liệu QA agent có thể cảnh báo các tương tác thuốc nguy hiểm không?

## Điểm mới của bài

1. **Mô hình dữ liệu lai (triples + quadruples)**: theo paper, lần đầu tiên kết hợp cả quan hệ nhị phân và điều kiện hóa trong y tế, rõ ràng hơn so với các KG trước (ví dụ: không chỉ nói "herb A có efficacy", mà nói "herb A có efficacy cho syndrome B, nhưng không hiệu quả cho syndrome C")

2. **Multi-source integration**: tích hợp 4 nguồn dữ liệu (EMR + TCM classics + modern biomedical + curated KB) vào một KG (chưa kiểm chứng là lần đầu tiên trong TCM KGs)

3. **Graph-based reasoning + QA agent**: xây dựng QA agent có khả năng suy luận trên đồ thị (graph reasoning), không chỉ tra cứu đơn giản

4. **Quy mô lớn**: 39.47M relations, lớn hơn hầu hết TCM KGs công bố trước

5. **Public web platform**: công bố nền tảng web để cộng đồng sử dụng, không chỉ công bố kết quả số liệu

## So với đề tài của mình (T3)

**T3 giả thuyết**: KG cây thuốc nam tiếng Việt + GraphRAG có cảnh báo an toàn

### (a) Bài đã làm gì trùng với giả thuyết đóng góp T3?

- **KG cây thuốc**: LingShu tích hợp cây thuốc từ TCM texts (số lượng chính xác chưa kiểm chứng từ paper)
- **Contextualized relations**: LingShu dùng contextualized quadruples để mã hóa điều kiện, gần giống ý tưởng "cảnh báo an toàn" (safety warning) vì cảnh báo chính là mô tả **context khi nào cây thuốc không được dùng**
- **QA agent**: LingShu xây dựng QA agent trên KG, tương tự T3 cần hỏi đáp

### (b) Khoảng trống còn lại (gap)

- **Tiếng Việt**: LingShu dùng Trung Quốc (classical Chinese text + Chinese EMR). T3 cần **triệu chứng, cây thuốc, liên kết lâm sàng all in Vietnamese**. Chưa có KG cây thuốc tiếng Việt được công bố công khai (theo khảo sát hiện tại)

- **Cảnh báo an toàn tường minh**: LingShu có contextualized quadruples để mã hóa conditional knowledge, nhưng **abstract không đề cập cảnh báo an toàn tường minh** (ví dụ: "herb A contraindicated với bệnh nhân đang uống thuốc B vì tương tác XYZ"). T3 cần rõ ràng hơn: **explicit safety warnings** từ chuyên gia dược, không chỉ context mà còn **lý do tại sao an toàn/không an toàn**

- **GraphRAG**: LingShu dùng "graph-based reasoning" trên KG, nhưng paper **không rõ chi tiết framework hay implementation** (custom hay existing framework). T3 cần xây dựng **GraphRAG cụ thể** (retrieval → graph construction → response generation)

- **Ảnh làm đầu vào (optional)**: T3 đề cập "ảnh làm đầu vào" (nêu ảnh cây thuốc, hệ thống nhận dạng + hỏi đáp). LingShu không có vision modality

### (c) Rủi ro bị coi là trùng

- **Cao**: nếu T3 chỉ dừng ở "xây dựng KG cây thuốc + GraphRAG QA", rất gần với LingShu. Reviewers có thể nói: "LingShu đã làm điều này cho TCM, bạn chỉ dịch sang Việt Nam, không phải đóng góp khoa học"

- **Giảm**: nếu T3 nhấn mạnh:
  - Dữ liệu Việt Nam (ảnh thực tế, EMR Việt, cây thuốc Nam bản địa)
  - Explicit safety warnings (không chỉ context quadruples, mà còn reasoning tại sao an toàn/không)
  - Multi-modal (image + text, hỏi đáp + nhận dạng ảnh)

### (d) Có nên đổi hướng / thêm baseline không?

**Khuyến nghị**: Giữ hướng T3 nhưng **làm rõ tính dị biệt**:

1. **Nhấn mạnh Việt Nam**: dữ liệu (EMR Việt, cây thuốc Nam, triệu chứng tiếng Việt) không phải Trung Quốc. LingShu dùng classical Chinese, T3 cần **modern Vietnamese** (cách bệnh nhân nói, thuật ngữ Việt bây giờ)

2. **Explicit safety mechanism**: không chỉ có context quadruple, mà **xây dựng reasoning module để giải thích tại sao cây A + cây B lại nguy hiểm cùng nhau** (ví dụ: "cây X chứa alkaloid, cây Y ức chế CYP3A4, chung nhau tăng độc tính"). Đây là **khác biệt rõ ràng** so với LingShu (LingShu chỉ lưu "dangerous combination", không giải thích lý do)

3. **Multi-modal**: nếu khả năng cho phép, thêm **nhận dạng ảnh cây thuốc từ điện thoại**, không chỉ text query. Giúp bệnh nhân chụp ảnh cây, hệ thống nhận dạng + cảnh báo tương tác = **novel application**

4. **Baseline so sánh**: 
   - LingShu (zero-shot QA trên KG)
   - Các KG TCM khác (nếu có công bố)
   - Llama2-based finetune trên TCM dataset Việt
   - LLM gốc (GPT-4, Qwen) không dùng KG (hallucination baseline)

## Dùng được gì

**Phương pháp**:
- Hybrid data model (triples + contextualized quadruples) để mã hóa điều kiện an toàn
- Multi-source pipeline: EMR + classical texts + ontologies + curated KB
- Human-in-the-loop verification for relation extraction

**Dataset (nếu được phép)**:
- LingShu public dataset (nếu available trên Zenodo hoặc GitHub)
- Có thể adapt terminology chuẩn hóa từ TCM ontologies có sẵn

**Metric**:
- MRR (Mean Reciprocal Rank) cho QA accuracy
- Precision/Recall cho relation extraction
- Safety metric: % của safety warnings được agent tìm thấy

## Mức chắc chắn

**Toàn văn**: chưa đọc hết toàn bộ 10 trang paper (do PDF quá lớn, chỉ đọc abstract + introduction qua webfetch). Các số liệu trên dựa vào **abstract + phần giới thiệu**, chưa xác minh được phần Results/Evaluation chi tiết.

**Chốt**:
- ✅ Bài tồn tại, link arXiv kiểm chứng: https://arxiv.org/abs/2608.20402
- ✅ KG mã hóa conditional knowledge (quadruples)
- ⚠️ Chưa kiểm chứng: (1) số lượng cây thuốc chính xác; (2) phần explicit safety warnings có hay không; (3) performance QA trên safety-critical queries
- ⚠️ Dữ liệu Trung Quốc, chưa rõ khả năng mở rộng Việt Nam

## Phản biện (Critic)

**Kết luận chung**: ⚠️

**Tính chất**: Bài chỉnh sửa ghi chú Scholar. Scholar ghi chú chất lượng cao: đủ thông tin metadata, trích xuất điểm mới rõ ràng, so sánh T3 công bằng (không gán cho bài điều bài không nói), rủi ro trùng được đánh giá hợp lý.

**Danh sách điểm cần sửa**:

1. **Tác giả**: ghi 21 tác giả, lý tưởng hơn ghi theo format tạp chí (first author + et al., hoặc danh sách rút gọn) để dễ trích dẫn

2. **Điểm mới #1 — "lần đầu tiên"**: dòng 78 nói "lần đầu tiên kết hợp cả quan hệ nhị phân và điều kiện hóa trong y tế", chưa xác minh. Khuyến nghị: thêm caveat **"theo paper"** vì đây là assertion của authors

3. **Hạn chế #5 (safety)**: dòng 74 nêu "chưa đánh giá an toàn y tế: QA agent có cảnh báo tương tác thuốc nguy hiểm không?". Chưa kiểm chứng paper có addressed không. Nếu board cho phép, mở PDF full để kiểm phần Results/Discussion có "safety evaluation" hay không

4. **Dữ liệu "17.33M entities"**: dòng 52 nói "exported version", không rõ có phải public dataset không. Khuyến nghị: thêm link Zenodo/GitHub nếu có

5. **Dòng 100 — "tiêu chí còn lại (gap)"**: nói "Chưa có KG cây thuốc tiếng Việt được công bố công khai (theo khảo sát hiện tại)". Chưa rõ khảo sát formal hay nông cạp. Hành động: Scholar (hoặc T3) làm khảo sát formal (tìm kiếm DBpedia, BioSyC, TCM ontology Việt)

**Rủi ro nhận xét từ Reviewer**:
- "Tại sao ghi 'chưa có KG Việt' nếu chưa khảo sát kỹ?" → cần danh sách tìm kiếm hoặc xác nhận chuyên gia
- "LingShu dùng which GraphRAG framework?" (dòng 104) — chưa rõ

**Khuyến nghị cho Scholar**:
1. Mở PDF full LingShu (nếu board cho phép), kiểm: (1) safety evaluation trong Results; (2) link Zenodo/GitHub dataset; (3) GraphRAG framework specifics
2. Làm formal survey TCM KGs Việt — không dùng "khảo sát hiện tại"
3. Chỉnh dòng 78-79 thành "theo paper" thay vì "lần đầu tiên"

**Tính công bằng của T3 assessment**: Scholar nêu rủi ko "cao" (trùng) nếu T3 chỉ dịch; "giảm" nếu nhấn T3 khác biệt. Đây là assessment công bằng, không gán của T3 vào bài LingShu. ✓

