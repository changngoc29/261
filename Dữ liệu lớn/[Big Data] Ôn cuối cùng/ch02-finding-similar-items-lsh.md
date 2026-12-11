# Ch2 – Finding similar items (LSH)

> Ký hiệu nguồn: **[OT p.N]** = slide tổng hợp của thầy `On tap_Big data_English_2026.pdf`; **[C1]** Ch1_Big Data Intro, **[LSH26]** slide3-lsh-2026, **[DR]** slide11-dimred-BK-v3-0104, **[MR]** Chapter 4_MapReduce, **[Spark]** Chapter 4_Spark, **[RS]** slide5-recsys-full-BK-2026, **[CL]** clustering-BK-2025, **[ST]** Data Streaming_Lecture, **[PR]** PageRank_2021, **[GR]** Graph_2024, **[VIZ]** Big Data Visualization_2024. Nhãn: [TỰ TÍNH] mình tính; [ĐOÁN]/[DIỄN GIẢI] suy ra, slide không nói thẳng.


> **Note của Kiên (lời thầy dặn):** Mục tiêu: chuyển thành vector đặc trưng; cần công thức khoảng cách. Shingling → MinHash → LSH. Không học thuộc công thức; thầy hỏi LSH dùng ở đâu; điểm hay là dựng được hình chữ S; phân biệt false positive / false negative. (Kiên chưa hiểu "locality": xem giải thích bên dưới.)

Chốt 1 câu: biến mỗi thứ (văn bản, ảnh, người dùng) thành tập/vector, rồi tìm cặp "gần nhau" mà **không** so sánh mọi cặp.
- Pipeline: "1. Shingling: Converts a document into a set representation (Boolean vector) 2. Min-Hashing: Convert large sets to short signatures, while preserving similarity 3. Locality-Sensitive Hashing: Focus on pairs of signatures likely to be from similar documents – Candidate pairs!" [OT p.11]
- Độ đo: Jaccard (tập), Cosine (vector, văn bản), Euclid/Manhattan, Hamming [LSH26 p.11–13]; Jaccard distance = 1 − Jaccard similarity [OT p.12].
- Min-hash: Pr[h(C1)=h(C2)] = sim(D1,D2) [OT p.14; LSH26 p.30]. Ví dụ sig/sig 0.67 vs col/col 0.75 [OT p.14].
- **"Locality" là gì (Kiên chưa hiểu)** [DIỄN GIẢI]: hash thường cố tình rải đều, 2 thứ giống nhau vẫn rơi vào ngăn khác nhau. Hash "locality-sensitive" ngược lại: 2 thứ **giống nhau thì rơi cùng ngăn (bucket)**, khác nhau thì hiếm khi cùng ngăn. Ví dụ đời thường: xếp hồ sơ vào tủ theo quận; muốn tìm người ở gần nhau thì chỉ cần mở đúng ngăn quận đó, khỏi lục cả thành phố. Slide: "Pass 1: … hash them to buckets such that documents that are similar hash to the same bucket. Pass 2: Only compare document that are candidate" và "Instead of O(N²) comparisons, we need O(N)" [LSH26 p.10]. Định nghĩa hình thức (d1,d2,p1,p2)-sensitive [LSH26 p.65].
- Banding: chia M thành b band × r hàng; "Candidate column pairs are those that hash to the same bucket for ≥ 1 band" [OT p.15]. P(cặp có sim t thành candidate) = 1 − (1 − tʳ)ᵇ [OT p.15]; bảng r=5, b=20: t=0.2→0.006, 0.5→0.470, 0.8→0.9996 [OT p.15].
- **Hình chữ S (S-curve)**: đường xác suất vs độ giống nhau t, dốc đứng quanh ngưỡng s ≈ (1/b)^(1/r) [LSH26 p.54]. Mục tiêu lý tưởng là bậc thang (=1 nếu t>s, =0 nếu t<s) [LSH26 p.50].
- **False positive / negative**: "False negatives" = cặp thật sự giống (sim>s) nhưng không chung band nào → mất vĩnh viễn; "False positives" = cặp không giống (sim<s) nhưng vẫn thành candidate → chỉ tốn công kiểm tra rồi loại [LSH26 p.52, 59]. Ví dụ: s=0.8, b=20, r=5: cặp 80% giống bị bỏ sót ≈ (1−0.8⁵)²⁰ = 0.00035 (≈1/3000); cặp 30% giống thành candidate ≈ 4.74% [LSH26 p.47–48]. Đánh đổi: ít band hơn (15×5) → ít false positive, nhiều false negative [LSH26 p.49].
- **LSH dùng ở đâu** (thầy hỏi): tìm tài liệu gần trùng (website mirror, tin giống nhau, đạo văn) [LSH26 p.14]; ảnh giống nhau (scene completion) [p.4–7]; khách hàng/sản phẩm giống nhau [p.8]. Danh sách rộng: "Audio processing • Healthcare • Image/Video processing • Plagiarism/Near-Duplicate Detection • Security, privacy … Social Media and Community Detection …" [LSH26 p.60]. Trong recsys: tìm láng giềng gần để giảm chi phí "near-neighbor search in high dimensions (LSH)" [RS p.38].
- Cosine → random hyperplanes; Euclid → chiếu lên đường thẳng [LSH26 p.76–80].

---
[⬅ Mục lục](README.md)
