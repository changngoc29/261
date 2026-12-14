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

### Bài 1 (Bloom filter: chặn tài khoản lừa đảo)
Ngân hàng có danh sách đen **1 triệu tài khoản lừa đảo**. Để chặn chuyển khoản nhanh, ngân hàng dùng mảng **8 triệu bit**.
(a) Dùng 1 hàm hash, tỉ lệ chặn nhầm tài khoản sạch là bao nhiêu?
(b) Dùng 3 hàm hash thì sao?
(c) Có khi nào tài khoản lừa đảo lọt qua không?

<details><summary>💡 Lời giải chi tiết</summary>

**Ý tưởng:** mảng 8 triệu bit giống tờ giấy 8 triệu ô. Mỗi tài khoản đen được "đóng dấu" vào k ô. Muốn kiểm tra một tài khoản mới: xem cả k ô của nó đã có dấu chưa. Chỉ **cần 1 ô trống** là kết luận **chắc chắn sạch**.

**Đọc số:** m = 1.000.000 (số tài khoản đen), n = 8.000.000 (số bit). Vậy m/n = 1/8. Tức là mỗi tài khoản đen chiếm trung bình 8 bit, rất rộng rãi.

**Công thức** (OT p.77): FP ≈ (1 − e^(−k·m/n))^k. Phần trong ngoặc chính là "tỉ lệ ô đã có dấu".

**(a) k = 1:**
- k·m/n = 1/8 = 0,125. e^(−0,125) ≈ 0,8825.
- FP = 1 − 0,8825 = **0,1175 ≈ 11,75%**. Cứ 100 tài khoản sạch thì chặn nhầm khoảng 12.

**(b) k = 3:**
- k·m/n = 3/8 = 0,375. e^(−0,375) ≈ 0,6873. Tỉ lệ ô có dấu = 1 − 0,6873 = 0,3127.
- Người lạ phải trúng **cả 3 ô** nên FP = 0,3127³ ≈ **0,0306 ≈ 3,06%**. Tốt hơn nhiều vì phải trùng đủ 3 ô mới bị chặn nhầm.

**Nên chọn k bao nhiêu?** Không phải càng nhiều càng tốt: nhiều hàm hash thì mỗi tài khoản đóng nhiều dấu hơn, tờ giấy đầy nhanh hơn. Với m/n = 1/8, thử k = 1, 2, 3, 6 ra FP = 11,75%, 4,89%, 3,06%, 2,16% (mình tính bằng Python). Chỗ tốt nhất khoảng k = 6, vì k tốt nhất = (n/m)·ln2 = 8 × 0,693 ≈ 5,5. [công thức k tối ưu là kiến thức chung của mình, không chắc có trong slide]

**(c) Tài khoản lừa đảo lọt qua?** **Không bao giờ.** Mọi tài khoản đen đã được đóng dấu đủ k ô và dấu không bao giờ xoá, nên kiểm tra lại chắc chắn thấy đủ k dấu. Bloom filter **không có false negative** (OT p.75). Chặn nhầm tài khoản sạch (false positive) thì xử lý bằng cách **tra lại cơ sở dữ liệu thật**: chỉ những ca "nghi ngờ" mới phải tra, nên vẫn nhanh.

**Tiết kiệm bao nhiêu?** 8 triệu bit = 1 triệu byte ≈ **1 MB**, nhét vừa RAM. Lưu nguyên danh sách tài khoản thì tốn nhiều hơn rất nhiều. [tự tính]
</details>

---

### Bài 2 (Reservoir sampling: giữ 100 ảnh ngẫu nhiên)
Camera đếm xe muốn giữ **100 ảnh ngẫu nhiên** trong ngày để kiểm tra chất lượng, nhưng không biết trước sẽ có bao nhiêu xe. Cuối ngày có 10.000 xe. Xác suất một xe bất kỳ có ảnh trong mẫu là bao nhiêu? Cách làm?

<details><summary>💡 Lời giải chi tiết</summary>

**Cách làm (reservoir, s = 100)** (OT p.71):
1. 100 xe đầu tiên: giữ hết ảnh.
2. Xe thứ n (n > 100): bốc thăm, **giữ với xác suất 100/n**. Nếu giữ, **bỏ ngẫu nhiên một ảnh cũ** trong 100 ảnh để nhường chỗ.
3. Hết ngày, 100 ảnh đang giữ là mẫu.

**Đáp án:** mỗi xe có xác suất **s/n = 100/10.000 = 1%** nằm trong mẫu, dù nó đến sớm hay đến muộn.

**Vì sao công bằng? Thử với số nhỏ** (s = 2, dòng a, b, c):
- Sau xe a, b: mẫu = {a, b}.
- Xe c đến, giữ với xác suất 2/3. Nếu giữ, bỏ ngẫu nhiên a hoặc b (mỗi cái 1/2).
- Xác suất **c** có trong mẫu = **2/3**.
- Xác suất **a** còn trong mẫu = 1 − (xác suất c được giữ và a bị bỏ) = 1 − (2/3)(1/2) = **2/3**. Bằng của c ✓. (b tương tự.)

Sớm hay muộn đều 2/3 = s/n. Đó là chỗ "đẹp" của thuật toán: không cần biết trước n, chỉ cần một bộ đếm.

**Tại sao không bốc ngẫu nhiên từng xe với xác suất 1%?** Vì khi chưa biết tổng số xe thì mẫu sẽ không đúng 100 ảnh (ngày đông thì dư, ngày vắng thì thiếu). Reservoir luôn đúng s phần tử.
</details>

---

### Bài 3 (lấy mẫu theo user, không theo dòng)
Ngân hàng có 100 triệu giao dịch mỗi ngày của 5 triệu khách, chỉ đủ chỗ lưu **1%**. Cần tính **trung bình mỗi khách giao dịch bao nhiêu lần/ngày**. Lấy mẫu thế nào để tính đúng?

<details><summary>💡 Lời giải chi tiết</summary>

**Sai (bốc ngẫu nhiên từng giao dịch, giữ 1%):** mỗi khách chỉ còn khoảng 1% giao dịch của họ, nhiều khách mất sạch giao dịch và biến mất khỏi mẫu. Nếu hỏi "mỗi khách giao dịch bao nhiêu lần" thì số liệu méo. Đây là lỗi của slide OT p.68.

**Đúng (hash theo khách, OT p.69–70):**
1. Chọn key là **mã khách hàng** (vì câu hỏi nói về khách).
2. Hash mã khách vào 100 ngăn (0–99).
3. Chỉ giữ khách rơi vào **ngăn 0**, và giữ **toàn bộ** giao dịch của họ.
4. Khoảng 1% khách (≈ 50.000 người) được giữ trọn vẹn. Trung bình số giao dịch của họ ≈ trung bình của cả 5 triệu khách.

**Lợi ích:** không cần nhớ danh sách khách nào được giữ, chỉ cần chạy lại hàm hash là biết. Ví dụ số đầy đủ ở mục 2.4a.
</details>

---

### Bài 4 (thiết kế hoàn chỉnh): ví điện tử phát hiện giao dịch bất thường
**Đề:** Một ví điện tử cần phát hiện giao dịch bất thường **trong vài giây**, mỗi giao dịch phải được xử lý **đúng 1 lần**. Đề xuất giải pháp.

<details><summary>💡 Phương án hoàn chỉnh (viết được vào bài thi)</summary>

**① Bài toán là gì?** Dữ liệu giao dịch gửi về **liên tục** (**Velocity**), số lượng lớn (**Volume**), cần phản ứng trong vài giây. Đó là bài toán **xử lý dòng (streaming)** (Ch7), không chờ gom lô.

**② Chọn kỹ thuật và vì sao:**
- **Kafka (message queue):** giờ cao điểm hàng nghìn giao dịch tới cùng lúc, Kafka xếp hàng chờ để hệ thống phía sau không bị ngộp và không mất tin.
- **Spark Streaming:** đọc từ Kafka và phân tích ngay khi dữ liệu tới.
- **Bloom filter:** kiểm tra nhanh "tài khoản/thiết bị này có trong danh sách đen không" mà không cần tra database từng giao dịch.
- **Exactly-once:** vì là tiền, không được mất (mất giao dịch) và không được lặp (trừ tiền hai lần). Lưu ý slide ghi Kafka chỉ làm được exactly-once qua Streams API (ST p.22).

**③ Luồng xử lý (5 tầng, OT p.63–64):**
1. **Collection:** app ví gửi giao dịch lên server.
2. **Kafka:** nhận và đệm giao dịch, chia theo topic (ví dụ topic "giao-dich").
3. **Spark Streaming:** với mỗi giao dịch: (i) hỏi Bloom filter "có trong danh sách đen?" (ii) so với hành vi quen thuộc của khách (số tiền lớn bất thường, thiết bị lạ) hoặc mô hình bất thường.
4. **In-memory store:** lưu kết quả "nóng" (cảnh báo mới) để truy cập nhanh. Song song lưu **database/HDFS** để giữ lâu dài và kiểm toán.
5. **Data access:** màn hình cho nhân viên chống gian lận và thông báo cho khách.

**④ Ví dụ chạy nhanh:**
- Giao dịch: khách A chuyển 50 triệu, 2h sáng, từ thiết bị lạ.
- Bloom filter: thiết bị không nằm trong danh sách đen (qua bước 1).
- Mô hình: số tiền gấp 20 lần trung bình của A và giờ lạ → điểm bất thường cao → **giữ giao dịch, gửi cảnh báo trong vài giây**, chờ xác nhận.

**⑤ Hạn chế / đánh đổi:**
- **Báo động giả:** Bloom filter có false positive, mô hình có thể nhầm. Giao dịch bị giữ nhầm thì cho khách xác nhận lại, chấp nhận được vì nhẹ hơn mất tiền.
- Exactly-once làm hệ thống phức tạp và chậm hơn at-least-once.
- Dữ liệu tài chính nhạy cảm, cần mã hoá và phân quyền.
</details>

---

### Bài 5 (point-to-point hay pub/sub?)
Chọn mô hình hàng đợi cho từng tình huống và nói vì sao:
(a) 1.000 đơn hàng chờ 5 nhân viên đóng gói, mỗi đơn chỉ 1 người làm.
(b) Giá vàng thay đổi, cần cập nhật cho app, website và bảng điện cùng lúc.
(c) Camera giao thông gửi hình, cần: dashboard hiển thị, module cảnh báo kẹt xe, và module lưu trữ, cả ba cùng cần mọi hình.

<details><summary>💡 Lời giải chi tiết</summary>

**Mẹo chọn:** hỏi "một tin có cần **nhiều** nơi cùng nhận không?". Không cần → point-to-point. Cần → pub/sub (ST p.17).

- **(a) Point-to-point.** Mỗi đơn chỉ nên được **một** người đóng gói. Nếu cả 5 người cùng nhận mỗi đơn thì đóng trùng 5 lần. Giống phiếu gọi món trong bếp: ai rảnh thì lấy, không ai nấu trùng.
- **(b) Pub/sub.** Một tin giá vàng phải đến **cả** app, web, bảng điện. Giống kênh YouTube: đăng một video, ai đăng ký cũng thấy.
- **(c) Pub/sub.** Một hình phải đi tới **ba** module. Đây là lý do Kafka (kiểu pub/sub, ST p.19) hợp với camera: thêm module thứ tư sau này chỉ cần "đăng ký" thêm, không phải sửa nguồn gửi.
</details>

---

### Bài 6 (bài thực tế hoàn chỉnh): cảnh báo kẹt xe từ camera TP.HCM
**Đề:** Một thành phố có gần 2.000 camera giao thông. Hãy đề xuất hệ thống **cảnh báo kẹt xe gần như tức thì**, đồng thời **lưu một phần dữ liệu để kiểm tra chất lượng**.

<details><summary>💡 Phương án hoàn chỉnh</summary>

**① Bài toán:** hình gửi liên tục từ nhiều camera (**Volume + Velocity**), kẹt xe cần cảnh báo ngay, không chờ cuối ngày. Hình mờ khi trời mưa (**Veracity**). Đây là xử lý dòng (Ch7).

**② Kỹ thuật và lý do:**
- **Kafka:** camera gửi dồn dập, Kafka đệm để không mất hình. Dùng kiểu **pub/sub** vì cùng một hình cần cho cảnh báo, dashboard và lưu trữ (Bài 5c).
- **Spark Streaming:** đếm xe qua mỗi camera theo cửa sổ 1 phút, so với mức bình thường.
- **Reservoir sampling:** không lưu nổi mọi hình, mỗi giờ giữ ngẫu nhiên s ảnh để kiểm tra chất lượng (Bài 2).

**③ Luồng:**
1. Camera → gửi hình/số xe lên (collection).
2. Kafka, topic theo khu vực.
3. Spark Streaming: đếm xe mỗi 1 phút mỗi camera; nếu số xe/phút giảm mạnh mà mật độ xe tăng thì đánh dấu "nghi kẹt".
4. In-memory store giữ trạng thái mới nhất của từng tuyến; long term store lưu lịch sử để phân tích sau (MapReduce, Ch4).
5. Dashboard và app hiển thị bản đồ tuyến đỏ/xanh (dùng aggregation theo quận, Ch10).

**④ Ví dụ:** tuyến Nguyễn Huệ thường 30 xe/phút, bỗng còn 5 xe/phút trong khi camera báo mật độ cao trong 3 phút liên tiếp → cảnh báo "kẹt" lên bản đồ và gửi cho điều độ.

**⑤ Hạn chế:** mưa lớn làm camera nhận sai, cần so với cảm biến khác; dự đoán sự cố (như TP.HCM đang thử, Tuổi Trẻ 10/07/2025) cần dữ liệu lịch sử và mô hình, không chỉ đếm; dữ liệu camera ảnh hưởng quyền riêng tư nên phải ẩn danh.

*Bối cảnh TP.HCM lấy từ báo (xem file 12). Thiết kế là mình tự suy ra.*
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
