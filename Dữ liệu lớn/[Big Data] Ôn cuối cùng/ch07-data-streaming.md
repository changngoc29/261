# Ch7 – Dữ liệu dòng (Data Streaming)

> [!TIP]
> **Một câu:** Dữ liệu chảy tới **liên tục, không bao giờ hết**, không lưu hết được. Phải xử lý ngay khi tới, và thường chỉ giữ **mẫu** hoặc **bản tóm tắt**.
>
> **Thầy dặn:** nhớ **message queue**, **Kafka** và **Spark** dùng để làm gì, **point-to-point vs n-to-n (pub/sub)**, **reservoir sampling**, **filtering (Bloom, chắc chắn hỏi)**. Luôn nghĩ tới **ứng dụng**.

## 1. Hiểu bằng ví dụ đời thường
Camera giao thông TP.HCM gửi hình về **mỗi giây** (xem [ứng dụng Việt Nam](12-ung-dung-viet-nam.md)). Không ai lưu hết rồi mới xử lý. Hệ thống phải: **nhận → xếp hàng chờ → phân tích ngay → lưu kết quả → hiển thị**.

## 2. Thầy muốn bạn nắm

### 2.1 Kiến trúc 5 tầng (thuộc lòng hình này)
```mermaid
flowchart LR
  S["📷 Nguồn<br/>camera, cảm biến, app"] --> C["Collection<br/>thu thập"]
  C --> Q["Message queue<br/><b>Kafka</b><br/>xếp hàng, đệm"]
  Q --> A["Analysis<br/><b>Spark Streaming</b><br/>phân tích"]
  A --> M["In-memory<br/>data store<br/>(kết quả mới, tra nhanh)"]
  A -.->|"lưu lâu dài"| LT[("Long term store<br/>database / HDFS")]
  M --> D["Data access<br/>dashboard, app"]
```
(OT p.63–64: Collection tier → Message queuing tier (Kafka) → Analysis tier (Spark) → In-memory data store → Data access tier. Hình slide còn có **Long term store** nối với Analysis tier, ghi chú: "We will not be covering this in detail. But you may want to persist analyzed data for future used".)

> [!NOTE]
> **In-memory store khác database thường ở đâu?** In-memory lưu trong **RAM**: đọc/ghi **rất nhanh** nhưng **mất khi tắt máy** và **đắt, dung lượng nhỏ**. Database thường lưu trên **đĩa**: chậm hơn, nhưng **bền** và chứa được nhiều. Vì vậy hệ thống dùng **cả hai**: in-memory cho kết quả "nóng" cần hiển thị ngay, long term store để giữ lâu dài [diễn giải; slide không so sánh hai loại này].

| Thành phần | Làm gì | Ví dụ đời thường |
|---|---|---|
| **Message queue / Kafka** | nhận dữ liệu từ nhiều nguồn, **đệm** lại để bên xử lý không bị ngộp; "publish-subscribe messaging rethought as a distributed commit log" (ST p.19) | **băng chuyền** ở nhà máy: hàng tới nhanh thì nằm chờ trên băng, không rơi mất |
| **Spark (Streaming)** | **phân tích** dữ liệu đang chảy (lọc, đếm, ML); có Spark Streaming, MLlib, GraphX (ST p.29) | **công nhân** đứng cuối băng chuyền xử lý từng món |

> [!NOTE]
> Hệ thống nhỏ thì không cần Kafka + Spark: slide ví dụ ThingsBoard "A small scale solution (do not need Kafka + Spark)" (ST p.32).

### 2.2 Point-to-point vs Pub/Sub (n-to-n)
```mermaid
flowchart LR
  subgraph P2P["Point-to-Point (hàng đợi)"]
    S1[Sender] --> Q1[(Queue)] --> R1["1 receiver nhận<br/>mỗi tin"]
  end
  subgraph PS["Publish/Subscribe (topic)"]
    P1[Publisher] --> T1[(Topic)]
    T1 --> SB1[Subscriber 1]
    T1 --> SB2[Subscriber 2]
    T1 --> SB3[Subscriber 3]
  end
```
(ST p.17)
- **Point-to-point:** mỗi tin **chỉ một** người nhận xử lý. Như **phiếu gọi món** trong bếp: đầu bếp nào rảnh lấy, không ai nấu trùng.
- **Pub/Sub:** mỗi tin **mọi** người đăng ký đều nhận. Như **kênh YouTube**: đăng 1 video, mọi người theo dõi đều thấy.

### 2.3 Đảm bảo giao tin (ST p.14)
| Kiểu | Ý nghĩa | Hợp với |
|---|---|---|
| **At most once** | có thể **mất**, không bao giờ lặp | log xem trang, mất vài dòng không sao |
| **At least once** | không mất, nhưng có thể **lặp** | cảnh báo, cộng dồn có khử trùng |
| **Exactly once** | không mất, không lặp | **thanh toán, chuyển tiền** |

### 2.4 Lấy mẫu (sampling)
**a) Lấy cố định một tỉ lệ (vd 1/10):** đừng bốc ngẫu nhiên từng dòng. Hãy **hash theo key** (vd user_id) rồi giữ trọn vẹn 1/10 số user (OT p.69–70). Lý do: bốc từng dòng làm sai các câu hỏi kiểu "user lặp truy vấn bao nhiêu lần" (OT p.68).

<details>
<summary>🔍 Chưa hiểu? Xem ví dụ số</summary>

**Đề (OT p.67–68):** kho log truy vấn của công cụ tìm kiếm, mỗi dòng là (user, truy vấn, giờ). Chỉ đủ chỗ lưu 1/10. Muốn biết **bao nhiêu % truy vấn của một user là lặp lại**.

Giả sử một user gõ **900 truy vấn đúng 1 lần** và **100 truy vấn đúng 2 lần**. Đáp án thật: 100 / (900 + 100) = **10%** là truy vấn lặp.

**Cách ngây thơ:** mỗi dòng bốc ngẫu nhiên, giữ với xác suất 1/10.
- Muốn nhìn ra một truy vấn lặp thì phải giữ được **cả 2 lần gõ**: 1/10 × 1/10 = **1/100**.
- Truy vấn lặp mà chỉ giữ được 1 trong 2 lần (xác suất 18/100) trông giống truy vấn gõ 1 lần.
- Trong mẫu: 90 truy vấn đơn + 18 truy vấn lặp-nhưng-trông-như-đơn + 1 cặp lặp nhìn thấy được. Tỉ lệ lặp tính được = 1 / 109 ≈ **0.9%**, thay vì 10%. Sai rất nhiều. (Công thức của slide: d / (10x + 19d) với x = 900, d = 100, ra 100/1090 ≈ 0.9%.) [tự tính, các con số 18/100 và 1/100 lấy từ OT p.68]

**Cách đúng:** hash user_id vào 10 ngăn (0–9), **chỉ giữ user rơi vào ngăn 0**, và giữ **toàn bộ** truy vấn của user đó.
- Cùng một user thì hash ra cùng một ngăn, nên hoặc có **tất cả** truy vấn của họ, hoặc **không có gì**.
- User được giữ thì ta thấy đủ cả 2 lần gõ, tính ra đúng 10% cho user đó. Vì ngăn 0 chứa ngẫu nhiên khoảng 1/10 số user, kết quả đại diện cho user nói chung.
- Hash không cần nhớ danh sách user nào đã giữ, chỉ cần chạy lại hàm hash là biết.

**Tổng quát (OT p.70):** chọn **key** phù hợp với câu hỏi (ở đây là user, không phải từng dòng). Muốn lấy a/b của dòng: hash key vào b ngăn, giữ nếu ngăn ≤ a.
</details>

**b) Reservoir sampling, giữ đúng s phần tử từ dòng vô hạn** (OT p.71):
1. Giữ nguyên s phần tử đầu tiên.
2. Phần tử thứ n tới (n > s): **giữ với xác suất s/n**. Nếu giữ thì thay **ngẫu nhiên** một phần tử cũ.
3. Kết quả: tại mọi thời điểm, **mỗi phần tử đã đi qua đều có cùng xác suất s/n** nằm trong mẫu.

![reservoir](images/ch07_reservoir.png)

### 2.5 Lọc bằng Bloom filter (thầy chắc chắn hỏi)
**Bài toán:** có danh sách S rất lớn (vd 1 tỉ email hợp lệ) không nhét nổi vào RAM. Mỗi phần tử mới tới, cần biết nhanh: **có trong S không?** (OT p.72)

**Cách làm** (OT p.74):
- Mảng **n bit**, ban đầu toàn 0. Có **k hàm hash**.
- Nạp S: với mỗi phần tử, bật các bit h₁(x)…hₖ(x) lên 1.
- Kiểm tra phần tử mới: **tất cả k bit đều là 1** thì "có thể có trong S"; **chỉ cần 1 bit là 0** thì **chắc chắn không có**.

> [!IMPORTANT]
> Bloom filter **không bao giờ có false negative** (phần tử trong S luôn qua: "All keys from S should pass", OT p.75), **chỉ có false positive**:
> **FP ≈ (1 − e^(−k·m/n))^k**, với m = số phần tử của S, n = số bit (OT p.77).

<details>
<summary>🔍 Chưa hiểu? Xem ví dụ 10 ô, k = 2</summary>

Hình dung một **tờ giấy 10 ô**, đánh số 0–9, ban đầu trống. Mỗi tên được "đăng ký" bằng cách đóng dấu vào **2 ô** do 2 hàm hash chỉ ra. (Các số ô dưới đây mình tự đặt cho dễ hiểu.)

**Nạp danh sách hợp lệ S:**
- "an@mail" → hash ra ô 2 và 7 → đóng dấu ô 2, 7
- "binh@mail" → hash ra ô 4 và 7 → đóng dấu ô 4, 7 (ô 7 đã có dấu thì thôi)

Tờ giấy giờ có dấu ở các ô **2, 4, 7**.

**Kiểm tra tên mới:** hash ra 2 ô, xem cả 2 ô đã có dấu chưa.
| Tên | 2 ô | Kết quả | Đúng không? |
|---|---|---|---|
| "an@mail" | 2, 7 | cả 2 có dấu → "có thể có" | ✅ đúng, an có trong S |
| "dung@mail" | 1, 7 | ô 1 **trống** → **chắc chắn không có** | ✅ đúng |
| "chi@mail" | 2, 4 | cả 2 có dấu → "có thể có" | ❌ **sai**: chi không có trong S, nhưng ô 2 là dấu của An, ô 4 là dấu của Bình |

Dòng cuối chính là **false positive**: dấu của người khác vô tình che cho người lạ.

**Vì sao không bao giờ có false negative?** Ai đã nằm trong S thì các ô của họ **đã bị đóng dấu và không bao giờ xoá**, nên kiểm tra lại chắc chắn thấy đủ dấu.

**Vì sao còn nhận nhầm?** Danh sách càng dài, tờ giấy càng nhiều dấu, người lạ càng dễ "trúng" đủ k ô. Công thức FP chỉ đo điều đó: (tỉ lệ ô đã có dấu)^k, trong đó tỉ lệ ô có dấu ≈ 1 − e^(−k·m/n). Ví dụ slide: m = 1 tỉ, n = 8 tỉ, k = 1 → 1 − e^(−1/8) = 0.1175.
</details>

![bloom](images/ch07_bloom.png)

Ví dụ slide: 1 tỉ email, 8 tỉ bit, k = 1 → FP = **0.1175**; k = 2 → khoảng **0.049** (OT p.76–78).

## 3. Bài tập có ngữ cảnh

**Bài 1 (Bloom filter).** Ngân hàng có danh sách đen **1 triệu tài khoản lừa đảo**, dùng mảng **8 triệu bit** để chặn chuyển khoản nhanh.
(a) Dùng 1 hàm hash, tỉ lệ chặn nhầm tài khoản sạch là bao nhiêu?
(b) Dùng 3 hàm hash thì sao?
(c) Có khi nào tài khoản lừa đảo lọt qua không?
<details><summary>💡 Lời giải</summary>

m/n = 1/8.
- (a) k = 1: FP = 1 − e^(−1/8) ≈ **0.1175** (11.75%).
- (b) k = 3: FP = (1 − e^(−3/8))³ ≈ **0.0306** (3.06%). Tốt hơn. (k tốt nhất khoảng 6, FP ≈ 2.2%, xem biểu đồ.)
- (c) **Không.** Bloom filter không có false negative. Tài khoản bị chặn nhầm thì kiểm tra lại bằng cơ sở dữ liệu thật. [tự tính, công thức OT p.77]
</details>

**Bài 2 (reservoir).** Camera đếm xe muốn giữ **100 ảnh ngẫu nhiên** trong ngày để kiểm tra chất lượng, nhưng không biết trước có bao nhiêu xe. Cuối ngày có 10.000 xe. Xác suất một xe bất kỳ có ảnh trong mẫu?
<details><summary>💡 Lời giải</summary>

Dùng **reservoir sampling** với s = 100. Mỗi xe có xác suất s/n = 100/10.000 = **1%** (OT p.71).
</details>

**Bài 3 (thiết kế hệ thống).** Ví điện tử cần phát hiện giao dịch bất thường **trong vài giây**, mỗi giao dịch phải được xử lý **đúng 1 lần**. Thiết kế?
<details><summary>💡 Dàn ý</summary>

- **Collection:** app gửi giao dịch.
- **Kafka:** nhận và đệm giao dịch (giờ cao điểm không mất tin).
- **Spark Streaming:** so với mô hình bất thường; kiểm tra nhanh tài khoản đen bằng **Bloom filter**.
- **Exactly once** vì liên quan tiền. Lưu ý slide ghi Kafka chỉ làm được exactly-once qua Streams API (ST p.22).
- In-memory store + dashboard cho nhân viên.
</details>

---

<sub>Ký hiệu nguồn (OT = slide ôn tập của thầy, các chữ khác): xem [README](README.md#ký-hiệu-nguồn). [tự tính] = mình tự tính; [diễn giải] = slide không nói thẳng.</sub>

<details>
<summary>📄 Trích nguyên văn từ slide (để kiểm chứng)</summary>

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

</details>

---

[⬅ CH06 k-means](ch06-clustering.md) · [📚 Mục lục](README.md) · [CH08 PageRank ➡](ch08-pagerank.md)
