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

> [!TIP]
> **Item-item CF trong 4 dòng:** (1) trừ trung bình mỗi món (để bỏ chuyện "người chấm dễ/khó"); (2) tính độ giống (cosine) giữa món cần đoán và các món khác; (3) lấy k món giống nhất mà người đó **đã chấm**; (4) dự đoán = **trung bình có trọng số** (trọng số = độ giống).

### Bài 1 (item-item CF, giống OT p.48)
Ứng dụng học online có 4 khoá và 5 học viên ("–" = chưa đánh giá):

| Khoá \ Học viên | HV1 | HV2 | HV3 | HV4 | HV5 |
|---|---|---|---|---|---|
| Python | 5 | **?** | 4 | 1 | – |
| Data Science | 4 | 5 | – | 2 | 1 |
| Machine Learning | – | 4 | 5 | – | 1 |
| Đồ hoạ | 1 | 1 | – | 5 | 4 |

Đoán điểm HV2 sẽ chấm **Python**, dùng 2 khoá giống Python nhất (độ đo centered cosine).

<details><summary>💡 Lời giải chi tiết</summary>

**Bước 1. Trừ trung bình từng hàng (centering).** Mỗi khoá có trung bình riêng, trừ đi để chỉ còn "cao hơn hay thấp hơn mức quen thuộc của khoá đó". Ô trống để **0**.

- **Python:** điểm đã chấm 5, 4, 1 → trung bình 10/3 = 3,33. → HV1: 1,67; HV2: 0 (trống); HV3: 0,67; HV4: −2,33; HV5: 0 (trống). Vectơ = **[1,67; 0; 0,67; −2,33; 0]**.
- **Data Science:** 4, 5, 2, 1 → trung bình 3. → **[1; 2; 0; −1; −2]**.
- **Machine Learning:** 4, 5, 1 → trung bình 3,33. → **[0; 0,67; 1,67; 0; −2,33]**.
- **Đồ hoạ:** 1, 1, 5, 4 → trung bình 2,75. → **[−1,75; −1,75; 0; 2,25; 1,25]**.

**Bước 2. Cosine giữa Python và từng khoá** = (tích vô hướng) / (độ dài × độ dài).

*Python × Data Science:*
- Tích vô hướng = 1,67·1 + 0·2 + 0,67·0 + (−2,33)(−1) + 0·(−2) = 1,67 + 2,33 = **4,0**.
- Độ dài Python = √(1,67² + 0,67² + 2,33²) = √8,67 = **2,94**. Độ dài Data Science = √(1+4+0+1+4) = √10 = **3,16**.
- cosine = 4 / (2,94 × 3,16) = **0,43**.

*Python × Machine Learning:* tích vô hướng = 0,67 × 1,67 = 1,11; độ dài ML = √(0,44+2,78+5,44) = 2,94. cosine = 1,11 / (2,94 × 2,94) = **0,13**.

*Python × Đồ hoạ:* tích vô hướng = 1,67·(−1,75) + (−2,33)(2,25) = −2,92 − 5,25 = −8,17; độ dài Đồ hoạ = √12,75 = 3,57. cosine = −8,17 / (2,94 × 3,57) = **−0,78**.

**Cosine cao** = hai khoá cùng chiều (ai thích khoá này thường thích khoá kia). **Âm** = ngược chiều.

**Bước 3. Chọn 2 khoá giống Python nhất mà HV2 đã chấm.** HV2 đã chấm Data Science (5), ML (4), Đồ hoạ (1). Giống nhất: Data Science (0,43) và ML (0,13). Đồ hoạ cosine âm nên bị loại (slide chỉ nói lấy k khoá giống nhất, nên khoá âm không được chọn).

**Bước 4. Trung bình có trọng số** (trọng số = cosine):
(0,43 × 5 + 0,13 × 4) / (0,43 + 0,13) = (2,15 + 0,52) / 0,56 ≈ **4,77**.

**Kết luận:** HV2 nhiều khả năng chấm Python khoảng **4,8/5** → **gợi ý Python cho HV2**. Điểm này gần 5 hơn 4 vì khoá giống hơn (Data Science, 0,43) có điểm 5 và được tin nặng hơn khoá kia (ML, 0,13).

**Giá trị cosine ảnh hưởng thế nào?** Nó là **trọng số**: cosine lớn thì khoá đó được tin nhiều. Cosine gần 0 thì khoá đó gần như không ảnh hưởng.

[Số liệu tự đặt, tính bằng Python. Cách làm theo OT p.48.]
</details>

---

### Bài 2 (cold start: món mới)
Shopee vừa mở bán 1 mẫu tai nghe **mới, chưa ai mua**. Dùng CF hay content-based để gợi ý nó?

<details><summary>💡 Lời giải chi tiết</summary>

**Content-based.**

**Vì sao không dùng CF?** CF dựa vào việc **người khác đã chấm gì**. Món chưa ai mua thì cột của nó trong ma trận trống hoàn toàn, không có gì để tính độ giống. Đây là lỗi "first rater": "Cannot recommend an item that has not been previously rated" (OT p.51).

**Vì sao content-based làm được?** Nó dựa vào **đặc điểm của món** (hãng, loại, giá, chống ồn…), không cần ai mua. Ví dụ: khách A thường mua tai nghe Sony tầm 2 triệu có chống ồn → gợi ý tai nghe mới cũng Sony, 2 triệu, có chống ồn. Đúng như "gợi ý được món mới" (OT p.42).

**Khi món có vài người mua rồi?** Chuyển dần sang CF, hoặc trộn cả hai (hybrid). [diễn giải của mình]
</details>

---

### Bài 3 (content-based: dựng hồ sơ người dùng, RS p.19)
Học viên x chấm 5 phim. Mỗi phim có diễn viên A hoặc B. Hãy tính "độ thích" của x với diễn viên A và B.

| Phim | Diễn viên A | Diễn viên B | Điểm chấm |
|---|---|---|---|
| 1 | có | | 3 |
| 2 | | có | 1 |
| 3 | | có | 2 |
| 4 | có | | 5 |
| 5 | | có | 4 |

<details><summary>💡 Lời giải chi tiết</summary>

Đây là ví dụ trong slide (RS p.19).

**Bước 1. Điểm trung bình của x** = (3 + 1 + 2 + 5 + 4)/5 = **3**.

**Bước 2. Chuẩn hoá** (điểm − 3): phim 1: 0; phim 2: −2; phim 3: −1; phim 4: +2; phim 5: +1. Số dương = thích hơn mức trung bình, số âm = kém hơn.

**Bước 3. Điểm của từng diễn viên** = trung bình điểm chuẩn hoá của các phim có diễn viên đó:
- **A** (phim 1 và 4): (0 + 2) / 2 = **1**.
- **B** (phim 2, 3, 5): (−2 − 1 + 1) / 3 = **−2/3 ≈ −0,67**.

**Hồ sơ người dùng x = (A: 1, B: −0,67).** Nghĩa là x **thích phim có diễn viên A** và **kém thích diễn viên B**. Có hồ sơ này, ta gợi ý các phim mới có diễn viên A cho x. [Số liệu theo RS p.19]
</details>

---

### Bài 4 (hoàn chỉnh): cá nhân hoá bài tập cho sinh viên
**Đề:** Trường muốn "mỗi sinh viên được gợi ý bài tập phù hợp với điểm yếu của mình". Đề xuất giải pháp.

<details><summary>💡 Phương án hoàn chỉnh (viết được vào bài thi)</summary>

**① Bài toán là gì?** Mỗi sinh viên (người dùng) cần được đoán "bài tập nào (món) hợp với mình". Dữ liệu là bảng **sinh viên × bài tập** có nhiều ô trống (sinh viên chưa làm hết bài). Đó là bài toán **hệ gợi ý (Recommender, Ch5)**, đúng ví dụ thầy nói.

**② Chọn kỹ thuật và vì sao:**
- **Item-item CF:** bài tập nào mà sinh viên làm tốt/kém giống nhau thì là bài "giống nhau". Chọn item-item vì bài tập ổn định hơn sở thích người ("items are simpler, users have multiple tastes", RS p.33).
- **Content-based** cho sinh viên mới/bài mới: dùng chủ đề, độ khó của bài.

**③ Các bước:**
1. **Dựng ma trận:** hàng = bài tập, cột = sinh viên, giá trị = điểm (hoặc đúng/sai, hoặc thời gian làm bài).
2. **Trừ trung bình từng bài** (centering) để bỏ chuyện "bài này ai cũng điểm cao".
3. **Tính độ giống giữa các bài** bằng cosine (như Bài 1).
4. **Đoán điểm** cho các bài sinh viên chưa làm: trung bình có trọng số của điểm sinh viên đó ở k bài giống nhất đã làm.
5. **Gợi ý:** chọn các bài có **điểm dự đoán thấp** (điểm yếu) nhưng **vừa sức**, hoặc chủ đề mà sinh viên yếu.
6. **Đánh giá:** chạy thử trên dữ liệu điểm đã có, đo bằng **RMSE** (càng thấp càng tốt).

**④ Ví dụ nhỏ:** sinh viên Lan làm tốt "Mảng 1 chiều" (9đ) và kém "Con trỏ" (4đ). Bài "Con trỏ nâng cao" giống "Con trỏ" (cosine cao) nên dự đoán Lan sẽ kém bài này. → **Gợi ý "Con trỏ nâng cao" kèm bài ôn "Con trỏ"** để củng cố điểm yếu.

**⑤ Hạn chế:**
- **Sinh viên mới (cold start):** chưa có điểm. Cho làm bài kiểm tra đầu vào hoặc gợi ý theo nội dung.
- Điểm yếu thật khác với "điểm dự đoán thấp": cần thêm tín hiệu (số lần làm lại, thời gian) để phân biệt "chưa học" với "học mà không hiểu".
- Dữ liệu điểm của học sinh là thông tin cá nhân, cần bảo mật (xem Nghị định 88/2026 trong file 12).

*Bài toán này là mình diễn giải theo ví dụ trong ghi chú thầy; cách làm theo OT p.48.*
</details>

---

### Bài 5 (hoàn chỉnh): gợi ý sản phẩm trên sàn thương mại điện tử
**Đề:** Một sàn thương mại điện tử Việt Nam có 20 triệu người dùng và 5 triệu sản phẩm. Hãy đề xuất hệ thống gợi ý sản phẩm, trong đó xử lý được cả sản phẩm mới.

<details><summary>💡 Phương án hoàn chỉnh</summary>

**① Bài toán:** bảng người dùng × sản phẩm cực thưa (mỗi người chỉ mua vài chục món trong 5 triệu). Cần đoán món nên gợi ý. Đó là **Recommender** (Ch5). Sản phẩm mới chưa ai mua là **cold start**.

**② Kỹ thuật và lý do (hybrid):**
- **Item-item CF** cho sản phẩm đã có lượt mua/đánh giá: hai sản phẩm được cùng nhóm người ưa thích thì "giống nhau", gợi ý theo. Hợp với dữ liệu lớn.
- **Content-based** cho sản phẩm mới: dùng danh mục, hãng, giá, mô tả (Bài 2).
- Khi sản phẩm tích đủ lượt mua thì chuyển dần sang CF.

**③ Luồng:**
1. Lưu lượt xem/mua/đánh giá vào kho lớn.
2. Chạy item-item CF theo lô (ví dụ mỗi đêm) để cập nhật bảng "sản phẩm giống nhau". Với dữ liệu lớn, tìm sản phẩm gần giống có thể dùng LSH (Ch2) để khỏi so từng cặp (slide RS có nêu: "Near-neighbor search in high dimensions (LSH)" cho bước tìm người/món giống nhau, mình chưa ghi số trang).
3. Khi người dùng vào trang: lấy các sản phẩm họ từng xem, tra bảng "giống nhau", gộp, xếp theo điểm dự đoán.
4. Sản phẩm mới: thêm vào danh sách gợi ý theo content-based.

**④ Ví dụ nhỏ:** khách mua tai nghe Sony A. Bảng "giống nhau" cho thấy khách mua A thường mua thêm bao đựng tai nghe B → gợi ý B. Tai nghe JBL mới ra mắt (chưa ai mua): cùng danh mục, cùng tầm giá với A → content-based gợi ý nó cho khách quan tâm Sony.

**⑤ Hạn chế:**
- Hệ thống thiên về **sản phẩm phổ biến** (OT p.51), sản phẩm ngách ít được gợi ý.
- Content-based dễ **gợi ý quanh quẩn** một kiểu (OT p.43), cần chèn một ít sản phẩm khác để người dùng khám phá.
- Cần bảo vệ dữ liệu mua sắm cá nhân.

*Bối cảnh TMĐT Việt Nam: [Vietstock 04/11/2025](https://en.vietstock.vn/2025/11/ai-and-big-data-reshape-vietnam8217s-e-commerce-landscape-38-623861.htm) (xem file 12). Thiết kế là mình tự suy ra.*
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
