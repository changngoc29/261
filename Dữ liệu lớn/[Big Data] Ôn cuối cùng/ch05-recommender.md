# Ch5 – Hệ gợi ý (Recommender Systems)

> [!TIP]
> **Một câu:** Có bảng **người dùng × sản phẩm** nhưng hầu hết ô trống (chưa ai đánh giá). Hệ gợi ý **đoán các ô trống**, rồi gợi ý những món được đoán điểm cao.
>
> Thầy nói chương này **quan trọng** (dạy nhanh). Gặp đề "cá nhân hoá" (học tập, mua sắm, phim, nhạc) thì nghĩ ngay tới chương này.

## 1. Hiểu bằng ví dụ đời thường
- Bạn thích phim hành động của Thành Long, nên gợi ý **phim hành động khác** → **content-based** (dựa vào đặc điểm món đồ).
- Bạn và anh đồng nghiệp xem phim giống nhau, anh ấy vừa khen một phim bạn chưa xem → gợi ý phim đó → **collaborative filtering** (dựa vào người giống mình).

Bài toán gốc: ma trận tiện ích **thưa**, người mới/món mới chưa có dữ liệu (**cold start**) (OT p.40; RS p.12).

## 2. Thầy muốn bạn nắm

### 2.1 Ba hướng chính
```mermaid
flowchart TD
  RS[Hệ gợi ý] --> CB["Content-based<br/>món giống món bạn đã thích"]
  RS --> CF["Collaborative filtering<br/>người giống bạn thích gì"]
  RS --> LF["Latent factor (SVD/ALS)<br/>tìm 'thể loại ngầm'"]
  CF --> UU[User-user]
  CF --> II["Item-item<br/>(thường tốt hơn)"]
```
Item-item thường tốt hơn user-user vì "Items are simpler, users have multiple tastes" (RS p.33).

### 2.2 Mạnh/yếu: câu hỏi chọn phương pháp hay ra
| | Content-based | Collaborative filtering |
|---|---|---|
| ✅ | không cần dữ liệu người khác; gợi ý được **món mới**; **giải thích được** (OT p.42) | **mọi loại món** đều dùng được, không cần chọn đặc trưng (OT p.51) |
| ❌ | khó lấy đặc trưng (ảnh, nhạc); **người dùng mới**; **gợi ý quanh quẩn** một kiểu (overspecialization) (OT p.43) | **cold start** cần đủ user; **thưa**; **first rater** (món chưa ai chấm thì không gợi ý được); **thiên về món phổ biến** (OT p.51) |

> [!NOTE]
> Thực tế người ta **trộn** (hybrid): món mới dùng content-based, khi đã có đủ đánh giá thì chuyển sang CF [diễn giải, slide không ghi thẳng câu này].

### 2.3 Đo chất lượng bằng RMSE (càng thấp càng tốt)
![Netflix RMSE](images/ch05_netflix_rmse.png)

Kết quả Netflix Prize trên slide: từ trung bình toàn cục 1.1296 xuống "Latent factors+Biases: 0.89", mốc Grand Prize 0.8563 (RS p.75).

## 3. Bài tập có ngữ cảnh

**Bài 1 (item-item CF, giống OT p.48).** Ứng dụng học online có 4 khoá và 5 học viên (0 = chưa đánh giá):

| Khoá \ Học viên | HV1 | HV2 | HV3 | HV4 | HV5 |
|---|---|---|---|---|---|
| Python | 5 | **?** | 4 | 1 | – |
| Data Science | 4 | 5 | – | 2 | 1 |
| Machine Learning | – | 4 | 5 | – | 1 |
| Đồ hoạ | 1 | 1 | – | 5 | 4 |

Đoán điểm HV2 cho **Python**, dùng 2 khoá giống Python nhất (độ đo centered cosine).
<details><summary>💡 Lời giải</summary>

1. **Trừ trung bình mỗi hàng** (centered): Python trung bình 3.33 → [1.67, 0, 0.67, −2.33, 0]. Làm tương tự các hàng khác.
2. **Cosine giữa Python và từng khoá:** Data Science **0.43**, Machine Learning **0.13**, Đồ hoạ **−0.78** (âm, ngược gu).
3. **Lấy 2 khoá giống nhất** mà HV2 đã chấm: Data Science (HV2 chấm 5), ML (HV2 chấm 4).
4. **Trung bình có trọng số:** (0.43 × 5 + 0.13 × 4) / (0.43 + 0.13) ≈ **4.77**.

→ Gợi ý Python cho HV2. [Số liệu tự đặt, tự tính; cách làm theo OT p.48.]
</details>

**Bài 2 (cold start).** Shopee vừa mở bán 1 mẫu tai nghe **mới, chưa ai mua**. Dùng CF hay content-based để gợi ý nó?
<details><summary>💡 Lời giải</summary>

**Content-based.** CF bị "first rater": "Cannot recommend an item that has not been previously rated" (OT p.51). Content-based dựa vào đặc điểm (hãng, loại, giá) nên gợi ý được món mới (OT p.42).
</details>

**Bài 3 (ứng dụng, nối Ch1).** Trường muốn **cá nhân hoá bài tập** cho từng sinh viên. Đề xuất?
<details><summary>💡 Dàn ý</summary>

- Ma trận **sinh viên × bài tập** (điểm hoặc đúng/sai).
- Item-item CF: bài tập giống nhau thì sinh viên làm tốt/kém giống nhau, từ đó gợi ý bài vừa sức.
- Sinh viên mới (cold start): cho làm bài kiểm tra đầu vào, hoặc gợi ý theo nội dung (chủ đề, độ khó).
- Đo bằng RMSE trên dữ liệu điểm đã có.
</details>

---

<sub>Ký hiệu nguồn (OT = slide ôn tập của thầy, các chữ khác): xem [README](README.md#ký-hiệu-nguồn). [tự tính] = mình tự tính; [diễn giải] = slide không nói thẳng.</sub>

<details>
<summary>📄 Trích nguyên văn từ slide (để kiểm chứng)</summary>

> Ký hiệu nguồn: **[OT p.N]** = slide tổng hợp của thầy `On tap_Big data_English_2026.pdf`; **[C1]** Ch1_Big Data Intro, **[LSH26]** slide3-lsh-2026, **[DR]** slide11-dimred-BK-v3-0104, **[MR]** Chapter 4_MapReduce, **[Spark]** Chapter 4_Spark, **[RS]** slide5-recsys-full-BK-2026, **[CL]** clustering-BK-2025, **[ST]** Data Streaming_Lecture, **[PR]** PageRank_2021, **[GR]** Graph_2024, **[VIZ]** Big Data Visualization_2024. Nhãn: [TỰ TÍNH] mình tính; [ĐOÁN]/[DIỄN GIẢI] suy ra, slide không nói thẳng.


> **Note của Kiên (lời thầy dặn):** Quan trọng nhưng thầy lướt hơi nhanh.

- Mô hình: X khách, S món, u: X×S→R, ma trận utility thưa [OT p.38].
- 3 hướng: "1. Content-based 2. Collaborative 3. Latent factor based" [OT p.40].
- Content-based: gợi ý món giống món user đã thích [OT p.41]. Ưu: không cần dữ liệu user khác, không cold-start/sparsity, gợi ý được món mới/ít người biết, giải thích được [OT p.42]. Nhược: tìm feature khó, user mới, **overspecialization** [OT p.43].
- Collaborative: tìm tập N user tương tự x rồi suy ra rating của x [OT p.44]. "Item-item often works better than user-user. Why? Items are simpler, users have multiple tastes" [RS p.33]. Nhược: Cold start, Sparsity, First rater, Popularity bias [OT p.51].
- Hybrid: thêm content-based để giải quyết món mới; demographic cho user mới [RS p.35].
- Latent factor: rating ≈ qᵢ·pₓ, tối thiểu SSE + regularization; r = μ + bₓ + bᵢ + qᵢ·pₓ [RS p.65, 67, 72]. Netflix Prize [RS p.39].
- Ứng dụng: cá nhân hoá học tập, gợi ý sản phẩm/phim (Amazon, Netflix: RS p.2–3, 39).

</details>

---

[⬅ CH04 MapReduce](ch04-mapreduce-spark.md) · [📚 Mục lục](README.md) · [CH06 k-means ➡](ch06-clustering.md)
