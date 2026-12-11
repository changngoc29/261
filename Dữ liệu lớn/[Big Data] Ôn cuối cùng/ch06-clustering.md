# Ch6 – Clustering

> Ký hiệu nguồn: **[OT p.N]** = slide tổng hợp của thầy `On tap_Big data_English_2026.pdf`; **[C1]** Ch1_Big Data Intro, **[LSH26]** slide3-lsh-2026, **[DR]** slide11-dimred-BK-v3-0104, **[MR]** Chapter 4_MapReduce, **[Spark]** Chapter 4_Spark, **[RS]** slide5-recsys-full-BK-2026, **[CL]** clustering-BK-2025, **[ST]** Data Streaming_Lecture, **[PR]** PageRank_2021, **[GR]** Graph_2024, **[VIZ]** Big Data Visualization_2024. Nhãn: [TỰ TÍNH] mình tính; [ĐOÁN]/[DIỄN GIẢI] suy ra, slide không nói thẳng.


> **Note của Kiên (lời thầy dặn):** Quan trọng, tập trung vào k-means.

Chi tiết (trích C25, trang `tr.X`) ở [ch06-clustering-chi-tiet.md](ch06-clustering-chi-tiet.md). Lõi:
- K-means: chọn k → gán điểm vào centroid gần nhất → cập nhật centroid → lặp đến hội tụ [OT p.60; CL tr.27].
- Chọn k: thử nhiều k, khoảng cách trung bình tới centroid "falls rapidly until right k, then changes little" (elbow) [OT p.61]. Silhouette [CL tr.37].
- Ưu/nhược: O(tkn); local optimum; cần biết k; nhạy outlier; không hợp cụm non-convex [CL tr.31, theo tóm tắt].
- Euclid dùng centroid; không-Euclid dùng clustroid [OT p.57; CL tr.20–21]. Hierarchical: agglomerative vs divisive [OT p.54].
- Lỗi slide cần nhớ: [CL tr.52] 98% (thường 99.7%); [CL tr.63] 73,000 nhưng tính ra 73,600 (theo tóm tắt).

---
[⬅ Mục lục](README.md)
