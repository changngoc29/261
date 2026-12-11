# 📝 Ví dụ và bài tập trong slide (có hình slide gốc)

Mỗi mục: **hình slide gốc** → **cách đọc / lời giải** ngắn. Mục có nhãn [tự giải] là slide không có đáp án, mình tự tính.

> [!NOTE]
> Các trang cuối slide ôn tập (OT p.94–101) **không có bài tập**: p.94–98 là Approximate PPR, p.99 kỹ thuật visualization, p.100 hình thức thi, p.101 tỉ lệ điểm.

**Mục lục:** [Ch2 LSH](#ch2--lsh) · [Ch3 Giảm chiều](#ch3--giảm-chiều) · [Ch4 MapReduce](#ch4--mapreduce) · [Ch5 Recommender](#ch5--recommender) · [Ch7 Streaming](#ch7--streaming) · [Ch8 PageRank](#ch8--pagerank)

---

## Ch2 – LSH

### 1. MinHash (OT p.14)
![OT p.14](images/slides/ot-p14.png)

- Mỗi hoán vị π cho 1 hàng của signature: với mỗi cột, **lấy số thứ tự nhỏ nhất** (theo π) trong các hàng có số 1.
- Bảng xanh: độ giống thật (Col/Col) và độ giống ước lượng từ chữ ký (Sig/Sig): cặp 1–3 là 0.75 vs 0.67, cặp 2–4 là 0.75 vs 1.00. **Gần đúng**, càng nhiều hoán vị càng sát.

### 2. LSH b = 20, r = 5 (OT p.15)
![OT p.15](images/slides/ot-p15.png)

- Công thức 1 − (1 − tʳ)ᵇ. Đọc bảng: giống 80% thì 99.96% thành ứng viên; giống 30% thì chỉ 4.7%. Xem thêm hình chữ S ở [Ch2](ch02-finding-similar-items-lsh.md).

### 3. Bài tập MinHash bằng hàm hash (LSH26 p.37) [tự giải]
![LSH26 p.37](images/slides/lsh-p37.png)

Hàng có số 1: S1 = {2, 5}, S2 = {0, 1}, S3 = {3, 4}, S4 = {0, 2, 4}.

| x | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| h₃ = (2x+1) mod 5 | 1 | 3 | 0 | 2 | 4 | 1 |
| h₄ = (3x+2) mod 5 | 2 | 0 | 3 | 1 | 4 | 2 |

Lấy **min** của h trên các hàng có 1:

| | S1 | S2 | S3 | S4 |
|---|---|---|---|---|
| (a) h₃ | 0 | 1 | 2 | 0 |
| (b) h₄ | 2 | 0 | 1 | 2 |

### 4. LSH chia band (LSH26 p.46) [tự giải]
![LSH26 p.46](images/slides/lsh-p46.png)

b = 3 band, mỗi band r = 2 số; hash band = tổng mod 10.

| | Band 1 | Band 2 | Band 3 |
|---|---|---|---|
| S1 = [1,4 \| 3,2 \| 7,6] | 5 | 5 | 3 |
| S2 = [1,4 \| 3,8 \| 5,6] | **5** | 1 | 1 |
| S3 = [2,9 \| 5,3 \| 4,0] | 1 | 8 | 4 |

- Band 1: S1 và S2 cùng bucket 5 (và band giống hệt (1,4)), nên **(S1, S2) là cặp ứng viên**.
- Band 2, 3: không có hai văn bản nào chung bucket. Lưu ý band 2 của S2 và band 3 của S2 cùng giá trị 1 nhưng là **band khác nhau**, không tính.
- Kết luận: chỉ **(S1, S2)** tương tự.

### 5. LSH cho Euclid (LSH26 p.84)
![LSH26 p.84](images/slides/lsh-p84.png)

Slide **không cho độ rộng bucket w** nên mình không giải chắc chắn được. Dạng hàm thường gặp: h(v) = ⌊(a·v + b)/w⌋ [diễn giải]. Nếu thầy cho w thì thay vào là ra.

### 6. Shingling + MinHash + LSH (LSH26 p.87) [tự giải]
![LSH26 p.87](images/slides/lsh-p87.png)

- 2-shingle: D1 = "abcdab" → {ab, bc, cd, da}; D2 = "abceab" → {ab, bc, ce, ea}. Jaccard thật = 2/6 = **0.33**.
- Signature (min của h trên các shingle của mỗi văn bản):

| | h₁ = (2x+1) mod 10 | h₂ = (3x+2) mod 10 | h₃ = (5x+4) mod 10 |
|---|---|---|---|
| D1 | 1 | 5 | 9 |
| D2 | 1 | 1 | 9 |

- b = 3, r = 1: mỗi band 1 số, trùng ít nhất 1 band là ứng viên. Trùng ở band 1 và 3, nên **D1, D2 là cặp ứng viên**.
- Để ý: h₃ cho **mọi** shingle cùng ra 9 (vì giá trị hash đều lẻ), nên band 3 trùng là "trùng giả". Đây là ví dụ **false positive**: Jaccard thật chỉ 0.33 mà vẫn thành ứng viên.

---

## Ch3 – Giảm chiều

### 7. PCA tính tay (DR p.19)
![DR p.19](images/slides/dr-p19.png)

- Giải det(M − λI) = 0 → λ = 7 và 2. Vector riêng của λ = 7 là (1, 2)/√5: đó là **PC1** (λ lớn nhất).

### 8. Tính MᵀM rồi tìm vector riêng (DR p.21)
![DR p.21](images/slides/dr-p21.png)

- A = MᵀM = [[30, 28], [28, 30]] → λ = 58 và 2. e₁ = (1, 1)/√2. **ME₁** là dữ liệu sau khi chiếu lên trục mới.

### 9. Chọn hàng cho CUR (OT p.26)
![OT p.26](images/slides/ot-p26.png)

- "Độ quan trọng" = tổng bình phương phần tử: [3,4,5] → 9 + 16 + 25 = **50**; [3,0,1] → 9 + 0 + 1 = **10**. Hàng đầu được chọn **gấp 5 lần**.

---

## Ch4 – MapReduce

### 10. WordCount (OT p.34)
![OT p.34](images/slides/ot-p34.png)

### 11. Bạn chung (OT p.36–37) ⭐ chắc chắn có dạng này
![OT p.36](images/slides/ot-p36.png)
![OT p.37](images/slides/ot-p37.png)

- Map: với mỗi người X và mỗi bạn Y, phát ra ((X, Y) đã sắp thứ tự, danh sách bạn của X).
- Reduce: mỗi cặp nhận 2 danh sách → **lấy giao**. Ví dụ (A,B) nhận {B,C,D} và {A,C,D} → **{C, D}**. Giải thích từng bước ở [Ch4](ch04-mapreduce-spark.md).

### 12. Nhiệt độ lớn nhất mỗi năm (MR p.60–62)
![MR p.60](images/slides/mr-p60.png)
![MR p.61](images/slides/mr-p61.png)
![MR p.62](images/slides/mr-p62.png)

- Map: (năm, nhiệt độ). Reduce: lấy max. Max có tính phân phối nên **combiner = reducer** được.

### 13. Nhiệt độ trung bình: bẫy combiner (MR p.63–68)
![MR p.63](images/slides/mr-p63.png)
![MR p.64](images/slides/mr-p64.png)
![MR p.65](images/slides/mr-p65.png)
![MR p.66](images/slides/mr-p66.png)
![MR p.67](images/slides/mr-p67.png)
![MR p.68](images/slides/mr-p68.png)

- Dùng lại reducer làm combiner: 2007 ra **87.5**, đáp án đúng là **90** (p.65–66).
- Sửa: combiner gửi **(tổng, số lượng)**: (2007, <190, 2>) và (2007, <80, 1>) → Reduce: 270/3 = **90** (p.66–68).

---

## Ch5 – Recommender

### 14. Item-item CF, |N| = 2 (OT p.48)
![OT p.48](images/slides/ot-p48.png)

- Dự đoán user 5 chấm phim 1: lấy 2 phim giống phim 1 nhất mà user 5 đã chấm: phim 3 (sim 0.41, chấm 2) và phim 6 (sim 0.59, chấm 3).
- r₁,₅ = (0.41·2 + 0.59·3)/(0.41 + 0.59) = **2.6**.

### 15. Content-based: hồ sơ người dùng (RS p.18–20)
![RS p.18](images/slides/rs-p18.png)
![RS p.19](images/slides/rs-p19.png)
![RS p.20](images/slides/rs-p20.png)

- p.18: dữ liệu 0/1 → hồ sơ = **trung bình** các item (3/5 phim có diễn viên A → 0.6).
- p.19: có điểm → **trừ trung bình** (3) rồi lấy trung bình theo từng diễn viên: A = (0 + 2)/2 = 1, B = (−2 − 1 + 1)/3 = −2/3.
- p.20: trung bình có trọng số theo điểm, nhưng slide chỉ dùng item 1 và 2 (chia 7 = 3 + 4), bỏ item 3 (điểm 1). Slide không ghi lý do; mình đoán là chỉ lấy item được chấm cao [đoán].

### 16. Bài tập máy tính (RS p.23)
![RS p.23](images/slides/rs-p23.png)

Slide **không có đáp án**. Mình chưa giải vì đề chưa rõ có cần chuẩn hoá đặc trưng không (dung lượng đĩa hàng trăm, tốc độ CPU chỉ 2–3, không chuẩn hoá thì đĩa áp đảo cosine). Muốn mình giải theo cách nào thì báo.

---

## Ch7 – Streaming

### 17. Lấy mẫu ngây thơ bị sai (OT p.68)
![OT p.68](images/slides/ot-p68.png)

- Dòng cuối slide bị cắt. Tự ghép từ các số trên slide: mẫu có x/10 truy vấn đơn, d/100 cặp trùng còn nguyên, 18d/100 truy vấn trùng chỉ còn 1 lần.
- Đáp án theo mẫu = (d/100) / (x/10 + d/100 + 18d/100) = **d / (10x + 19d)**, khác đáp án đúng d/(x + d) [tự tính]. Vì vậy phải lấy mẫu **theo user** (OT p.69).

### 18. Bloom filter (OT p.76–78)
![OT p.76](images/slides/ot-p76.png)
![OT p.77](images/slides/ot-p77.png)
![OT p.78](images/slides/ot-p78.png)

- 1 tỉ email, 8 tỉ bit, k = 1: FP = 1 − e^(−1/8) = **0.1175**.
- k = 2: FP = (1 − e^(−1/4))². Slide ghi **0.0493**, mình bấm máy ra **0.0489** [tự tính], lệch nhỏ chắc do làm tròn.

---

## Ch8 – PageRank

### 19. Flow model (OT p.81)
![OT p.81](images/slides/ot-p81.png)

- Mỗi trang chia đều điểm của mình cho các link ra: rⱼ = Σ rᵢ/dᵢ. Hình chỉ minh hoạ phép chia, không phải bài tính.

### 20. Teleport β = 0.8 (PR p.42)
![PR p.42](images/slides/pr-p42.png)

- A = 0.8·M + 0.2·[1/3]. Lặp từ [1/3, 1/3, 1/3], hội tụ về **7/33, 5/33, 21/33**.
- ⚠️ Cột vòng 2 slide ghi y = 0.24, mình tính ra **0.28** (0.8·(½·0.33 + ½·0.20) + 0.2/3 = 0.28) [tự tính]. Kết quả cuối 7/33 vẫn đúng.

---

[📚 Mục lục](README.md)
