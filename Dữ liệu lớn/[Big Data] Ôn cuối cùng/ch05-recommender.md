# Ch5 – Recommender systems

> Ký hiệu nguồn: **[OT p.N]** = slide tổng hợp của thầy `On tap_Big data_English_2026.pdf`; **[C1]** Ch1_Big Data Intro, **[LSH26]** slide3-lsh-2026, **[DR]** slide11-dimred-BK-v3-0104, **[MR]** Chapter 4_MapReduce, **[Spark]** Chapter 4_Spark, **[RS]** slide5-recsys-full-BK-2026, **[CL]** clustering-BK-2025, **[ST]** Data Streaming_Lecture, **[PR]** PageRank_2021, **[GR]** Graph_2024, **[VIZ]** Big Data Visualization_2024. Nhãn: [TỰ TÍNH] mình tính; [ĐOÁN]/[DIỄN GIẢI] suy ra, slide không nói thẳng.


> **Note của Kiên (lời thầy dặn):** Quan trọng nhưng thầy lướt hơi nhanh.

- Mô hình: X khách, S món, u: X×S→R, ma trận utility thưa [OT p.38].
- 3 hướng: "1. Content-based 2. Collaborative 3. Latent factor based" [OT p.40].
- Content-based: gợi ý món giống món user đã thích [OT p.41]. Ưu: không cần dữ liệu user khác, không cold-start/sparsity, gợi ý được món mới/ít người biết, giải thích được [OT p.42]. Nhược: tìm feature khó, user mới, **overspecialization** [OT p.43].
- Collaborative: tìm tập N user tương tự x rồi suy ra rating của x [OT p.44]. "Item-item often works better than user-user. Why? Items are simpler, users have multiple tastes" [RS p.33]. Nhược: Cold start, Sparsity, First rater, Popularity bias [OT p.51].
- Hybrid: thêm content-based để giải quyết món mới; demographic cho user mới [RS p.35].
- Latent factor: rating ≈ qᵢ·pₓ, tối thiểu SSE + regularization; r = μ + bₓ + bᵢ + qᵢ·pₓ [RS p.65, 67, 72]. Netflix Prize [RS p.39].
- Ứng dụng: cá nhân hoá học tập, gợi ý sản phẩm/phim (Amazon, Netflix: RS p.2–3, 39).

---
[⬅ Mục lục](README.md)
