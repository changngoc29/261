# Ch3 – Giảm chiều (PCA, SVD, CUR)

> [!TIP]
> **Một câu:** Dữ liệu có quá nhiều cột (chiều). Giảm chiều = giữ lại vài "hướng" quan trọng nhất, sao cho **khoảng cách giữa các điểm gần như không đổi**, rồi bỏ phần còn lại.

## 1. Hiểu bằng ví dụ đời thường
Mô tả một người bằng **chiều cao** và **cân nặng**. Hai số này đi cùng nhau: cao thì thường nặng. Vậy gần như chỉ cần **1 số "vóc dáng"** là đủ phân biệt người to, người nhỏ.

![PCA](images/ch03_pca.png)

- Mũi tên xanh (**PC1**) là hướng dữ liệu trải dài nhất. Chiếu mọi điểm lên đó là giữ được **94%** độ biến thiên (dữ liệu mô phỏng).
- Mũi tên cam (**PC2**) vuông góc với PC1, chỉ chứa 6% còn lại. Bỏ đi cũng không mất bao nhiêu (OT p.17: PC1 là hướng phương sai lớn nhất, PC2 trực giao với PC1).

**Vì sao phải giảm chiều?** (DR p.3–4)
- Quá nhiều chiều thì dữ liệu **thưa**, mô hình dễ **overfit**.
- Ít chiều thì **chạy nhanh hơn**, **vẽ ra xem được**.

## 2. Thầy muốn bạn nắm (khái niệm, cách chạy, mạnh/yếu)

### 2.1 Ba cách, nhìn một bảng là đủ
| | **PCA** | **SVD** | **CUR** |
|---|---|---|---|
| Ý tưởng | tìm hướng có phương sai lớn nhất, chiếu điểm lên đó | tách ma trận **A = U·Σ·Vᵀ**, giữ k "concept" mạnh nhất | chọn **cột và hàng thật** của A |
| Cách chạy | tính eigenvector của MᵀM, giữ k vector đầu, chiếu (DR p.20) | đặt các σ nhỏ nhất bằng 0 (OT p.23) | chọn cột/hàng theo xác suất ∝ "độ quan trọng" (OT p.26) |
| ✅ Mạnh | dễ hiểu, phổ biến | xấp xỉ **tốt nhất** (sai số Frobenius nhỏ nhất) (DR p.64) | **dễ giải thích** (vẫn là user/phim thật), **thưa** (DR p.71) |
| ❌ Yếu | chỉ tuyến tính | **khó giải thích**, vector **dày đặc** (DR p.64); chỉ tuyến tính (DR p.76) | có thể chọn **trùng** cột/hàng (DR p.71); ma trận lớn hơn SVD (OT p.27) |

### 2.2 SVD trên ví dụ user × phim
```mermaid
flowchart LR
  A["A<br/>user × phim<br/>(điểm đánh giá)"] --> U["U<br/>user ↔ concept<br/>(ai thích thể loại nào)"]
  A --> S["Σ<br/>độ mạnh từng concept"]
  A --> V["Vᵀ<br/>concept ↔ phim<br/>(phim thuộc thể loại nào)"]
```
"Concept" ở đây giống **thể loại ngầm**, ví dụ khoa học viễn tưởng hay tình cảm (DR p.31–34; OT p.20).

### 2.3 Giữ bao nhiêu chiều? Quy tắc "năng lượng 80–90%"
**Năng lượng** = tổng bình phương các σ. Giữ đủ σ lớn nhất để đạt **80–90%** tổng (DR p.53).

![Energy](images/ch03_energy.png)

## 3. Bài tập có ngữ cảnh

> [!TIP]
> **Cả ba cùng một mục đích:** nén nhiều cột thành ít cột "đại diện" mà vẫn giữ phần lớn thông tin. **PCA/SVD** tạo trục mới (tổ hợp của mọi cột): chính xác nhưng khó giải thích. **CUR** chọn thẳng cột và hàng thật: dễ giải thích hơn.

### Bài 1 (PCA bằng số, giống DR p.21)
4 học sinh có điểm Toán và Lý: HS1 (1, 2), HS2 (2, 1), HS3 (3, 4), HS4 (4, 3). Dùng PCA nén 2 cột thành 1 cột.

<details><summary>💡 Lời giải chi tiết</summary>

**Bước 1. Tính A = MᵀM** (M là bảng 4×2 ở trên). Mỗi ô là tích vô hướng giữa hai cột:
- Ô (Toán, Toán) = 1² + 2² + 3² + 4² = **30**.
- Ô (Lý, Lý) = 2² + 1² + 4² + 3² = **30**.
- Ô (Toán, Lý) = 1·2 + 2·1 + 3·4 + 4·3 = **28**.

Ra A = [[30, 28], [28, 30]], đúng ma trận trong slide (DR p.21). Bảng M này cũng đúng bảng M của slide.

**Bước 2. Tìm eigenvalue λ** (độ lớn thông tin theo mỗi hướng). Giải det(A − λI) = 0, tức (30 − λ)² − 28² = 0 → 30 − λ = ±28 → **λ = 58** hoặc **λ = 2**.

**Bước 3. Tìm eigenvector** (hướng). Kiểm tra bằng cách nhân:
- A·(1, 1) = (30+28, 28+30) = (58, 58) = 58·(1, 1). Vậy hướng **(1, 1)/√2** ứng với λ = 58.
- A·(1, −1) = (30−28, 28−30) = (2, −2) = 2·(1, −1). Vậy hướng **(1, −1)/√2** ứng với λ = 2.

(Chia √2 để vectơ có độ dài 1.)

**Bước 4. Giữ k = 1 hướng lớn nhất** (λ = 58) rồi **chiếu** từng học sinh: giá trị mới = (Toán + Lý)/√2:
- HS1: (1+2)/√2 = 2,12. HS2: (2+1)/√2 = 2,12.
- HS3: (3+4)/√2 = 4,95. HS4: (4+3)/√2 = 4,95.

2 cột thành 1 cột "trình độ chung".

**Bước 5. Mất bao nhiêu thông tin?** Giữ 58/(58+2) = **96,7%**, chỉ bỏ 3,3% (hướng chênh lệch Toán − Lý). Phục hồi về 2 chiều: HS1 và HS2 đều thành (1,5; 1,5), HS3 và HS4 đều thành (3,5; 3,5), sai lệch nhỏ.

Thầy dạy tìm eigenvector bằng **power iteration**: chọn vectơ ngẫu nhiên, nhân với A lặp lại đến khi hội tụ (DR p.22).

[Bảng M chính là M trong slide DR p.21 (hình), A = [[30, 28], [28, 30]], λ = 58 và 2, e₁ = (1, 1)/√2, ME₁ = (3, 3, 7, 7)/√2 đều khớp với slide. Ngữ cảnh "học sinh" là mình thêm cho dễ hiểu. Đã kiểm tra bằng Python.]
</details>

---

### Bài 2 (SVD: tách "khái niệm" và chọn k)
Một rạp phim online có ma trận 4 khách × 4 phim:

| | Phim 1 | Phim 2 | Phim 3 | Phim 4 |
|---|---|---|---|---|
| Khách 1 | 5 | 5 | 0 | 0 |
| Khách 2 | 4 | 4 | 0 | 0 |
| Khách 3 | 0 | 0 | 3 | 3 |
| Khách 4 | 0 | 0 | 2 | 2 |

(a) SVD tách ra những "concept" nào? (b) Nên giữ mấy concept?

<details><summary>💡 Lời giải chi tiết</summary>

**(a) Tách concept.** SVD viết A = U·Σ·Vᵀ. Mỗi concept là một "thể loại ngầm" có **độ mạnh σ**, một vectơ "khách nào thuộc concept" (cột của U) và một vectơ "phim nào thuộc concept" (cột của V).

Ma trận này gồm hai khối rõ ràng nên SVD ra đúng hai concept (số liệu tính tay được, kiểm tra bằng Python):

| | σ (độ mạnh) | Khách thuộc concept (U) | Phim thuộc concept (V) |
|---|---|---|---|
| **Concept 1** (khoa học viễn tưởng) | √82 ≈ **9,06** | Khách 1: 0,78; Khách 2: 0,62; Khách 3, 4: 0 | Phim 1, 2: 0,71 mỗi phim; Phim 3, 4: 0 |
| **Concept 2** (tình cảm) | √26 ≈ **5,10** | Khách 3: 0,83; Khách 4: 0,55; Khách 1, 2: 0 | Phim 3, 4: 0,71 mỗi phim; Phim 1, 2: 0 |
| Concept 3, 4 | **0** | không có | không có |

**Kiểm tra:** ô (Khách 1, Phim 1) = σ₁ × U(1,1) × V(1,1) = 9,06 × 0,78 × 0,71 ≈ **5** ✓.

Đọc cách này: "Khách 1 và 2 thuộc nhóm thích phim viễn tưởng (concept 1), thích Phim 1 và 2. Khách 3 và 4 thuộc nhóm thích phim tình cảm (concept 2), thích Phim 3 và 4."

**(b) Giữ mấy concept?** Dùng quy tắc **năng lượng 80–90%**, năng lượng = σ² (DR p.53):
- σ₁² = 82, σ₂² = 26. Tổng = 108.
- Giữ 1 concept: 82/108 ≈ **76%** → **chưa đủ** 80% (khách 3, 4 mất hết vì concept tình cảm bị bỏ).
- Giữ 2 concept: 108/108 = **100%** → đủ.

→ **Giữ k = 2**.

**Thêm một ví dụ nhanh** (σ = 12,4; 9,5; 1,3 của một rạp khác): σ² = 153,76; 90,25; 1,69. Tổng 245,7. Giữ 1: 62,6% (chưa đủ). Giữ 2: (153,76 + 90,25)/245,7 = **99,3%** (đạt). Chọn k = 2, bỏ σ = 1,3.
</details>

---

### Bài 3 (CUR: chọn cột và hàng thật)
Cùng ma trận ở Bài 2. Dùng CUR chọn 2 cột và 2 hàng thật để xấp xỉ A.

<details><summary>💡 Lời giải chi tiết</summary>

**Bước 1. Tính độ quan trọng** = tổng bình phương các phần tử (OT p.26). Xác suất chọn tỉ lệ với độ quan trọng.
- Cột 1: 5² + 4² = 41; cột 2: 41; cột 3: 3² + 2² = 13; cột 4: 13. Tổng 108 → xác suất 0,38; 0,38; 0,12; 0,12.
- Hàng 1: 50; hàng 2: 32; hàng 3: 18; hàng 4: 8 (tổng 108).

(Giống ví dụ slide: hàng [3,4,5] có độ quan trọng 50, hàng [3,0,1] có 10, nên hàng đầu được chọn gấp 5 lần, OT p.26.)

**Bước 2. Chọn.** Giả sử chọn **cột 1 và cột 3**, **hàng 1 và hàng 3** (lựa chọn minh hoạ; thật ra chọn ngẫu nhiên theo xác suất trên).
- C = hai cột thật = [[5,0],[4,0],[0,3],[0,2]].
- R = hai hàng thật = [[5,5,0,0],[0,0,3,3]].
- W = phần giao (hàng 1, 3 × cột 1, 3) = [[5,0],[0,3]].

**Bước 3. Tính U = W⁻¹** = [[1/5, 0], [0, 1/3]].

**Bước 4. Ghép C·U·R.** C·U có 4 hàng: (1; 0), (0,8; 0), (0; 1), (0; 0,67). Nhân với R ra đúng [[5,5,0,0],[4,4,0,0],[0,0,3,3],[0,0,2,2]] = A, không sai số (ở ví dụ này chọn trúng một cột cho mỗi concept).

*Đây là bản đơn giản hoá, bỏ bước chia tỉ lệ khi lấy mẫu mà CUR đầy đủ có (mình tự đơn giản hoá).*

**Điểm khác với SVD:** cột 1 và hàng 1 là **cột và hàng thật** (Phim 1 và Khách 1), nên giải thích được ngay "Phim 1 đại diện cho nhóm viễn tưởng". Slide: "Easy interpretation — since the basis vectors are actual columns and rows" (DR p.71).
</details>

---

### Bài 4 (chọn phương pháp)
Phòng marketing muốn giảm chiều dữ liệu mua hàng **nhưng phải giải thích được cho sếp** "nhóm này giống những khách hàng cụ thể nào". Chọn SVD hay CUR?

<details><summary>💡 Lời giải chi tiết</summary>

**CUR.**
- CUR giữ lại hàng/cột **thật** (khách thật, sản phẩm thật). Sếp hỏi "nhóm này giống ai" thì chỉ thẳng vào khách thật được. Ma trận cũng **thưa** (nhiều số 0) (DR p.71).
- SVD xấp xỉ **tốt nhất** (DR p.64) nhưng mỗi concept là **tổ hợp của mọi khách/sản phẩm**: "0,3 khách A + 0,1 khách B + …", rất khó nói nghĩa. Vectơ còn **dày đặc** (DR p.64).

**Đánh đổi:** CUR dễ giải thích nhưng kém chính xác hơn SVD, có thể chọn trùng cột/hàng, và ma trận lớn hơn (DR p.71; OT p.27). [OT p.27 từ bảng ở mục 2.1, chưa mở lại]
</details>

---

### Bài 5 (giới hạn của PCA/SVD)
Dữ liệu nằm trên một đường **cong xoắn** (như cuộn giấy). PCA/SVD có giữ được khoảng cách giữa các điểm không?

<details><summary>💡 Lời giải chi tiết</summary>

**Không tốt.** PCA/SVD chỉ **chiếu tuyến tính** (như chiếu bóng lên tường phẳng): "SVD is limited to linear projections" (DR p.76). Cuộn giấy khi bị chiếu xuống phẳng thì các lớp giấy chồng lên nhau, hai điểm vốn xa nhau theo mặt giấy lại bị coi là gần nhau.

**Cách xử lý:** dùng phương pháp **phi tuyến** như **Isomap** (DR p.76): dựng đồ thị các điểm lân cận, đo khoảng cách **dọc theo mặt cong** (geodesic = khoảng cách trên đồ thị) rồi mới áp dụng SVD/PCA. Tức là "trải" cuộn giấy ra trước, rồi mới chiếu.
</details>

---

### Bài 6 (hoàn chỉnh): giảm chiều dữ liệu xét nghiệm bệnh viện
**Đề:** Bệnh viện có 5 triệu hồ sơ, mỗi hồ sơ có 200 chỉ số xét nghiệm. Ban giám đốc muốn **nhìn ra các nhóm bệnh nhân chính** trên một hình 2 chiều, và muốn hệ thống chạy nhanh hơn. Đề xuất giải pháp.

<details><summary>💡 Phương án hoàn chỉnh (viết được vào bài thi)</summary>

**① Bài toán là gì?** Mỗi bệnh nhân là một điểm trong **200 chiều**: quá nhiều để vẽ và để xử lý nhanh, nhiều chỉ số đi cùng nhau (ví dụ men gan). Cần **giảm chiều** (Ch3) mà giữ được "khoảng cách" giữa các bệnh nhân.

**② Vì sao giảm chiều?** Quá nhiều chiều thì dữ liệu thưa và mô hình dễ overfit; ít chiều thì chạy nhanh và vẽ được (DR p.3–4).

**③ Chọn kỹ thuật:**
- **PCA/SVD:** vì cần xấp xỉ tốt, và các chỉ số có tương quan. SVD cho xấp xỉ tốt nhất (DR p.64).
- Nếu bác sĩ cần "nhóm này giống những bệnh nhân cụ thể nào" thì cân nhắc **CUR** (Bài 4).

**④ Các bước:**
1. **Chuẩn hoá** các chỉ số về cùng thang (đường huyết và men gan có đơn vị khác nhau). [kiến thức chung của mình]
2. **Chạy SVD/PCA**, xem năng lượng: giữ đủ σ đạt 80–90% (Bài 2). Giả sử k = 20 chiều là đủ thì từ 200 cột còn 20, nhanh hơn 10 lần.
3. **Để vẽ 2 chiều:** chiếu lên 2 trục đầu (PC1, PC2), mỗi bệnh nhân một chấm.
4. **Chạy k-means** (Ch6) trên dữ liệu đã giảm chiều để chia nhóm bệnh nhân, rồi tô màu theo nhóm (theo chuỗi "giảm chiều → phân cụm → vẽ", xem Ch10).
5. **Bác sĩ đặt tên** nhóm dựa vào chỉ số nào chiếm trọng số lớn trong PC1, PC2.

**⑤ Ví dụ nhỏ:** nếu PC1 chủ yếu là "men gan cao" và PC2 là "đường huyết cao", thì bệnh nhân ở góc trên bên phải của hình vừa có men gan vừa có đường huyết cao: nhóm cần theo dõi sát.

**⑥ Hạn chế:** mất một phần thông tin (bỏ λ nhỏ); trục PCA là tổ hợp của nhiều chỉ số nên khó giải thích với bác sĩ; PCA chỉ chiếu tuyến tính, quan hệ phi tuyến cần Isomap (Bài 5); dữ liệu sức khoẻ nhạy cảm, cần ẩn danh.

*Bối cảnh bệnh viện là ví dụ mình đặt; các kỹ thuật theo DR p.20–22, p.53, p.64, p.71, p.76.*
</details>

---

<sub>Ký hiệu nguồn (OT = slide ôn tập của thầy, các chữ khác): xem [README](README.md#ký-hiệu-nguồn). [tự tính] = mình tự tính; [diễn giải] = slide không nói thẳng.</sub>

<details>
<summary>📄 Trích nguyên văn từ slide (để kiểm chứng)</summary>

> Ký hiệu nguồn: **[OT p.N]** = slide tổng hợp của thầy `On tap_Big data_English_2026.pdf`; **[C1]** Ch1_Big Data Intro, **[LSH26]** slide3-lsh-2026, **[DR]** slide11-dimred-BK-v3-0104, **[MR]** Chapter 4_MapReduce, **[Spark]** Chapter 4_Spark, **[RS]** slide5-recsys-full-BK-2026, **[CL]** clustering-BK-2025, **[ST]** Data Streaming_Lecture, **[PR]** PageRank_2021, **[GR]** Graph_2024, **[VIZ]** Big Data Visualization_2024. Nhãn: [TỰ TÍNH] mình tính; [ĐOÁN]/[DIỄN GIẢI] suy ra, slide không nói thẳng.


> **Note của Kiên (lời thầy dặn):** Bảo tồn khoảng cách giữa các điểm. PCA, SVD: không hỏi quá kĩ, chủ yếu khái niệm, cách chạy, điểm mạnh/yếu của từng cách.

- Vì sao: curse of dimensionality – "Sparsity of data… Overfitting the model"; lợi ích "Better visualization… Faster and more efficient model" [DR p.3–4]. Giả định: dữ liệu nằm gần không gian con ít chiều [DR p.4].
- PCA: "Find k-dimension projection that best preserves variance"; tính eigenvalue/eigenvector của MᵀM, giữ k vector đầu, chiếu điểm [DR p.20]. PC1 = hướng có phương sai lớn nhất; PC2 trực giao với PC1 [OT p.17].
- SVD: A = U Σ Vᵀ; U: user-to-concept, V: movie-to-concept, Σ: độ mạnh mỗi concept [DR p.31–34; OT p.20]. Giảm chiều = đặt các singular value nhỏ nhất bằng 0 [OT p.23]. Giữ bao nhiêu: "keep 80-90% of 'energy' = Σσᵢ²" [DR p.53].
- Mạnh/yếu SVD: "+ Optimal low-rank approximation in terms of Frobenius norm"; "- Interpretability problem… - Lack of sparsity: Singular vectors are dense!" [DR p.64]. Chỉ tuyến tính: "SVD is limited to linear projections" → phi tuyến dùng Isomap [DR p.76].
- CUR: chọn cột/hàng thật của A. "+ Easy interpretation… + Sparse basis; - Duplicate columns and rows" [DR p.71]. SVD: dày nhưng nhỏ; CUR: thưa nhưng lớn hơn [OT p.27].
- Power iteration để tìm eigenvector [OT p.18; DR p.22].

</details>

---

[⬅ CH02 LSH](ch02-finding-similar-items-lsh.md) · [📚 Mục lục](README.md) · [CH04 MapReduce ➡](ch04-mapreduce-spark.md)
