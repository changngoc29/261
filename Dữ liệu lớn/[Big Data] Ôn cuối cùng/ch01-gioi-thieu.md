# Ch1 – Big Data là gì?

> [!TIP]
> **Một câu:** Big Data là dữ liệu **quá nhiều, quá nhanh, quá đa dạng** đến mức một máy tính và một database thông thường không xử lý nổi. Muốn lấy được giá trị từ nó thì phải dùng các kĩ thuật mới, mà các chương sau sẽ dạy.

## 1. Hiểu bằng ví dụ đời thường
Hình dung hệ thống camera giao thông TP.HCM: khoảng **2.000 camera** quay suốt ngày đêm ([nguồn](12-ung-dung-viet-nam.md)).
- Mỗi giây sinh ra hàng nghìn khung hình, nên **nhiều**.
- Phải phát hiện vượt đèn đỏ ngay lúc đó, nên **nhanh**.
- Có video, biển số, GPS, thời tiết, nên **đa dạng**.
- Camera mờ, mưa, biển số bẩn, nên dữ liệu **không chắc đúng**.

Đó chính là 4 chữ V.

## 2. Thầy muốn bạn nắm

### 2.1 Mô hình 4V (slide có thêm chữ V thứ 5)
```mermaid
mindmap
  root((Big Data))
    Volume
      Nhiều
      PB, TB mỗi ngày
    Velocity
      Nhanh
      Phải xử lý ngay
    Variety
      Đa dạng
      Bảng, chữ, ảnh, video, đồ thị
    Veracity
      Độ tin cậy
      Dữ liệu bẩn, thiếu, sai
    Value
      Giá trị
      Biến dữ liệu thành lợi ích
```
| Chữ V | Nghĩa dễ hiểu | Ví dụ trong slide |
|---|---|---|
| **Volume** | Khối lượng lớn | CERN LHC sinh 15 PB/năm (C1 p.4) |
| **Velocity** | Tốc độ sinh và xử lý | Theo dõi sức khoẻ: chỉ số bất thường phải phản ứng ngay (C1 p.14) |
| **Variety** | Nhiều kiểu dữ liệu | Bảng, text, XML, đồ thị, mạng xã hội (C1 p.12) |
| **Veracity** | Chất lượng, độ tin cậy | "Data quality" (C1 p.16) |
| **Value** | Giá trị kinh doanh | "Translate data into business advantage" (C1 p.17) |

### 2.2 Vấn đề của Big Data trong smart city và y tế
Slide không có danh sách, thầy dặn tự tìm. Cách nhớ: **lấy 4V làm khung**, mỗi V là một vấn đề.

| | 🏙️ Smart city (giao thông) | 🏥 Y tế |
|---|---|---|
| Volume | Hàng nghìn camera, GPS xe buýt | Hồ sơ sức khoẻ hơn 35 triệu người (VNeID) |
| Velocity | Kẹt xe, tai nạn cần cảnh báo tức thì | Theo dõi bệnh nhân ICU, thiết bị đeo |
| Variety | Video, cảm biến, bản đồ, mạng xã hội | Ảnh X-quang, xét nghiệm, ghi chú bác sĩ |
| Veracity | Camera hỏng, nhận diện sai biển số | Dữ liệu nhập tay sai, mỗi bệnh viện một chuẩn |
| Khác | Quyền riêng tư (theo dõi người dân) | **Bảo mật dữ liệu bệnh nhân**, thiếu liên thông, thiếu khung pháp lý cho AI |

Ví dụ thật ở Việt Nam có link nguồn: [12-ung-dung-viet-nam.md](12-ung-dung-viet-nam.md).

### 2.3 Từ vấn đề tới kĩ thuật: phải biết "kĩ thuật này phục vụ mục tiêu gì"
Thầy đề cao ý này nhất. Ví dụ trong note: **cá nhân hoá học tập là bài toán khuyến nghị (Recommender, Ch5).**
```mermaid
flowchart LR
  A[Mục tiêu thực tế] --> B{Bài toán gốc là gì?}
  B -->|tìm thứ giống nhau| C[Ch2 LSH]
  B -->|gợi ý cho từng người| D[Ch5 Recommender]
  B -->|chia nhóm| E[Ch6 Clustering]
  B -->|dữ liệu chảy liên tục| F[Ch7 Streaming]
  B -->|xếp hạng độ quan trọng| G[Ch8 PageRank]
  B -->|tính toán trên nhiều máy| H[Ch4 MapReduce/Spark]
```
Bảng đầy đủ: [11-bang-bai-toan-ky-thuat.md](11-bang-bai-toan-ky-thuat.md).

## 3. Bài tập có ngữ cảnh

> [!TIP]
> **Làm bài Ch1 theo 3 bước:** (1) tìm trong đề chỗ nào là **V nào** (nhiều? nhanh? đa dạng? không chắc đúng?); (2) nói **bài toán thuộc loại gì**; (3) chọn **kỹ thuật của môn phục vụ mục tiêu** đó. Thầy coi trọng bước 3.

### Bài 1 (4V và đề xuất giải pháp): cảnh báo sớm sốt xuất huyết
Sở Y tế TP.HCM muốn xây hệ thống **cảnh báo sớm sốt xuất huyết**. Dữ liệu gồm: số ca khám mỗi ngày từ hơn 100 bệnh viện, nhiệt độ và lượng mưa theo giờ, bài đăng mạng xã hội có từ "sốt". (a) Chỉ ra 4V. (b) Đề xuất giải pháp hoàn chỉnh.

<details><summary>💡 Lời giải chi tiết</summary>

**(a) 4V** (nhìn từng V và hỏi "đề có chỗ nào nói về cái này?"):

| V | Chỗ nào trong đề | Giải thích |
|---|---|---|
| **Volume** (nhiều) | hơn 100 bệnh viện × nhiều năm + thời tiết theo giờ + mạng xã hội | tổng cộng rất lớn, một máy không chứa nổi |
| **Velocity** (nhanh) | số ca mỗi ngày, thời tiết theo giờ, bài đăng liên tục | dữ liệu đến liên tục, cảnh báo phải ra trong ngày, không chờ cuối tháng |
| **Variety** (đa dạng) | số ca (bảng), nhiệt độ/mưa (chuỗi thời gian), bài đăng (văn bản tự do) | ba kiểu dữ liệu khác nhau |
| **Veracity** (đáng tin?) | mỗi bệnh viện báo cáo một kiểu; bài đăng có thể là tin đồn | dữ liệu bẩn, thiếu, có thể sai |

**(b) Phương án hoàn chỉnh:**

**① Bài toán là gì?** Dữ liệu đến **liên tục**, cần phát hiện **sớm** vùng có nguy cơ tăng ca. Thuộc nhóm **xử lý dòng** (Ch7) kết hợp **phân nhóm** (Ch6).

**② Chọn kỹ thuật và vì sao:**
- **Kafka + Spark Streaming** (Ch7): nhận dữ liệu liên tục từ nhiều nguồn, đệm lại rồi phân tích ngay. Hợp vì đề cần "cảnh báo trong ngày".
- **Phân cụm k-means** (Ch6): gom các quận/huyện có đặc điểm ca bệnh + thời tiết giống nhau để tìm "vùng nguy cơ cao".
- **Lọc tin mạng xã hội:** bài đăng nhiều nhưng nhiễu, cần lọc từ khoá và giảm độ ưu tiên tin trùng lặp (có thể dùng LSH, Ch2).

**③ Luồng xử lý:**
1. Các bệnh viện đẩy số ca mỗi ngày, trạm thời tiết đẩy số liệu mỗi giờ, hệ thống thu bài đăng có từ khoá.
2. **Kafka** gom và đệm (thiếu một nguồn tạm thời cũng không mất dữ liệu).
3. **Spark Streaming** tổng hợp theo quận: số ca 7 ngày gần nhất, nhiệt độ/lượng mưa, số bài đăng có từ "sốt".
4. So với mức bình thường của quận đó. Quận nào vượt ngưỡng thì đánh dấu "nguy cơ cao".
5. Lưu kết quả vào in-memory store để hiển thị nhanh trên bản đồ cho cán bộ y tế; lưu lịch sử vào kho lâu dài để huấn luyện mô hình.
6. Cảnh báo gửi cho trạm y tế quận.

**④ Ví dụ nhỏ (số tự đặt):** quận A bình thường 10 ca/tuần. Tuần này 25 ca, mưa nhiều ngày liên tiếp, số bài đăng "sốt" tăng gấp 3 → hệ thống gắn cờ "nguy cơ cao", gửi cảnh báo để phun khử muỗi sớm.

**⑤ Hạn chế:**
- **Veracity:** mỗi bệnh viện báo một kiểu, cần chuẩn hoá. Bài đăng mạng xã hội có thể là tin đồn, chỉ nên coi là tín hiệu phụ.
- Cảnh báo giả làm mất niềm tin; cần chọn ngưỡng cẩn thận.
- Dữ liệu bệnh nhân nhạy cảm, cần ẩn danh khi tổng hợp theo quận.

*Bài toán là ví dụ mình đặt; phần kỹ thuật gợi ý là diễn giải của mình.*
</details>

---

### Bài 2 (nhận ra loại bài toán): cá nhân hoá bài tập
Trường muốn "mỗi sinh viên được gợi ý bài tập phù hợp với điểm yếu của mình". Đây là bài toán gì? Nêu giải pháp ngắn.

<details><summary>💡 Lời giải chi tiết</summary>

Đây là bài toán **khuyến nghị (Recommender, Ch5)**. Đúng ví dụ thầy nói (ghi chú của Kiên).

**Cách nhận ra:** từ khoá "**gợi ý**", "**cá nhân hoá**". Mỗi sinh viên là một "người dùng", mỗi bài tập là một "món", điểm hoặc thời gian làm bài là "đánh giá".

**Giải pháp ngắn:** dựng bảng sinh viên × bài tập, dùng **item-item CF** để đoán điểm cho các bài chưa làm rồi gợi ý bài vừa sức. Sinh viên mới thì cho làm bài kiểm tra đầu vào hoặc gợi ý theo nội dung. Bản đầy đủ xem [Ch5 Bài 4](ch05-recommender.md).
</details>

---

### Bài 3 (nhận ra loại bài toán): ghép tình huống với kỹ thuật
Mỗi tình huống thuộc chương nào, dùng kỹ thuật gì, vì sao?
(a) Phát hiện hai tin đăng bán xe gần giống nhau trong 10 triệu tin.
(b) Chia 5 triệu khách hàng thành vài nhóm để làm khuyến mãi.
(c) Bệnh viện theo dõi nhịp tim và SpO₂ của bệnh nhân hồi sức mỗi giây, cảnh báo ngay khi bất thường.
(d) Xếp hạng độ ảnh hưởng của các tài khoản mạng xã hội.
(e) Tìm nhóm bạn thân quanh một người dùng cụ thể.

<details><summary>💡 Lời giải chi tiết</summary>

Cách làm: tìm **từ khoá** trong đề.

| Tình huống | Từ khoá | Chương, kỹ thuật | Vì sao |
|---|---|---|---|
| (a) | "gần giống", nhiều tin | **Ch2 LSH** (shingling + MinHash + LSH) | so từng cặp 10 triệu tin không nổi, LSH chỉ so các cặp cùng bucket |
| (b) | "chia nhóm", không có nhãn | **Ch6 k-means** | không biết trước nhóm nào, tự gom điểm gần nhau |
| (c) | "mỗi giây", "cảnh báo ngay" | **Ch7 Kafka + Spark Streaming** | dữ liệu chảy liên tục, cần phản ứng tức thì; chọn at-least-once để không mất cảnh báo |
| (d) | "xếp hạng", "ảnh hưởng" | **Ch8 PageRank** | node được nhiều node quan trọng trỏ tới thì quan trọng |
| (e) | "quanh một người", "nhóm bạn" | **Ch9 PPR + sweep (conductance)** | teleport chỉ về người đó, tìm cụm gần họ |

Bảng tra nhanh đầy đủ ở [file 11](11-bang-bai-toan-ky-thuat.md).
</details>

---

<sub>Ký hiệu nguồn (OT = slide ôn tập của thầy, các chữ khác): xem [README](README.md#ký-hiệu-nguồn). [tự tính] = mình tự tính; [diễn giải] = slide không nói thẳng.</sub>

<details>
<summary>📄 Trích nguyên văn từ slide (để kiểm chứng)</summary>

> Ký hiệu nguồn: **[OT p.N]** = slide tổng hợp của thầy `On tap_Big data_English_2026.pdf`; **[C1]** Ch1_Big Data Intro, **[LSH26]** slide3-lsh-2026, **[DR]** slide11-dimred-BK-v3-0104, **[MR]** Chapter 4_MapReduce, **[Spark]** Chapter 4_Spark, **[RS]** slide5-recsys-full-BK-2026, **[CL]** clustering-BK-2025, **[ST]** Data Streaming_Lecture, **[PR]** PageRank_2021, **[GR]** Graph_2024, **[VIZ]** Big Data Visualization_2024. Nhãn: [TỰ TÍNH] mình tính; [ĐOÁN]/[DIỄN GIẢI] suy ra, slide không nói thẳng.


> **Note của Kiên (lời thầy dặn):** Mô hình 4V's. Liệt kê các vấn đề của dữ liệu lớn trong smart city, rồi y tế. Có thể áp dụng kĩ thuật đã học nhưng phải hiểu hướng giải phục vụ mục tiêu nào. Ví dụ: cá nhân hoá trong học tập → bài toán khuyến nghị (recommender).

- 4V: slide đi lần lượt Volume [C1 p.11], Variety [p.12], Velocity [p.14], Veracity [p.16], rồi Value ("Translate data into business advantage", p.17); p.10 ghi "Some make it 4V's" → học đủ 5 chữ, ghi rõ 4 chữ đầu. [DIỄN GIẢI]
- Velocity ví dụ: "E-Promotions… send promotions right now for store next to you"; "Healthcare monitoring… any abnormal measurements require immediate reaction" [C1 p.14].
- Variety: "Heterogeneous data… Complex data integration problem" [C1 p.12]; "Single Customer View" [p.13].
- Chuỗi giá trị: Generation → Acquisition → Storage → Analysis [C1 p.28–31]. Analysis: "Descriptive analytics, predictive analytics, prescriptive analytics" [p.31].
- Vì sao cần big data tech: "The bottleneck: Processors process data / Hard drives store data / We need to transfer data from the disk to the processor" → "The solution: Transfer the processing power to the data" [C1 p.33–34].
- Ví dụ ứng dụng Kiên ghi (cá nhân hoá học tập → recommender) khớp với tinh thần [OT p.8]. Mẹo làm bài ứng dụng: xem [11-bang-bai-toan-ky-thuat.md](11-bang-bai-toan-ky-thuat.md).

</details>

---

[📚 Mục lục](README.md) · [CH02 LSH ➡](ch02-finding-similar-items-lsh.md)
