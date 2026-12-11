# Ch7 – Data streaming

> Ký hiệu nguồn: **[OT p.N]** = slide tổng hợp của thầy `On tap_Big data_English_2026.pdf`; **[C1]** Ch1_Big Data Intro, **[LSH26]** slide3-lsh-2026, **[DR]** slide11-dimred-BK-v3-0104, **[MR]** Chapter 4_MapReduce, **[Spark]** Chapter 4_Spark, **[RS]** slide5-recsys-full-BK-2026, **[CL]** clustering-BK-2025, **[ST]** Data Streaming_Lecture, **[PR]** PageRank_2021, **[GR]** Graph_2024, **[VIZ]** Big Data Visualization_2024. Nhãn: [TỰ TÍNH] mình tính; [ĐOÁN]/[DIỄN GIẢI] suy ra, slide không nói thẳng.


> **Note của Kiên (lời thầy dặn):** Point-to-point / n-to-n, phải có message queue. Xem ý nghĩa của Kafka và Spark. Xem lại reservoir sampling. Nhớ filtering (sẽ có câu hỏi). Luôn nghĩ về ứng dụng.

- Kiến trúc: Data source → Collection → **Message queuing** → Analysis → In-memory store → Data access [OT p.63]; Kafka ở tầng message queue, Spark ở tầng analysis [OT p.64].
- Producer / broker / consumer: "Producer sends a message to a broker; Broker puts the message into a queue; Consumer reads the message from the broker" [ST p.11]. Vì sao cần queue (tách producer/consumer): nếu consumer chậm, "backpressure is building… data is now virtually dropping onto the floor and is gone forever" [ST p.13].
- **Point-to-Point vs Publish/Subscribe**: P2P = 1 message vào queue, **1 receiver** nhận; Pub/Sub = publisher gửi vào topic, **nhiều subscriber** nhận [ST p.17] (hình). Kiên ghi "n to n" – slide dùng tên Pub/Sub.
- Kafka: "publish-subscribe messaging rethought as a distributed commit log" – Fast, Scalable, Durable, Distributed [ST p.19]; Topic, Offset, Broker, Partition, Replica; ZooKeeper (Kafka không chạy được nếu thiếu) [ST p.20–21].
- Delivery semantics: at most once (có thể mất), at least once (không mất, có thể trùng; "preferred"), exactly once (chỉ qua Streams API của Kafka) [ST p.14, 22].
- Spark ở đây = engine xử lý stream, "The de facto platform for general-purpose distributed computation"; có Spark Streaming, MLlib, GraphX [ST p.29–30]. Stream vs DBMS: "the query is continuously executed", user đăng ký 1 lần, kết quả được đẩy [ST p.26]. Windows: sliding/tumbling [ST p.37–41].
- ThingsBoard: giải pháp nhỏ "do not need Kafka + Spark" [ST p.32]. Edge/fog/cloud [ST p.52–61].
- **Reservoir sampling** (mẫu cỡ cố định s): giữ s phần tử đầu; phần tử thứ n (n>s) giữ với xác suất s/n, nếu giữ thì thay ngẫu nhiên 1 phần tử trong mẫu; sau n phần tử mỗi phần tử có xác suất s/n [OT p.71].
- Mẫu theo tỉ lệ cố định: hash **key** (vd user) vào b bucket, lấy nếu ≤ a (30% → b=10, lấy 3 bucket đầu) [OT p.70]. Vì sao lấy theo user chứ không theo từng query: [OT p.67–69].
- **Filtering / Bloom filter**: bài toán lọc 1B email hợp lệ chỉ với 1GB RAM [OT p.72]; mảng bit + k hash; qua nếu **tất cả** bit = 1 [OT p.74]. Không có false negative (mọi key thuộc S đều qua), có false positive (spam lọt) [OT p.75]. Ví dụ slide: 1B darts, 8B bits → tỉ lệ bit 1 ≈ 0.1175 = xác suất false positive (k=1) [ST p.47; OT p.78]. Với k=2 hash: 1−e^(−2/8)=0.2212 → FP ≈ 0.2212² ≈ **0.049** [TỰ TÍNH; công thức trong slide là ảnh nên mình tự tính, kiểm lại].
- Khác: Count-Min Sketch (đếm tần suất), Flajolet-Martin (đếm phần tử phân biệt, ước lượng 2^r) [ST p.48–51].
- Ví dụ ứng dụng: tưới tiêu thông minh (sensors→gateway→in-stream analytics + batch) [ST p.60]; Smart Bus edge/fog/cloud [ST p.61].

---
[⬅ Mục lục](README.md)
