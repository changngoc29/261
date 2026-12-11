# Bảng "bài toán thực tế → kĩ thuật" (dạng câu ứng dụng)

> Ký hiệu nguồn: **[OT p.N]** = slide tổng hợp của thầy `On tap_Big data_English_2026.pdf`; **[C1]** Ch1_Big Data Intro, **[LSH26]** slide3-lsh-2026, **[DR]** slide11-dimred-BK-v3-0104, **[MR]** Chapter 4_MapReduce, **[Spark]** Chapter 4_Spark, **[RS]** slide5-recsys-full-BK-2026, **[CL]** clustering-BK-2025, **[ST]** Data Streaming_Lecture, **[PR]** PageRank_2021, **[GR]** Graph_2024, **[VIZ]** Big Data Visualization_2024. Nhãn: [TỰ TÍNH] mình tính; [ĐOÁN]/[DIỄN GIẢI] suy ra, slide không nói thẳng.


| Bài toán thực tế | Kĩ thuật | Căn cứ |
|---|---|---|
| Tìm bài/ảnh/sản phẩm gần trùng ở quy mô lớn | Shingling→MinHash→LSH | LSH26 p.14, 60 |
| Cá nhân hoá (học tập, mua sắm, phim) | Recommender (content/CF/latent) | RS p.8, 40 |
| Nén dữ liệu nhiều chiều, vẽ, tăng tốc mô hình | PCA/SVD (CUR nếu cần dễ diễn giải) | DR p.4, 64, 71 |
| Đếm/thống kê trên dữ liệu khổng lồ lưu ở nhiều máy | MapReduce/Spark | MR p.9, Spark p.8 |
| Dữ liệu cảm biến/click chảy liên tục, cần phản ứng nhanh | Kafka (queue) + Spark Streaming; edge/fog | ST p.12, 29, 52 |
| Lọc spam/kiểm tra "đã thấy chưa" với RAM nhỏ | Bloom filter | OT p.72–74 |
| Lấy mẫu từ luồng vô hạn | Reservoir (cỡ cố định) / hash theo key (tỉ lệ cố định) | OT p.70–71 |
| Xếp hạng độ quan trọng (web, mạng xã hội) | PageRank (+ teleport) | OT p.79–87 |
| Tìm nhóm/cộng đồng quanh 1 người | PPR + sweep (conductance) | OT p.89–92 |
| Phân nhóm khách hàng/tài liệu | K-means (chọn k bằng elbow); hierarchical nếu không cần biết k | OT p.54, 60–61 |
| Vẽ hàng triệu điểm | Aggregation/LOD, sampling, pixel-oriented | OT p.99; VIZ p.59 |
Cách viết 1 câu tự luận: (1) gọi tên bài toán thuộc loại nào; (2) kĩ thuật chọn + 1 câu vì sao hợp (mục tiêu); (3) luồng xử lý ngắn; (4) giới hạn/đánh đổi (vd false positive, cold-start).

---
[⬅ Mục lục](README.md)
