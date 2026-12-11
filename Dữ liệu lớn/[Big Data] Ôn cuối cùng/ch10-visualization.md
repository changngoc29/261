# Ch10 – Big data visualization

> Ký hiệu nguồn: **[OT p.N]** = slide tổng hợp của thầy `On tap_Big data_English_2026.pdf`; **[C1]** Ch1_Big Data Intro, **[LSH26]** slide3-lsh-2026, **[DR]** slide11-dimred-BK-v3-0104, **[MR]** Chapter 4_MapReduce, **[Spark]** Chapter 4_Spark, **[RS]** slide5-recsys-full-BK-2026, **[CL]** clustering-BK-2025, **[ST]** Data Streaming_Lecture, **[PR]** PageRank_2021, **[GR]** Graph_2024, **[VIZ]** Big Data Visualization_2024. Nhãn: [TỰ TÍNH] mình tính; [ĐOÁN]/[DIỄN GIẢI] suy ra, slide không nói thẳng.


> **Note của Kiên (lời thầy dặn):** Hỏi về ứng dụng trong big data, thực hiện câu query, data mining…

- 6 kĩ thuật: "1. Pixel Oriented 2. Aggregation & Level of Details (LOD) 3. Distortion 4. Clutter Reduction 5. Query based 6. Parallel Computing via GPU or GPGPU" [OT p.99].
- Từ hình [VIZ] (mình nhìn ảnh): Pixel-oriented: mỗi giá trị = 1 pixel, sắp theo độ quan tâm (p.61); Aggregation/LOD: cây gộp, "Roll up / Drill down" (p.63); Distortion: bản đồ tàu điện kéo giãn vùng trung tâm (p.66); Clutter reduction: sampling, reordering (p.68); Query based: Database → Query Engine → REST API → view (p.72).
- Thách thức: "Squeezing millions and even billions of records into million pixels (1600 X 1200 = 2 million pixels)" [VIZ p.59].
- Nguyên tắc biểu đồ (Tufte): kể chuyện, trung thực (lie factor ≈ 1), tối giản (data-ink ratio); tránh 3D, chartjunk [VIZ p.29–43].

---
[⬅ Mục lục](README.md)
