# 📚 [Big Data] Ôn cuối cùng – CO5135 Dữ liệu lớn

> [!IMPORTANT]
> **Thi:** T2 14/12/2026 · 18:15 · 90 phút · B4-501
> **Đề:** 20 câu trắc nghiệm (5 điểm) + 5 câu tự luận (5 điểm). **Chỉ được dùng sách/tài liệu giấy**: slide ghi "Allow using books, ~~laptop, Internet~~", "laptop, Internet" bị gạch (OT p.100). In sẵn bộ này nếu cần.
> **Thầy dặn:** đề thiên về **ứng dụng**: gặp tình huống thực tế thì chọn đúng kỹ thuật big data, hiểu **vì sao**. Công thức là phụ.

## Cách dùng bộ này
Mỗi chương có cùng một khung:
1. 💡 **Một câu** tóm ý cả chương.
2. **Ví dụ đời thường** + hình/biểu đồ.
3. **Thầy muốn bạn nắm**: chỉ những ý thầy dặn, không thừa.
4. **Bài tập có ngữ cảnh**: bấm ▸ để xem lời giải.
5. 📄 **Trích nguyên văn slide** (ẩn ở cuối) để kiểm chứng.

## Mục lục
| | Chương | Thầy dặn nắm gì | Bài tập trong chương |
|---|---|---|---|
| 1 | [Big Data là gì?](ch01-gioi-thieu.md) | 4V; vấn đề big data ở **smart city, y tế**; chọn kỹ thuật theo mục tiêu | dịch sốt xuất huyết, cá nhân hoá bài tập |
| 2 | [Tìm thứ giống nhau (LSH)](ch02-finding-similar-items-lsh.md) | Shingling → MinHash → LSH, "locality", **hình chữ S**, **false positive/negative**, LSH dùng ở đâu | tin trùng, đạo văn |
| 3 | [Giảm chiều](ch03-giam-chieu.md) | PCA, SVD, CUR: khái niệm, **mạnh/yếu** | chọn số concept, SVD hay CUR |
| 4 | [MapReduce & Spark](ch04-mapreduce-spark.md) | ⭐ **chắc chắn có 1 bài**; nghĩ Reduce trước; **bạn chung** | đếm lượt xem, bẫy combiner |
| 5 | [Hệ gợi ý](ch05-recommender.md) | content-based vs CF, cold start | dự đoán điểm khoá học |
| 6 | [Phân cụm k-means](ch06-clustering.md) | ⭐ **k-means**, chọn k | phân nhóm khách ngân hàng |
| 7 | [Dữ liệu dòng](ch07-data-streaming.md) | ⭐ message queue, **Kafka/Spark**, P2P vs pub/sub, **reservoir**, **Bloom filter** | chặn tài khoản lừa đảo, camera |
| 8 | [PageRank](ch08-pagerank.md) | ⭐ **dead end, spider trap**, teleport | web SEO bẩn |
| 9 | [Personalized PageRank](ch09-graph-ppr.md) | ⭐ **PPR**, conductance, sweep | tìm nhóm bạn |
| 10 | [Trực quan hoá](ch10-visualization.md) | ứng dụng, **query**, **data mining**, 6 kỹ thuật | dashboard xe buýt |

**Dùng chung:**
- 🇻🇳 [12-ung-dung-viet-nam.md](12-ung-dung-viet-nam.md): ví dụ big data ở Việt Nam để viết câu smart city/y tế (thầy không phát tài liệu phần này).
- 🧭 [11-bang-bai-toan-ky-thuat.md](11-bang-bai-toan-ky-thuat.md): bảng "gặp bài toán này → dùng kỹ thuật kia".
- 📝 [13-vi-du-co-loi-giai-trong-slide.md](13-vi-du-co-loi-giai-trong-slide.md): các ví dụ có đáp án trong slide ôn tập.
- [00-hinh-thuc-thi-va-slide.md](00-hinh-thuc-thi-va-slide.md): hình thức thi, danh sách slide.

## Kế hoạch ôn (gợi ý)
```mermaid
gantt
  dateFormat YYYY-MM-DD
  axisFormat %d/%m
  section Ôn
  Ch4 MapReduce + Ch7 Streaming         :a1, 2026-12-11, 1d
  Ch2 LSH + Ch8-9 PageRank + Ch6 k-means :a2, 2026-12-12, 1d
  Ch5 + Ch3 + Ch1 + Ch10 + ví dụ VN     :a3, 2026-12-13, 1d
  Đọc lại bảng 11 + bài sai, thi tối    :milestone, 2026-12-14, 0d
```

## Ký hiệu nguồn
Trong ngoặc là file slide + trang, ví dụ (OT p.35) = slide ôn tập trang 35.

| Viết tắt | File slide |
|---|---|
| OT | On tap_Big data_English_2026.pdf (slide ôn tập của thầy) |
| C1 | Ch1_Big Data Intro - HK1-25-26.pdf |
| LSH26 | slide3-lsh-2026.pdf |
| DR | slide11-dimred-BK-v3-0104.pdf |
| MR / Spark | Chapter 4_MapReduce.pdf / Chapter 4_Spark.pdf |
| RS | slide5-recsys-full-BK-2026.pdf |
| CL | clustering-BK-2025.pdf |
| ST | Data Streaming_Lecture.pdf |
| PR / GR | PageRank_2021.pdf / Graph_2024.pdf |
| VIZ | Big Data Visualization_2024.pdf |

[tự tính] = tự tính, slide không có; [diễn giải] = suy ra, slide không nói thẳng. Hình có chữ "mô phỏng" là dữ liệu giả để minh hoạ.
