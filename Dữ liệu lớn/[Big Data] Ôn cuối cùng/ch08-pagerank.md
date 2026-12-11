# Ch8 – PageRank

> Ký hiệu nguồn: **[OT p.N]** = slide tổng hợp của thầy `On tap_Big data_English_2026.pdf`; **[C1]** Ch1_Big Data Intro, **[LSH26]** slide3-lsh-2026, **[DR]** slide11-dimred-BK-v3-0104, **[MR]** Chapter 4_MapReduce, **[Spark]** Chapter 4_Spark, **[RS]** slide5-recsys-full-BK-2026, **[CL]** clustering-BK-2025, **[ST]** Data Streaming_Lecture, **[PR]** PageRank_2021, **[GR]** Graph_2024, **[VIZ]** Big Data Visualization_2024. Nhãn: [TỰ TÍNH] mình tính; [ĐOÁN]/[DIỄN GIẢI] suy ra, slide không nói thẳng.


> **Note của Kiên (lời thầy dặn):** Quan tâm ứng dụng. Chú ý dead end và spider trap.

- Ý chính: "Links as votes… Links from important pages count more. Recursive question!" [OT p.79]. Mô hình lướt web ngẫu nhiên: PageRank = xác suất giới hạn ở mỗi trang [OT p.80]. r = M·r, M cột-ngẫu nhiên, Mⱼᵢ = 1/dᵢ [OT p.82]; giải bằng **power iteration**, r⁽⁰⁾ = 1/N, lặp đến khi |r⁽ᵗ⁺¹⁾−r⁽ᵗ⁾|₁ < ε, ~50 vòng là đủ [OT p.84].
- **Dead end**: trang không có link ra → "importance to leak out". **Spider trap**: mọi link ra nằm trong nhóm → "eventually spider traps absorb all importance" [OT p.85; PR p.34]. Phân biệt cho dễ: dead end làm điểm **rò mất**; spider trap làm điểm **bị hút hết** về nhóm kẹt. Chú ý [PR p.39]: spider trap không làm hỏng toán nhưng điểm không như mong muốn; dead end làm ma trận không còn column-stochastic.
- Giải pháp: teleport. "With prob. β, follow a link at random; With prob. 1-β, jump to some random page; β typically 0.8 to 0.9" [OT p.86]; dead end thì luôn teleport (xác suất 1) [PR p.38]. Google matrix A = βM + (1−β)[1/N] [OT p.87]. Ví dụ β=0.8, dòng y: 7/15 [PR p.42].
- Hạn chế PageRank: thiên về độ phổ biến chung, dễ bị link spam → Topic-specific PR, TrustRank [PR p.55].
- Các số liệu thực nghiệm PageRank/Spark của nhóm (seminar) ở thư mục `pagerank/` của seminar nhóm; không cần cho thi.

---
[⬅ Mục lục](README.md)
