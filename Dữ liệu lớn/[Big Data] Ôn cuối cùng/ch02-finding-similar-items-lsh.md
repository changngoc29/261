# Ch2 – Tìm những thứ giống nhau (Shingling → MinHash → LSH)

> [!TIP]
> **Một câu:** Có hàng triệu tài liệu, muốn tìm các cặp **gần giống nhau** mà **không phải so từng cặp**. Cách làm: biến mỗi tài liệu thành tập hợp, nén thành "chữ ký" ngắn, rồi bỏ vào các "ngăn tủ" sao cho đồ giống nhau rơi cùng ngăn.

## 1. Chương này giải quyết chuyện gì?
Một báo điện tử gom tin từ 200 trang, cùng một tin bị đăng lại nhiều lần với vài chữ khác nhau. Muốn chỉ hiện **một** bản.
- 1 triệu bài thì có khoảng **500 tỉ cặp** (N²/2) [tự tính]. So từng cặp là không thể.
- LSH chỉ so những cặp "có khả năng giống", giảm từ O(N²) xuống khoảng O(N) (LSH26 p.10).

## 2. Thầy muốn bạn nắm

### 2.1 Mọi thứ phải thành vector hoặc tập hợp, rồi mới đo khoảng cách
| Độ đo | Dùng khi | Ví dụ |
|---|---|---|
| **Jaccard** = \|A∩B\| / \|A∪B\| | so 2 **tập hợp** | 2 văn bản, 2 giỏ hàng |
| **Cosine** (góc giữa 2 vector) | văn bản, dữ liệu nhiều chiều | vector từ khoá |
| **Euclid** (khoảng cách thẳng) | điểm trong không gian | toạ độ, đặc trưng ảnh |

Jaccard distance = 1 − Jaccard similarity (OT p.12).

### 2.2 Quy trình 3 bước
```mermaid
flowchart LR
  D[📄 Tài liệu] -->|1. Shingling| S["Tập các đoạn k ký tự<br/>{ab, bc, ca}"]
  S -->|2. MinHash| M["Chữ ký ngắn<br/>[3, 1, 4, 1, 5]"]
  M -->|3. LSH| C["Cặp ứng viên<br/>(chỉ so những cặp này)"]
```
1. **Shingling:** cắt văn bản thành các đoạn k ký tự liên tiếp. "abcab" với k=2 cho ra {ab, bc, ca} (OT p.13).
2. **MinHash:** nén tập rất lớn thành chữ ký vài chục số, mà vẫn giữ được độ giống: *xác suất 2 chữ ký trùng nhau ở một vị trí = độ giống Jaccard* (OT p.14).
3. **LSH:** chia chữ ký thành **b band**, mỗi band **r hàng**. Hai tài liệu trùng nhau ở ít nhất 1 band thì thành **cặp ứng viên** (OT p.15).

### 2.3 "Locality" nghĩa là gì?
> [!NOTE]
> **Hash thường** cố tình rải đều: 2 thứ gần giống nhau vẫn rơi vào 2 ngăn khác nhau.
> **Hash locality-sensitive** làm ngược lại: thứ **giống nhau thì rơi cùng ngăn**, khác nhau thì hiếm khi chung ngăn.
>
> Đời thường: xếp hồ sơ khách theo **quận**. Muốn tìm người ở gần nhau thì chỉ mở đúng ngăn quận đó, khỏi lục cả thành phố. "Locality" chính là "gần nhau thì ở chung chỗ".

### 2.4 Hình chữ S và false positive / false negative (thầy nhấn)
![S-curve](images/ch02_s_curve.png)

- **Trục ngang:** hai tài liệu thật sự giống nhau bao nhiêu. **Trục dọc:** xác suất LSH đưa cặp đó ra làm ứng viên. Công thức: **1 − (1 − tʳ)ᵇ** (OT p.15).
- **False positive (vùng xanh):** không giống mà vẫn thành ứng viên. **Không nguy hiểm**, chỉ tốn công so lại rồi loại.
- **False negative (vùng cam):** giống thật mà bị bỏ sót. **Nguy hiểm hơn**, vì mất luôn, không bao giờ được xét lại (LSH26 p.59).
- Chỉnh **r, b** là dời chỗ dốc của chữ S (hình phải). Ngưỡng nằm khoảng (1/b)^(1/r) (LSH26 p.54).

### 2.5 LSH dùng ở đâu? (thầy sẽ hỏi)
| Ứng dụng | "Giống nhau" là gì |
|---|---|
| Phát hiện **tin trùng, đạo văn** | văn bản gần giống |
| **Tìm ảnh giống** (tìm theo ảnh, hoàn thiện ảnh) | vector đặc trưng ảnh gần nhau |
| **Recommender**: tìm khách/sản phẩm tương tự | lịch sử mua giống nhau |
| Y tế, âm thanh, an ninh, mạng xã hội… | slide LSH26 p.60 liệt kê |

## 3. Bài tập có ngữ cảnh

**Bài 1 (Shingling + Jaccard).** Hệ thống kiểm tra đạo văn so 2 từ "data" và "date" với k = 2. Độ giống Jaccard bằng bao nhiêu?
<details><summary>💡 Lời giải</summary>

- "data" cho {da, at, ta}; "date" cho {da, at, te}.
- Giao = {da, at} có 2 phần tử; hợp = {da, at, ta, te} có 4 phần tử.
- **Jaccard = 2/4 = 0.5**
</details>

**Bài 2 (MinHash).** Ba bài báo A, B, C có chữ ký MinHash 6 số:
A = [3,1,4,1,5,9], B = [3,1,4,2,5,8], C = [7,2,6,1,0,4]. Cặp nào nhiều khả năng là tin trùng?
<details><summary>💡 Lời giải</summary>

Độ giống ước lượng bằng **tỉ lệ vị trí trùng nhau**:
- A–B: trùng ở vị trí 1, 2, 3, 5, tức 4/6 ≈ **0.67**
- A–C: trùng ở vị trí 4, tức 1/6 ≈ 0.17
- B–C: không trùng vị trí nào, tức 0/6 = 0

Kết luận: **A và B** nhiều khả năng là tin trùng.
</details>

**Bài 3 (LSH, như slide).** Báo dùng b = 20 band, r = 5 hàng.
(a) Hai bài giống nhau 80%, xác suất bị **bỏ sót** là bao nhiêu?
(b) Hai bài chỉ giống 30%, xác suất **bị đưa nhầm** thành ứng viên là bao nhiêu?
<details><summary>💡 Lời giải</summary>

(a) Xác suất trùng hết 1 band = 0.8⁵ = 0.328. Xác suất không trùng band nào = (1 − 0.328)²⁰ ≈ **0.00036**, tức khoảng 1/3000 cặp bị bỏ sót (**false negative**) (LSH26 p.47).

(b) Xác suất trùng 1 band = 0.3⁵ = 0.00243. Xác suất trùng ít nhất 1 band = 1 − (1 − 0.00243)²⁰ ≈ **0.047**, tức khoảng 4.7% là **false positive** (LSH26 p.48).
</details>

## 4. Câu tự luận mẫu
**"Một sàn thương mại điện tử muốn phát hiện các tin đăng bán trùng nhau trong 50 triệu sản phẩm. Đề xuất giải pháp."**
<details><summary>💡 Dàn ý trả lời</summary>

1. **Bài toán:** tìm cặp gần giống trên dữ liệu rất lớn, không so được từng cặp.
2. **Giải pháp:** shingling tiêu đề và mô tả, MinHash ra chữ ký, LSH chia band để lấy cặp ứng viên, cuối cùng so chính xác các ứng viên.
3. **Chỉnh tham số:** muốn ít bỏ sót (false negative) thì tăng b hoặc giảm r; chấp nhận nhiều false positive hơn vì chúng chỉ tốn công kiểm tra lại.
4. **Hạn chế:** ảnh sản phẩm giống nhưng chữ khác thì shingling không bắt được, cần vector đặc trưng ảnh (LSH cho Cosine/Euclid).
</details>

---

<sub>Ký hiệu nguồn (OT = slide ôn tập của thầy, các chữ khác): xem [README](README.md#ký-hiệu-nguồn). [tự tính] = mình tự tính; [diễn giải] = slide không nói thẳng.</sub>

<details>
<summary>📄 Trích nguyên văn từ slide (để kiểm chứng)</summary>

> Ký hiệu nguồn: **[OT p.N]** = slide tổng hợp của thầy `On tap_Big data_English_2026.pdf`; **[C1]** Ch1_Big Data Intro, **[LSH26]** slide3-lsh-2026, **[DR]** slide11-dimred-BK-v3-0104, **[MR]** Chapter 4_MapReduce, **[Spark]** Chapter 4_Spark, **[RS]** slide5-recsys-full-BK-2026, **[CL]** clustering-BK-2025, **[ST]** Data Streaming_Lecture, **[PR]** PageRank_2021, **[GR]** Graph_2024, **[VIZ]** Big Data Visualization_2024. Nhãn: [TỰ TÍNH] mình tính; [ĐOÁN]/[DIỄN GIẢI] suy ra, slide không nói thẳng.


> **Note của Kiên (lời thầy dặn):** Mục tiêu: chuyển thành vector đặc trưng; cần công thức khoảng cách. Shingling → MinHash → LSH. Không học thuộc công thức; thầy hỏi LSH dùng ở đâu; điểm hay là dựng được hình chữ S; phân biệt false positive / false negative. (Kiên chưa hiểu "locality": xem giải thích bên dưới.)

Chốt 1 câu: biến mỗi thứ (văn bản, ảnh, người dùng) thành tập/vector, rồi tìm cặp "gần nhau" mà **không** so sánh mọi cặp.
- Pipeline: "1. Shingling: Converts a document into a set representation (Boolean vector) 2. Min-Hashing: Convert large sets to short signatures, while preserving similarity 3. Locality-Sensitive Hashing: Focus on pairs of signatures likely to be from similar documents – Candidate pairs!" [OT p.11]
- Độ đo: Jaccard (tập), Cosine (vector, văn bản), Euclid/Manhattan, Hamming [LSH26 p.11–13]; Jaccard distance = 1 − Jaccard similarity [OT p.12].
- Min-hash: Pr[h(C1)=h(C2)] = sim(D1,D2) [OT p.14; LSH26 p.30]. Ví dụ sig/sig 0.67 vs col/col 0.75 [OT p.14].
- **"Locality" là gì (Kiên chưa hiểu)** [DIỄN GIẢI]: hash thường cố tình rải đều, 2 thứ giống nhau vẫn rơi vào ngăn khác nhau. Hash "locality-sensitive" ngược lại: 2 thứ **giống nhau thì rơi cùng ngăn (bucket)**, khác nhau thì hiếm khi cùng ngăn. Ví dụ đời thường: xếp hồ sơ vào tủ theo quận; muốn tìm người ở gần nhau thì chỉ cần mở đúng ngăn quận đó, khỏi lục cả thành phố. Slide: "Pass 1: … hash them to buckets such that documents that are similar hash to the same bucket. Pass 2: Only compare document that are candidate" và "Instead of O(N²) comparisons, we need O(N)" [LSH26 p.10]. Định nghĩa hình thức (d1,d2,p1,p2)-sensitive [LSH26 p.65].
- Banding: chia M thành b band × r hàng; "Candidate column pairs are those that hash to the same bucket for ≥ 1 band" [OT p.15]. P(cặp có sim t thành candidate) = 1 − (1 − tʳ)ᵇ [OT p.15]; bảng r=5, b=20: t=0.2→0.006, 0.5→0.470, 0.8→0.9996 [OT p.15].
- **Hình chữ S (S-curve)**: đường xác suất vs độ giống nhau t, dốc đứng quanh ngưỡng s ≈ (1/b)^(1/r) [LSH26 p.54]. Mục tiêu lý tưởng là bậc thang (=1 nếu t>s, =0 nếu t<s) [LSH26 p.50].
- **False positive / negative**: "False negatives" = cặp thật sự giống (sim>s) nhưng không chung band nào → mất vĩnh viễn; "False positives" = cặp không giống (sim<s) nhưng vẫn thành candidate → chỉ tốn công kiểm tra rồi loại [LSH26 p.52, 59]. Ví dụ: s=0.8, b=20, r=5: cặp 80% giống bị bỏ sót ≈ (1−0.8⁵)²⁰ = 0.00035 (≈1/3000); cặp 30% giống thành candidate ≈ 4.74% [LSH26 p.47–48]. Đánh đổi: ít band hơn (15×5) → ít false positive, nhiều false negative [LSH26 p.49].
- **LSH dùng ở đâu** (thầy hỏi): tìm tài liệu gần trùng (website mirror, tin giống nhau, đạo văn) [LSH26 p.14]; ảnh giống nhau (scene completion) [p.4–7]; khách hàng/sản phẩm giống nhau [p.8]. Danh sách rộng: "Audio processing • Healthcare • Image/Video processing • Plagiarism/Near-Duplicate Detection • Security, privacy … Social Media and Community Detection …" [LSH26 p.60]. Trong recsys: tìm láng giềng gần để giảm chi phí "near-neighbor search in high dimensions (LSH)" [RS p.38].
- Cosine → random hyperplanes; Euclid → chiếu lên đường thẳng [LSH26 p.76–80].

</details>

---

[⬅ CH01 Giới thiệu](ch01-gioi-thieu.md) · [📚 Mục lục](README.md) · [CH03 Giảm chiều ➡](ch03-giam-chieu.md)
