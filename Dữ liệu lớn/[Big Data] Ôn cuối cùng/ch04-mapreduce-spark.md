# Ch4 – MapReduce (Hadoop) & Spark

> Ký hiệu nguồn: **[OT p.N]** = slide tổng hợp của thầy `On tap_Big data_English_2026.pdf`; **[C1]** Ch1_Big Data Intro, **[LSH26]** slide3-lsh-2026, **[DR]** slide11-dimred-BK-v3-0104, **[MR]** Chapter 4_MapReduce, **[Spark]** Chapter 4_Spark, **[RS]** slide5-recsys-full-BK-2026, **[CL]** clustering-BK-2025, **[ST]** Data Streaming_Lecture, **[PR]** PageRank_2021, **[GR]** Graph_2024, **[VIZ]** Big Data Visualization_2024. Nhãn: [TỰ TÍNH] mình tính; [ĐOÁN]/[DIỄN GIẢI] suy ra, slide không nói thẳng.


> **Note của Kiên (lời thầy dặn):** Map là dữ liệu → dữ liệu; Reduce là dữ liệu → kết quả. Khi giải thì nghĩ hàm reduce trước. Có thể ra bài tìm bạn chung. Chắc chắn có 1 bài, đọc kĩ.

- Mô hình: "Map (k1, v1) → <k2, v2>* ; Reduce (k2, list (v2)) → list (v3) (All values with the same key are sent to the same reducer)" [OT p.32; MR p.12]. Ví dụ đếm xu: "Mapper: Categorize coins by their face values; Reducer: Count the coins in each face value in parallel" [MR p.9].
- Combiner = mini-reducer chạy sau map để giảm traffic mạng [OT p.32; MR p.44]. Chỉ dùng được với hàm **distributive**: "Min/Max(), Sum(), Count(), TopK()"; không dùng với "Mean(), Median(), Rank()" [MR p.69]. Trung bình: phải gửi cặp (tổng, số lượng) thay vì trung bình cục bộ; ví dụ sai 87.5 vs đúng 90 [MR p.65–67].
- Các bài mẫu trong slide (có lời giải, nên đọc lại hết):
  - Max nhiệt độ theo năm: Map emit (năm, nhiệt độ); Reduce lấy max [MR p.60–62].
  - Word length distribution: Map emit (length(w), w); Reduce đếm [MR p.70–72].
  - Inverted index + PageRank: Map emit (word, <page_id, rank>); Reduce sort theo rank [MR p.73–76].
  - **Bạn chung (Common Friends)**: Map: với mỗi bạn f của person, emit (<cặp person,f được sắp thứ tự>, **toàn bộ danh sách bạn của person**); Reduce: giao 2 danh sách của cùng cặp [MR p.79–81; OT p.35–37]. Ví dụ A→B,C,D; B→A,C,D … ra (A,B)→C,D [OT p.36–37].
  - Sort theo tần suất: 2 vòng MapReduce, vòng 2 đổi chỗ key/value [MR p.57]; Top-K: "the global top K must be a local top K in any reducer!" [MR p.59].
- HDFS: block, replica; "First replica… local node; Second replica… different rack; Third replica… same rack as the second" [MR p.32]; NameNode giữ metadata, DataNode giữ dữ liệu [MR p.34]. Ý tưởng "Bring Computation to Data" [OT p.30].
- Spark vs MapReduce (Chapter 4_Spark): MapReduce "multiple passes… All intermediate data had to be stored back in the file system" [Spark p.8]; Spark: RDD bất biến, transformations (lazy) vs actions [Spark p.19–29]; WordCount "3 lines of Spark" vs "50+ lines of Java MR" [Spark p.17]; sort 100TB: Hadoop 72 phút/2100 máy vs Spark 23 phút/207 máy [Spark p.18]. [OT] không có phần Spark → xếp ưu tiên thấp hơn.

---
[⬅ Mục lục](README.md)
