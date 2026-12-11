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

**Bài 1.** Sở Y tế TP.HCM muốn xây hệ thống cảnh báo sớm sốt xuất huyết. Dữ liệu gồm: số ca khám mỗi ngày từ hơn 100 bệnh viện, nhiệt độ và lượng mưa theo giờ, bài đăng mạng xã hội có từ "sốt". Hãy chỉ ra 4V trong tình huống này.
<details><summary>💡 Gợi ý lời giải</summary>

- **Volume:** dữ liệu từ hơn 100 bệnh viện cộng thời tiết theo giờ cộng mạng xã hội, cộng dồn nhiều năm.
- **Velocity:** số ca và bài đăng đến liên tục, cảnh báo phải ra trong ngày.
- **Variety:** số liệu bảng (ca bệnh), chuỗi thời gian (thời tiết), văn bản tự do (bài đăng).
- **Veracity:** mỗi bệnh viện báo cáo một kiểu; bài đăng có thể là tin đồn.

Kĩ thuật gợi ý: streaming (Ch7) để nhận dữ liệu liên tục, clustering (Ch6) để tìm vùng có nhiều ca. *(Phần gợi ý kĩ thuật là diễn giải của tôi.)*
</details>

**Bài 2.** Trường muốn "mỗi sinh viên được gợi ý bài tập phù hợp với điểm yếu của mình". Đây là bài toán gì?
<details><summary>💡 Lời giải</summary>

Bài toán **khuyến nghị (Recommender, Ch5)**. Người dùng là sinh viên, item là bài tập, "rating" là điểm hoặc thời gian làm bài. Đây đúng là ví dụ thầy nói (note của Kiên).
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
