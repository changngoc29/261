# Ch9 – Graph computing (Personalized PageRank)

> Ký hiệu nguồn: **[OT p.N]** = slide tổng hợp của thầy `On tap_Big data_English_2026.pdf`; **[C1]** Ch1_Big Data Intro, **[LSH26]** slide3-lsh-2026, **[DR]** slide11-dimred-BK-v3-0104, **[MR]** Chapter 4_MapReduce, **[Spark]** Chapter 4_Spark, **[RS]** slide5-recsys-full-BK-2026, **[CL]** clustering-BK-2025, **[ST]** Data Streaming_Lecture, **[PR]** PageRank_2021, **[GR]** Graph_2024, **[VIZ]** Big Data Visualization_2024. Nhãn: [TỰ TÍNH] mình tính; [ĐOÁN]/[DIỄN GIẢI] suy ra, slide không nói thẳng.


> **Note của Kiên (lời thầy dặn):** Personalized PageRank.

- **Personalized PageRank (Ch9)**: chọn seed node s, chạy PPR với teleport set = {s}, "if s belongs to a nice cluster, the random walk will get trapped inside the cluster" [OT p.89; GR p.9]. Sắp node theo điểm PPR giảm dần, **sweep** và chọn chỗ **conductance** φ cực tiểu = cụm tốt [OT p.90–92]. Conductance = đo mức nối ra ngoài so với độ dày của nhóm [OT p.91]. Tính xấp xỉ bằng thao tác push [OT p.94–98; GR p.19–22]. Ứng dụng: tìm community quanh 1 người (mạng xã hội, movies-actors) [GR p.6–7].

---
[⬅ Mục lục](README.md)
