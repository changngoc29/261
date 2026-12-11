# Ví dụ có lời giải trong slide review của thầy

> Ký hiệu nguồn: **[OT p.N]** = slide tổng hợp của thầy `On tap_Big data_English_2026.pdf`; **[C1]** Ch1_Big Data Intro, **[LSH26]** slide3-lsh-2026, **[DR]** slide11-dimred-BK-v3-0104, **[MR]** Chapter 4_MapReduce, **[Spark]** Chapter 4_Spark, **[RS]** slide5-recsys-full-BK-2026, **[CL]** clustering-BK-2025, **[ST]** Data Streaming_Lecture, **[PR]** PageRank_2021, **[GR]** Graph_2024, **[VIZ]** Big Data Visualization_2024. Nhãn: [TỰ TÍNH] mình tính; [ĐOÁN]/[DIỄN GIẢI] suy ra, slide không nói thẳng.


Các trang cuối (p.94–101) **không có bài tập kèm đáp án**: p.94–97 là công thức/thuật toán Approximate PPR (push), p.98 là đồ thị minh hoạ, p.99 danh sách kĩ thuật visualization, p.100 hình thức thi, p.101 tỉ lệ điểm. Các ví dụ có lời giải nằm rải rác:
| Trang | Ví dụ | Kết quả slide |
|---|---|---|
| p.14 | MinHash: ma trận 0/1, hoán vị → signature | sig/sig 0.67 và 1.00 so với col/col 0.75 và 0 |
| p.15 | LSH r=5, b=20 | bảng 1−(1−tʳ)ᵇ: t=0.8 → 0.9996 |
| p.26 | CUR: độ quan trọng hàng | [3,4,5] = 50, [3,0,1] = 10, chọn hàng đầu gấp 5 lần |
| p.34, 36–37 | WordCount; Common Friends | bảng map/reduce từng bước |
| p.48 | Item-Item CF, \|N\|=2 | r(1,5) = (0.41·2 + 0.59·3)/(0.41+0.59) = **2.6** |
| p.68 | Lấy mẫu query ngây thơ | đáp án đúng d/(x+d); trang bị cắt, dòng kết quả mẫu không hiện |
| p.76–78 | Bloom: 1B email, 8B bit | k=1: 1−e^(−1/8) = **0.1175**; k=2: (1−e^(−1/4))² slide ghi **0.0493** (mình tính ra 0.0489 [TỰ TÍNH], lệch do làm tròn) |
| p.81 | PageRank flow model | đồ thị 6 node, chỉ minh hoạ phép chia r/d |
Slide gốc có thêm bài tập/ví dụ ở: [LSH26] p.37, 46, 84, 87; [RS] p.18–20, 23; [DR] p.19, 21; [MR] p.60–68; [PR] p.42. Chưa tự giải hết.

---
[⬅ Mục lục](README.md)
