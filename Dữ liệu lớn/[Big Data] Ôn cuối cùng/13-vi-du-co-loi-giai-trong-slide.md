# 📝 Ví dụ và bài tập trong slide của thầy (có hình slide gốc, lời giải từng bước)

Mỗi mục: **hình slide gốc** → **lời giải từng bước** (kèm giải thích vì sao). Mục có nhãn [tự giải] là slide không có đáp án, mình tự tính và đã kiểm tra bằng Python.

> [!NOTE]
> Các trang cuối slide ôn tập (OT p.94–101) **không có bài tập**: p.94–98 là Approximate PPR, p.99 kỹ thuật visualization, p.100 hình thức thi, p.101 tỉ lệ điểm.

**Mục lục:** [Ch2 LSH](#ch2--lsh) · [Ch3 Giảm chiều](#ch3--giảm-chiều) · [Ch4 MapReduce](#ch4--mapreduce) · [Ch5 Recommender](#ch5--recommender) · [Ch7 Streaming](#ch7--streaming) · [Ch8 PageRank](#ch8--pagerank)

---

## Ch2 – LSH

### 1. MinHash bằng hoán vị (OT p.14)
![OT p.14](images/slides/ot-p14.png)

**Hình nói gì?** Có 4 tài liệu (4 cột), 7 shingle (7 hàng). Ô = 1 nghĩa là tài liệu có shingle đó. Ba cột màu bên trái là 3 **hoán vị** (3 cách đánh số lại thứ tự 7 hàng). Từ đó ra bảng **chữ ký** (Signature matrix) 3 hàng × 4 cột.

**Cách tính một ô của chữ ký** (làm với hoán vị 1, cột xanh ngọc: các hàng 1→7 được đánh số 2, 3, 7, 6, 1, 5, 4):
1. Xét một tài liệu, ví dụ **tài liệu 1** (cột 1 của ma trận vào: 1, 1, 0, 0, 0, 1, 1). Các hàng có số 1 là hàng **1, 2, 6, 7**.
2. Xem số thứ tự của các hàng đó theo hoán vị 1: hàng 1 → 2, hàng 2 → 3, hàng 6 → 5, hàng 7 → 4. Tức là 2, 3, 5, 4.
3. **Lấy số nhỏ nhất = 2.** Đó là ô (hoán vị 1, tài liệu 1) của chữ ký, đúng với hình (2).

Làm tương tự **tài liệu 2** (có số 1 ở hàng 3, 4, 5): số thứ tự 7, 6, 1 → nhỏ nhất **1** ✓. **Tài liệu 3** (hàng 1, 6, 7): 2, 5, 4 → **2** ✓. **Tài liệu 4** (hàng 2, 3, 4, 5): 3, 7, 6, 1 → **1** ✓. Hàng 1 của chữ ký = (2, 1, 2, 1) ✓. Hai hoán vị kia làm tương tự ra (2, 1, 4, 1) và (1, 2, 1, 2).

**Bảng xanh cuối: độ giống thật và ước lượng.**
- **Col/Col** = độ giống thật (Jaccard trên các shingle). Tài liệu 1 có shingle ở hàng {1,2,6,7}, tài liệu 3 có {1,6,7}: giao 3, hợp 4 → 3/4 = **0,75** ✓.
- **Sig/Sig** = ước lượng từ chữ ký = tỉ lệ vị trí trùng. Cột 1 của chữ ký = (2,2,1), cột 3 = (2,4,1): trùng 2 trên 3 → 2/3 = **0,67**. Gần với 0,75.
- Cặp 2–4: thật 3/4 = 0,75; chữ ký (1,1,2) và (1,1,2) trùng 3/3 = **1,00**. Ước lượng lệch lên một chút.
- Cặp 1–2 và 3–4 không có shingle chung nên cả hai đều 0.

**Rút ra:** ước lượng chỉ **gần đúng**. Dùng nhiều hoán vị (chữ ký dài) hơn thì sát hơn. Chữ ký 3 số ở đây quá ngắn nên lệch.

### 2. LSH b = 20, r = 5 (OT p.15)
![OT p.15](images/slides/ot-p15.png)

**Công thức:** xác suất hai tài liệu có độ giống t thành **ứng viên** = 1 − (1 − tʳ)ᵇ. Với b = 20 band, r = 5 hàng/band:
- t = 0,8: tʳ = 0,8⁵ = 0,328 → 1 − 0,328 = 0,672 → 0,672²⁰ ≈ 0,00036 → P = **0,9996** (99,96%).
- t = 0,3: 0,3⁵ = 0,00243 → (1 − 0,00243)²⁰ ≈ 0,953 → P ≈ **0,047** (4,7%).

**Đọc:** cặp giống 80% gần như chắc chắn được bắt (chỉ 1/3000 bị sót). Cặp chỉ giống 30% thì chỉ 4,7% bị đưa nhầm. Hình chữ S và bài đầy đủ ở [Ch2](ch02-finding-similar-items-lsh.md) (Bài 3, Bài 4).

### 3. MinHash bằng hàm hash (LSH26 p.37) [tự giải]
![LSH26 p.37](images/slides/lsh-p37.png)

**Đề:** cho bảng 6 phần tử (hàng 0–5) × 4 tập S₁–S₄. Thêm vào chữ ký của mỗi tập giá trị của hai hàm hash (a) h₃(x) = (2x+1) mod 5 và (b) h₄(x) = (3x+2) mod 5.

**Bước 1. Đọc tập nào có phần tử nào** (hàng có số 1):
- S₁ = {2, 5}, S₂ = {0, 1}, S₃ = {3, 4}, S₄ = {0, 2, 4}.

**Bước 2. Tính h₃ và h₄ cho từng x = 0…5** (mod 5 là lấy số dư khi chia cho 5):

| x | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| h₃ = (2x+1) mod 5 | 1 | 3 | 5 mod 5 = 0 | 7 mod 5 = 2 | 9 mod 5 = 4 | 11 mod 5 = 1 |
| h₄ = (3x+2) mod 5 | 2 | 5 mod 5 = 0 | 8 mod 5 = 3 | 11 mod 5 = 1 | 14 mod 5 = 4 | 17 mod 5 = 2 |

**Bước 3. Với mỗi tập, lấy MIN của h trên các phần tử thuộc tập đó:**
- **(a) h₃:** S₁ = {2, 5} → h₃ = 0, 1 → min **0**. S₂ = {0, 1} → 1, 3 → **1**. S₃ = {3, 4} → 2, 4 → **2**. S₄ = {0, 2, 4} → 1, 0, 4 → **0**.
- **(b) h₄:** S₁ → 3, 2 → **2**. S₂ → 2, 0 → **0**. S₃ → 1, 4 → **1**. S₄ → 2, 3, 4 → **2**.

| | S₁ | S₂ | S₃ | S₄ |
|---|---|---|---|---|
| (a) h₃ | 0 | 1 | 2 | 0 |
| (b) h₄ | 2 | 0 | 1 | 2 |

**Nhận xét:** S₁ và S₄ trùng ở cả h₃ (0 = 0) và h₄ (2 = 2). Thật vậy S₁ ∩ S₄ = {2}, Jaccard = 1/4 = 0,25 là mức giống đáng kể. [tự giải]

### 4. LSH chia band (LSH26 p.46) [tự giải]
![LSH26 p.46](images/slides/lsh-p46.png)

**Đề (theo cách hiểu của mình):** 3 văn bản có chữ ký 6 số. Chia **b = 3 band**, mỗi band **r = 2** số. Hash mỗi band = **tổng 2 số rồi lấy mod 10**. Văn bản nào **chung bucket ở ít nhất 1 band** thì là ứng viên.

**Bước 1. Cắt chữ ký thành band** (2 số mỗi band, cùng vị trí giữa các văn bản):
- S₁ = [1,4 | 3,2 | 7,6]; S₂ = [1,4 | 3,8 | 5,6]; S₃ = [2,9 | 5,3 | 4,0].

**Bước 2. Hash từng band** (tổng mod 10):

| | Band 1 | Band 2 | Band 3 |
|---|---|---|---|
| S₁ | 1+4 = 5 | 3+2 = 5 | 7+6 = 13 → **3** |
| S₂ | 1+4 = **5** | 3+8 = 11 → **1** | 5+6 = 11 → **1** |
| S₃ | 2+9 = 11 → **1** | 5+3 = **8** | 4+0 = **4** |

**Bước 3. So band cùng vị trí giữa các văn bản.**
- **Band 1:** S₁ = 5, S₂ = 5 → **chung bucket**. S₃ = 1 khác.
- **Band 2:** S₁ = 5, S₂ = 1, S₃ = 8 → không ai chung.
- **Band 3:** S₁ = 3, S₂ = 1, S₃ = 4 → không ai chung.

**Cạm bẫy:** S₂ ở band 2 và band 3 đều ra 1, S₃ ở band 1 cũng ra 1. Nhưng chỉ so **cùng band** với nhau; band khác nhau thì dù giá trị bằng nhau cũng **không tính** là trùng.

**Kết luận:** chỉ **(S₁, S₂)** là cặp ứng viên (band 1 trùng, và band 1 của hai văn bản đều là (1,4) giống hệt). S₃ không giống ai. Bước cuối sẽ so chi tiết S₁ với S₂.

### 5. LSH cho khoảng cách Euclid (LSH26 p.84) [tự giải, có giả định]
![LSH26 p.84](images/slides/lsh-p84.png)

**Đề:** 3 vector v₁ = [2,3], v₂ = [3,4], v₃ = [8,1], khoảng cách Euclid. Ba hàm hash: hash 1: a₁ = [0,5; −0,2], b₁ = 1; hash 2: a₂ = [−0,3; 0,7], b₂ = 0,5; hash 3: a₃ = [0,8; 0,1], b₃ = 1,2. **Tính ma trận chữ ký.**

**Vấn đề:** slide **không cho độ rộng bucket w**. Dạng hàm thường gặp: h(v) = ⌊(a·v + b) / w⌋ [diễn giải của mình]. **Mình giả định w = 1** (ra số nguyên bằng cách lấy phần nguyên). Thầy cho w khác thì chia theo w rồi lấy phần nguyên, làm cùng cách.

**Bước 1. Tính a·v + b** (a·v = tích vô hướng):

*Hash 1* (a = [0,5; −0,2], b = 1):
- v₁: 0,5·2 + (−0,2)·3 + 1 = 1 − 0,6 + 1 = **1,4**
- v₂: 0,5·3 − 0,2·4 + 1 = 1,5 − 0,8 + 1 = **1,7**
- v₃: 0,5·8 − 0,2·1 + 1 = 4 − 0,2 + 1 = **4,8**

*Hash 2* (a = [−0,3; 0,7], b = 0,5):
- v₁: −0,6 + 2,1 + 0,5 = **2,0**
- v₂: −0,9 + 2,8 + 0,5 = **2,4**
- v₃: −2,4 + 0,7 + 0,5 = **−1,2**

*Hash 3* (a = [0,8; 0,1], b = 1,2):
- v₁: 1,6 + 0,3 + 1,2 = **3,1**
- v₂: 2,4 + 0,4 + 1,2 = **4,0**
- v₃: 6,4 + 0,1 + 1,2 = **7,7**

**Bước 2. Lấy phần nguyên (w = 1):**

| | v₁ | v₂ | v₃ |
|---|---|---|---|
| hash 1 | 1 | 1 | 4 |
| hash 2 | 2 | 2 | −2 |
| hash 3 | 3 | 4 | 7 |

(−1,2 lấy phần nguyên thấp về phía −∞ là −2.)

**Đọc kết quả:** v₁ và v₂ **trùng ở hash 1 và hash 2**, v₃ khác hẳn. Đúng trực giác: v₁ và v₂ gần nhau (khoảng cách √2 ≈ 1,41), v₃ xa (khoảng cách tới v₁ là √40 ≈ 6,3). Đó chính là tính chất LSH: gần nhau thì chữ ký giống nhau. Nếu chia band thì v₁, v₂ sẽ thành cặp ứng viên.

### 6. Shingling + MinHash + LSH (LSH26 p.87) [tự giải]
![LSH26 p.87](images/slides/lsh-p87.png)

**Đề:** D₁ = "abcdab", D₂ = "abceab". Bảng hash của shingle: ab = 101, bc = 205, cd = 309, da = 401, ce = 503, ea = 607. Ba hàm hash h₁ = (2x+1) mod 10, h₂ = (3x+2) mod 10, h₃ = (5x+4) mod 10. Dùng LSH với b = 3, r = 1 để kiểm tra D₁ có giống D₂ không.

**Bước 1. Cắt shingle (2 chữ liên tiếp):**
- D₁ = "abcdab" → ab, bc, cd, da, ab → tập {ab, bc, cd, da}.
- D₂ = "abceab" → ab, bc, ce, ea, ab → tập {ab, bc, ce, ea}.
- Chung: {ab, bc} = 2. Hợp: 6 shingle. **Jaccard thật = 2/6 ≈ 0,33.**

**Bước 2. Tính hash của từng shingle** (x = giá trị hash cho trong bảng):

| Shingle (x) | h₁ = (2x+1) mod 10 | h₂ = (3x+2) mod 10 | h₃ = (5x+4) mod 10 |
|---|---|---|---|
| ab (101) | 203 → 3 | 305 → 5 | 509 → 9 |
| bc (205) | 411 → 1 | 617 → 7 | 1029 → 9 |
| cd (309) | 619 → 9 | 929 → 9 | 1549 → 9 |
| da (401) | 803 → 3 | 1205 → 5 | 2009 → 9 |
| ce (503) | 1007 → 7 | 1511 → 1 | 2519 → 9 |
| ea (607) | 1215 → 5 | 1823 → 3 | 3039 → 9 |

**Bước 3. Chữ ký = MIN của mỗi hàm trên các shingle của tài liệu:**
- D₁ (ab, bc, cd, da): h₁ = min(3, 1, 9, 3) = **1**; h₂ = min(5, 7, 9, 5) = **5**; h₃ = **9**.
- D₂ (ab, bc, ce, ea): h₁ = min(3, 1, 7, 5) = **1**; h₂ = min(5, 7, 1, 3) = **1**; h₃ = **9**.

| | h₁ | h₂ | h₃ |
|---|---|---|---|
| D₁ | 1 | 5 | 9 |
| D₂ | 1 | 1 | 9 |

**Bước 4. LSH với b = 3, r = 1:** mỗi band chỉ có **1 số**, trùng ít nhất 1 band là ứng viên.
- Band 1 (h₁): 1 = 1 → **trùng**.
- Band 2 (h₂): 5 ≠ 1 → khác.
- Band 3 (h₃): 9 = 9 → **trùng**.

→ **D₁ và D₂ là cặp ứng viên** (có band trùng).

**Nhận xét hay:** band 3 (h₃) trùng là **trùng giả**. h₃ = (5x+4) mod 10 cho **mọi** shingle cùng ra 9 (vì x lẻ nên 5x tận cùng 5, cộng 4 ra 9), nên hàm này không phân biệt được gì. Jaccard thật chỉ 0,33 mà vẫn thành ứng viên: đây là một ví dụ **false positive**. Vì vậy sau LSH luôn phải **so chi tiết** các ứng viên.

---

## Ch3 – Giảm chiều

### 7. PCA tính tay (DR p.19)
![DR p.19](images/slides/dr-p19.png)

**Đề:** M = [[3, 2], [2, 6]]. Tìm eigenvalue và eigenvector.

**Bước 1. Phương trình đặc trưng** det(M − λI) = 0: M − λI = [[3−λ, 2], [2, 6−λ]].
det = (3−λ)(6−λ) − 2·2 = 18 − 9λ + λ² − 4 = **λ² − 9λ + 14**.

**Bước 2. Giải:** λ² − 9λ + 14 = 0 → (λ − 7)(λ − 2) = 0 → **λ = 7** hoặc **λ = 2**.

**Bước 3. Tìm eigenvector cho λ = 7.** Giải Me = 7e với e = (x, y):
- 3x + 2y = 7x → 2y = 4x → **y = 2x**.
- Chọn x = 1 thì y = 2 → e = (1, 2). Chuẩn hoá độ dài 1: chia cho √(1+4) = √5 → **(1/√5, 2/√5)**.

**Bước 4. Eigenvector cho λ = 2:** 3x + 2y = 2x → x = −2y → chọn y = −1, x = 2 → (2, −1)/√5.

**Ý nghĩa:** **PC1** là hướng ứng với λ **lớn nhất** (λ = 7): (1, 2)/√5, hướng mà dữ liệu trải rộng nhất. **PC2** vuông góc với nó. λ = 7 chiếm 7/(7+2) ≈ **78%** tổng thông tin (mình tính), nên chỉ giữ PC1 là giữ được khoảng 78%.

### 8. Tính MᵀM rồi tìm vector riêng (DR p.21)
![DR p.21](images/slides/dr-p21.png)

Giải thích từng bước ở [Ch3 Bài 1](ch03-giam-chieu.md). Tóm tắt:
- M = [[1,2],[2,1],[3,4],[4,3]]. **A = MᵀM = [[30, 28], [28, 30]]** (mỗi ô là tích vô hướng hai cột).
- (30 − λ)² − 28² = 0 → **λ = 58** và **λ = 2**.
- Với λ = 58: **e₁ = (1, 1)/√2**. Với λ = 2: e₂ = (−1, 1)/√2.
- **ME₁** = nhân M với e₁ = (3, 3, 7, 7)/√2. Đó là dữ liệu **sau khi chiếu** lên trục mới: mỗi hàng của M (mỗi học sinh) thành 1 số (x + y)/√2. Từ 2 cột còn 1 cột, giữ 58/60 ≈ 96,7% thông tin.

### 9. Chọn hàng cho CUR (OT p.26)
![OT p.26](images/slides/ot-p26.png)

**Quy tắc:** độ quan trọng của một hàng (hoặc cột) = **tổng bình phương các phần tử** của nó (bình phương chuẩn Frobenius). Xác suất chọn tỉ lệ với độ quan trọng.

**Ví dụ slide:**
- Hàng [3, 4, 5]: 3² + 4² + 5² = 9 + 16 + 25 = **50**.
- Hàng [3, 0, 1]: 3² + 0² + 1² = 9 + 0 + 1 = **10**.
- Tỉ lệ 50 : 10 = **5 : 1**. Hàng đầu được chọn **gấp 5 lần**.

**Vì sao chọn không đều?** Hàng có các số lớn "chứa nhiều thông tin" hơn, bỏ nó thì sai số lớn hơn. Chọn có xác suất lớn cho hàng quan trọng thì sai số kỳ vọng nhỏ nhất. Ví dụ đầy đủ chọn cột/hàng rồi ghép lại ở [Ch3 Bài 3](ch03-giam-chieu.md).

---

## Ch4 – MapReduce

### 10. WordCount (OT p.34)
![OT p.34](images/slides/ot-p34.png)

**Đề:** đếm số lần mỗi từ xuất hiện trong 3 dòng: "Deer Beer River", "Car Car River", "Deer Car Beer".

**Quy trình trong hình** (Input → Split → Map → Shuffle/Sort → Reduce → Output):
1. **Split:** chia 3 dòng cho 3 mapper (mỗi dòng một máy).
2. **Map:** mỗi mapper đọc dòng của mình, với **mỗi từ phát ra (từ, 1)**:
   - Dòng 1 → (Deer,1), (Beer,1), (River,1).
   - Dòng 2 → (Car,1), (Car,1), (River,1).
   - Dòng 3 → (Deer,1), (Car,1), (Beer,1).
3. **Shuffle/Sort:** hệ thống tự **gom các cặp cùng từ (cùng key)** về một chỗ: Beer → [1, 1]; Car → [1, 1, 1]; Deer → [1, 1]; River → [1, 1].
4. **Reduce:** mỗi reducer **cộng** các số: Beer = 2, Car = 3, Deer = 2, River = 2.

**Vì sao key là từ?** Reduce cần "tổng theo từng từ", nên nhóm theo từ. Đây là khuôn mẫu cho mọi bài đếm. Chỗ bài WordCount khác Bài 1 ở [Ch4](ch04-mapreduce-spark.md): chỉ là đổi "từ" thành "url".

### 11. Bạn chung (OT p.36–37) ⭐ chắc chắn có dạng này
![OT p.36](images/slides/ot-p36.png)
![OT p.37](images/slides/ot-p37.png)

**Đề:** mỗi người có danh sách bạn: A → B, C, D; B → A, C, D; C → A, B; D → A, B. Tìm **bạn chung của mỗi cặp**.

**Bước 1. Nghĩ Reduce trước:** kết quả cần: (cặp) → danh sách bạn chung. Vậy key = **cặp (X, Y)** (sắp theo thứ tự chữ cái để (A,B) và (B,A) là một).

**Bước 2. Map:** đọc **một dòng** (một người X và danh sách bạn của X). Với **mỗi bạn Y** của X, phát ra `((X, Y) đã sắp thứ tự, danh sách bạn của X)`.
- Dòng "A → B, C, D": phát ra (A,B) → [B,C,D]; (A,C) → [B,C,D]; (A,D) → [B,C,D].
- Dòng "B → A, C, D": phát ra (A,B) → [A,C,D]; (B,C) → [A,C,D]; (B,D) → [A,C,D].
- Dòng "C → A, B": phát ra (A,C) → [A,B]; (B,C) → [A,B].
- Dòng "D → A, B": phát ra (A,D) → [A,B]; (B,D) → [A,B].

**Bước 3. Shuffle:** gom theo key. **Mỗi key nhận đúng 2 danh sách**, vì quan hệ bạn bè là hai chiều: cả X và Y đều có dòng của mình và đều phát ra key (X, Y).
- (A,B): [B,C,D] (từ dòng A) và [A,C,D] (từ dòng B).

**Bước 4. Reduce: lấy GIAO của hai danh sách.**
- (A,B): {B,C,D} ∩ {A,C,D} = **{C, D}** ← trong slide được tô đỏ.
- (A,C): {B,C,D} ∩ {A,B} = **{B}**.
- (A,D): {B,C,D} ∩ {A,B} = **{B}**.
- (B,C): {A,C,D} ∩ {A,B} = **{A}**.
- (B,D): {A,C,D} ∩ {A,B} = **{A}**.

**Vì sao lấy giao?** Danh sách của X = những người X quen; danh sách của Y = những người Y quen. Người nằm **trong cả hai** là bạn chung. Phần giải thích rất chi tiết (tưởng tượng "bàn dán tên cặp") ở [Ch4 mục 2.2](ch04-mapreduce-spark.md). Hai chữ "Suggest Friends" trong slide: cặp mà có bạn chung nhưng chưa là bạn thì gợi ý (xem [Ch4 Bài 3](ch04-mapreduce-spark.md)).

### 12. Nhiệt độ lớn nhất mỗi năm (MR p.60–62)
![MR p.60](images/slides/mr-p60.png)
![MR p.61](images/slides/mr-p61.png)
![MR p.62](images/slides/mr-p62.png)

**Đề:** các bản ghi <năm/tháng, nhiệt độ trung bình tháng>: (200707, 100), (200706, 90), (200508, 90), (200607, 100), (200708, 80), (200606, 80). Tìm **nhiệt độ tháng lớn nhất của mỗi năm**.

**Bước 1. Reduce trước:** kết quả (năm, nhiệt độ lớn nhất) → key = **năm**.

**Bước 2. Map:** đọc một bản ghi, tách năm khỏi tháng, phát ra (năm, nhiệt độ). Ví dụ (200707, 100) → **(2007, 100)**.

| Bản ghi | Map phát ra |
|---|---|
| (200707, 100) | (2007, 100) |
| (200706, 90) | (2007, 90) |
| (200508, 90) | (2005, 90) |
| (200607, 100) | (2006, 100) |
| (200708, 80) | (2007, 80) |
| (200606, 80) | (2006, 80) |

**Bước 3. Shuffle:** (2005, [90]); (2006, [100, 80]); (2007, [100, 90, 80]).

**Bước 4. Reduce: lấy max.** (2005, **90**); (2006, **100**); (2007, **100**).

**Combiner:** Max là phép **phân phối** (max của các max từng phần vẫn đúng) nên **combiner dùng chính hàm reducer** được; mỗi máy lấy max tại chỗ rồi mới gửi đi, giảm lượng dữ liệu qua mạng.

### 13. Nhiệt độ trung bình: bẫy combiner (MR p.63–68)
![MR p.63](images/slides/mr-p63.png)
![MR p.64](images/slides/mr-p64.png)
![MR p.65](images/slides/mr-p65.png)
![MR p.66](images/slides/mr-p66.png)
![MR p.67](images/slides/mr-p67.png)
![MR p.68](images/slides/mr-p68.png)

**Đề:** cùng dữ liệu nhưng tính **trung bình** nhiệt độ mỗi năm. Đáp án thật: 2007 = (100 + 90 + 80)/3 = **90**.

**Cách SAI (p.65): dùng lại reducer làm combiner.**
- Máy 1 có (2007,100) và (2007,90) → combiner tính trung bình **95** → gửi (2007, 95).
- Máy 3 có (2007, 80) → gửi (2007, 80).
- Reduce nhận (2007, [95, 80]) → trung bình = (95 + 80)/2 = **87,5** ≠ 90. **Sai.**

**Vì sao sai:** máy 1 có **2** số đo, máy 3 chỉ **1**, nhưng trung bình các "trung bình" coi hai máy nặng ngang nhau.

**Cách ĐÚNG (p.66–68): combiner gửi (tổng, số lượng).**
- Máy 1: (2007, <190, 2>) (tổng 100 + 90 = 190, 2 số đo).
- Máy 3: (2007, <80, 1>).
- Reduce: tổng = 190 + 80 = 270, số lượng = 2 + 1 = 3 → **270/3 = 90** ✓.

**Quy tắc nhớ:** combiner chỉ dùng trực tiếp được cho phép tính mà gộp từng phần rồi gộp tiếp vẫn đúng (Sum, Count, Min, Max). Trung bình thì phải gửi (tổng, số lượng) rồi chia ở Reduce.

---

## Ch5 – Recommender

### 14. Item-item CF, |N| = 2 (OT p.48)
![OT p.48](images/slides/ot-p48.png)

**Đề (đọc từ hình):** bảng phim × người dùng. Ô đỏ (phim 1, người dùng 5) cần đoán. Cột bên phải là độ giống s₁,ₘ giữa phim 1 và từng phim.

**Bước 1. Xem user 5 đã chấm phim nào:** phim 3 (2 điểm), phim 4 (5 điểm), phim 5 (4 điểm), phim 6 (3 điểm).

**Bước 2. Độ giống của các phim đó với phim 1** (cột bên phải của hình): phim 3: **0,41**; phim 4: −0,10; phim 5: −0,31; phim 6: **0,59**.

**Bước 3. Chọn |N| = 2 phim giống nhất:** phim **6 (0,59)** và phim **3 (0,41)** (đã được gạch chân đỏ trong hình).

**Bước 4. Trung bình có trọng số** (trọng số = độ giống):
r₁,₅ = (0,41 × 2 + 0,59 × 3) / (0,41 + 0,59) = (0,82 + 1,77) / 1,00 = **2,59 ≈ 2,6**.

**Đọc:** user 5 chấm phim 3 được 2 và phim 6 được 3. Vì phim 6 giống phim 1 nhiều hơn nên điểm 3 được tin nặng hơn, kết quả nghiêng về 3 một chút: **2,6**. Quy trình đầy đủ (kể cả bước centering) ở [Ch5 Bài 1](ch05-recommender.md).

### 15. Content-based: hồ sơ người dùng (RS p.18–20)
![RS p.18](images/slides/rs-p18.png)
![RS p.19](images/slides/rs-p19.png)
![RS p.20](images/slides/rs-p20.png)

**Ví dụ 1 (p.18): dữ liệu 0/1.** 5 phim, phim có diễn viên A: 1, 3, 4; có diễn viên B: 2, 5. Hồ sơ người dùng = **trung bình hồ sơ các phim**:
- A: 3 phim trên 5 → 3/5 = **0,6**. B: 2/5 = **0,4**.
- Hồ sơ người dùng = (0,6; 0,4): người này xem nhiều phim của A hơn.

**Ví dụ 2 (p.19): có điểm chấm.** Điểm: phim 1: 3, phim 2: 1, phim 3: 2, phim 4: 5, phim 5: 4. Trung bình = (3+1+2+5+4)/5 = **3**.
1. **Chuẩn hoá** (điểm − 3): 0, −2, −1, +2, +1.
2. **Hồ sơ A** = trung bình chuẩn hoá các phim có A (phim 1, 4): (0 + 2)/2 = **1**.
3. **Hồ sơ B** = các phim có B (phim 2, 3, 5): (−2 − 1 + 1)/3 = **−2/3**.
4. Hồ sơ = (1; −2/3): thích A, kém thích B.

**Ví dụ 3 (p.20): đặc trưng là số (Feature 1, Feature 2).** Item 1 (2, 10) chấm 3; item 2 (3, 12) chấm 4; item 3 (4, 20) chấm 1.
- Slide tính hồ sơ bằng **trung bình có trọng số theo điểm**: Feature 1 = (3×2 + 4×3)/7 = 18/7 = **2,57**; Feature 2 = (3×10 + 4×12)/7 = 78/7 = **11,14**. Mẫu số 7 = 3 + 4.
- Slide chỉ dùng item 1 và 2 (điểm cao 3 và 4), **bỏ item 3** (điểm 1). Slide không ghi lý do; mình đoán là chỉ lấy các item mà người dùng đã **thích**, tránh để món bị chê kéo hồ sơ lệch. [đoán]

### 16. Bài tập máy tính (RS p.23) [tự giải, có giả định]
![RS p.23](images/slides/rs-p23.png)

**Đề:** 5 máy tính A–E có 3 đặc trưng: tốc độ CPU, dung lượng đĩa, RAM. Người dùng x chấm A: 4, B: 2, C: 5; chưa chấm D, E. (a) Tính **hồ sơ người dùng** x. (b) x có thích D, E không? (tính cosine giữa hồ sơ và từng món).

Slide **không có đáp án**. Mình giải theo cách ở RS p.19–20 (chuẩn hoá điểm rồi lấy trung bình có trọng số). Có một cạm bẫy về thang đo, nên mình làm thành 2 trường hợp.

**Bước 1. Chuẩn hoá điểm** (trừ trung bình): trung bình = (4+2+5)/3 = **3,67**. Điểm chuẩn hoá: A = +0,33; B = **−1,67** (x không thích B); C = +1,33.

**Bước 2. Cạm bẫy thang đo.** Đĩa tính bằng hàng trăm (320–640), CPU chỉ 2–3. Nếu dùng nguyên số thì **đĩa áp đảo** cosine. Thật vậy, nếu không chuẩn hoá, hồ sơ ≈ (2,8; 531; 5,6) cho cosine với D và E đều ≈ **1,000**, nghĩa là không phân biệt được gì. Cần **đưa các đặc trưng về cùng thang** trước (mình chia mỗi đặc trưng cho giá trị lớn nhất của nó).

| Máy | CPU / 3 | Đĩa / 640 | RAM / 6 |
|---|---|---|---|
| A | 1,000 | 0,781 | 1,000 |
| B | 0,833 | 0,500 | 0,667 |
| C | 0,933 | 1,000 | 1,000 |
| D | 0,667 | 0,547 | 0,667 |
| E | 0,967 | 0,906 | 1,000 |

**Bước 3. Hồ sơ người dùng** = trung bình của (điểm chuẩn hoá × đặc trưng đã chia thang) trên A, B, C:
- CPU: (0,33×1,000 − 1,67×0,833 + 1,33×0,933)/3 = 0,189/3 = **0,063**.
- Đĩa: (0,33×0,781 − 1,67×0,500 + 1,33×1,000)/3 = 0,760/3 = **0,253**.
- RAM: (0,33×1,000 − 1,67×0,667 + 1,33×1,000)/3 = 0,556/3 = **0,185**.

Hồ sơ x = **(0,063; 0,253; 0,185)**. Dương = x thích đặc trưng lớn; đĩa và RAM lớn có trọng số cao.

**Bước 4. Cosine với D và E:**
- **D** = (0,667; 0,547; 0,667): tích vô hướng = 0,063×0,667 + 0,253×0,547 + 0,185×0,667 = 0,042 + 0,138 + 0,123 = 0,303. Độ dài hồ sơ ≈ 0,320, độ dài D ≈ 1,090. cosine = 0,303 / (0,320 × 1,090) ≈ **0,87**.
- **E** = (0,967; 0,906; 1,000): tích vô hướng = 0,061 + 0,229 + 0,185 = 0,475. Độ dài E ≈ 1,660. cosine = 0,475 / (0,320 × 1,660) ≈ **0,90**.

**Kết luận:** cả hai cosine đều cao (> 0,8), E nhỉnh hơn (0,90 so với 0,87). Nên **x thích E hơn D**; gợi ý E trước. Vì chênh lệch nhỏ, kết luận phụ thuộc cách chuẩn hoá thang đo và cách đặt trọng số, đề thi nên nói rõ cách làm. [tự giải]

---

## Ch7 – Streaming

### 17. Lấy mẫu ngây thơ bị sai (OT p.68)
![OT p.68](images/slides/ot-p68.png)

**Đề:** công cụ tìm kiếm muốn biết **tỉ lệ truy vấn của một người dùng là truy vấn lặp**. Giả sử mỗi người gõ x truy vấn **đúng 1 lần** và d truy vấn **đúng 2 lần** (tổng x + 2d). Đáp án đúng = **d/(x + d)**. Nhưng chỉ đủ chỗ lưu 10% log.

**Cách ngây thơ:** bốc ngẫu nhiên mỗi dòng log, giữ với xác suất 1/10.

**Phân tích từng loại truy vấn trong mẫu (theo hình):**
- Truy vấn gõ 1 lần (x cái): giữ với xác suất 1/10 → còn **x/10** cái.
- Truy vấn gõ 2 lần (d cái): muốn thấy cả hai lần thì phải giữ được **cả hai**: 1/10 × 1/10 = **1/100** → d/100 cặp còn nguyên (nhìn ra là lặp).
- Truy vấn gõ 2 lần mà chỉ giữ được **đúng 1 lần** (trông như truy vấn đơn): (1/10 × 9/10) + (9/10 × 1/10) = **18/100** → 18d/100 cái.

**Tỉ lệ tính từ mẫu** = (lặp nhìn thấy) / (tất cả truy vấn khác nhau trong mẫu):
= (d/100) / (x/10 + d/100 + 18d/100) = (d/100) / (x/10 + 19d/100) = **d / (10x + 19d)**.

**So với đáp án đúng** d/(x + d): khác rất nhiều. Ví dụ x = 900, d = 100: đúng = 100/1000 = **10%**, còn mẫu ra 100/(9000 + 1900) ≈ **0,9%**. [tự tính]

**Cách đúng (OT p.69):** lấy mẫu **theo người dùng**: hash user vào 10 ngăn, giữ toàn bộ truy vấn của người dùng ở ngăn 0. Chi tiết ở [Ch7 mục 2.4a](ch07-data-streaming.md).

### 18. Bloom filter (OT p.76–78)
![OT p.76](images/slides/ot-p76.png)
![OT p.77](images/slides/ot-p77.png)
![OT p.78](images/slides/ot-p78.png)

**Đề:** 1 tỉ email hợp lệ cần nạp vào mảng **8 tỉ bit**. Tính tỉ lệ false positive.

**Đọc số:** m = 10⁹ (số email), n = 8 × 10⁹ (số bit). m/n = **1/8**.

**Công thức** FP ≈ (1 − e^(−k·m/n))^k.

**k = 1:** 1 − e^(−1/8) = 1 − e^(−0,125) = 1 − 0,8825 = **0,1175** (11,75%) (khớp slide).

**k = 2:** (1 − e^(−2/8))² = (1 − e^(−0,25))² = (1 − 0,7788)² = (0,2212)² ≈ **0,0489**. Slide ghi **0,0493**, mình bấm máy ra 0,0489, lệch nhỏ chắc do làm tròn ở bước e^(−0,25). [tự tính]

**Quy trình kiểm tra** (OT p.74): mảng n bit, k hàm hash. Nạp: bật các bit h₁(x), …, hₖ(x). Kiểm tra: tất cả k bit đều là 1 thì "có thể có", chỉ cần 1 bit là 0 thì **chắc chắn không có**. Không có false negative. Ví dụ 10 ô dễ hiểu ở [Ch7 mục 2.5](ch07-data-streaming.md).

---

## Ch8 – PageRank

### 19. Flow model (OT p.81)
![OT p.81](images/slides/ot-p81.png)

**Quy tắc:** mỗi trang **chia đều điểm của mình** cho các link ra. Điểm của trang j = **tổng các phần nó nhận được**: rⱼ = Σ rᵢ/dᵢ (dᵢ = số link ra của trang i).

**Cách lập phương trình từng bước:** với mỗi trang hỏi "ai trỏ tới tôi, và mỗi người đó có mấy link ra?". Ví dụ thật có đủ 5 bước (A → B,C; B → C; C → A) ở [Ch8 mục 2.1](ch08-pagerank.md). Hình p.81 chỉ minh hoạ phép chia điểm, không phải bài tính.

### 20. Teleport β = 0,8 (PR p.42)
![PR p.42](images/slides/pr-p42.png)

**Đề (đọc từ hình):** 3 trang y, a, m. y trỏ y và a; a trỏ y và m; m trỏ m (tự trỏ vào mình = spider trap). Dùng teleport β = 0,8. Ma trận **A = 0,8·M + 0,2·[1/3]**, cho ra các số trong hình (7/15, 1/15, 13/15…).

**Cách ra ma trận A:** mỗi ô của A = 0,8 × (ô của M) + 0,2/3 (= 0,0667).
- y→y: 0,8 × ½ + 0,0667 = 0,4667 = **7/15**. y→m: 0,8 × 0 + 0,0667 = **1/15**.
- m→m: 0,8 × 1 + 0,0667 = 0,8667 = **13/15**.

**Chạy lặp r ← A·r** từ r = [1/3, 1/3, 1/3]:
- Vòng 1: y = 0,333; a = 0,200; m = 0,467 (slide ghi 0,33; 0,20; 0,46).
- Vòng 2: **y = 0,28**; a = 0,200; m = 0,52. Cách tính y: 0,8 × (½ × 0,333 + ½ × 0,2) + 0,0667 = 0,8 × 0,2667 + 0,0667 = **0,28**.
- Vòng 3: y ≈ 0,259; a ≈ 0,179; m ≈ 0,563 (slide: 0,26; 0,18; 0,56).
- Hội tụ: **y = 7/33 ≈ 0,212; a = 5/33 ≈ 0,152; m = 21/33 ≈ 0,636.**

⚠️ **Slide in nhầm y ở vòng 2 là 0,24**, mình tính ra **0,28** (các cột khác của slide đều khớp). Kết quả cuối 7/33 vẫn đúng. [tự tính, kiểm tra bằng Python]

Giải thích đầy đủ từng vòng ở [Ch8 Bài 2](ch08-pagerank.md).

---

[📚 Mục lục](README.md)
