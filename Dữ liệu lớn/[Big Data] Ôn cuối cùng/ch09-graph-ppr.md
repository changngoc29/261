# Ch9 – Đồ thị: Personalized PageRank (PPR) & tìm cộng đồng

> [!TIP]
> **Một câu:** PageRank thường thì teleport tới **trang bất kỳ**. **Personalized PageRank** thì luôn teleport **về một node gốc s**. Nhờ vậy điểm PPR cao = **gần gũi với s**, dùng để tìm **nhóm/cộng đồng của s**.
>
> **Thầy dặn:** Personalized PageRank.

## 1. Hiểu bằng ví dụ đời thường
Bạn đi dạo quanh khu phố, thỉnh thoảng **luôn quay về nhà mình** (node s). Những chỗ bạn ghé nhiều nhất chính là **khu quen thuộc của bạn**. Nếu bạn sống trong một khu khép kín (cụm), bạn sẽ "bị nhốt" quanh đó: "if s belongs to a nice cluster, the random walk will get trapped inside the cluster" (OT p.89).

## 2. Thầy muốn bạn nắm

### 2.1 Quy trình tìm cụm từ 1 node gốc (OT p.90, p.92)
```mermaid
flowchart LR
  A["Chọn node gốc s"] --> B["Chạy PPR<br/>teleport = {s}"]
  B --> C["Sắp node theo<br/>điểm PPR giảm dần"]
  C --> D["Sweep: thêm dần từng node,<br/>tính conductance φ"]
  D --> E["φ cực tiểu cục bộ<br/>= cụm tốt"]
```

### 2.2 Conductance φ: "nhóm này khép kín cỡ nào?" (OT p.91)
**φ(A) = (số cạnh nối A ra ngoài) / min(vol(A), 2m − vol(A))**
- vol(A) = tổng bậc các node trong A; m = tổng số cạnh.
- **φ thấp = cụm tốt**: bên trong dày, ít cạnh ra ngoài.
- φ đọc là "phi" (không phải omega ω); tên gọi là conductance.
- 2m = tổng bậc của **tất cả** node. Mẫu số lấy phần nhỏ hơn giữa "bên trong A" và "phần còn lại" để so sánh công bằng giữa nhóm nhỏ và nhóm lớn.
- Tử số nhỏ = ít cạnh thoát ra ngoài = nhóm khép kín.

<details>
<summary><b>Chưa hiểu? Ví dụ số: hai tam giác nối nhau bằng 1 cạnh</b></summary>

Đồ thị: tam giác {1,2,3} và tam giác {4,5,6}, nối nhau bằng cạnh 3–4. Tổng cạnh m = 7, nên 2m = 14.

| Nhóm A | Cạnh ra ngoài | vol(A) | min(vol(A), 2m − vol(A)) | φ(A) |
|---|---|---|---|---|
| {1,2,3} | 1 (cạnh 3–4) | 2+2+3 = 7 | min(7, 7) = 7 | **1/7 ≈ 0,14** (tốt) |
| {1,2} | 2 (1–3 và 2–3) | 2+2 = 4 | min(4, 10) = 4 | 2/4 = 0,5 (tệ hơn) |

Cắt đúng ranh giới tam giác thì φ nhỏ nhất. Đó là điểm "cực tiểu cục bộ" trong đồ thị sweep ở dưới.

[Ví dụ tự tính, không lấy từ slide.]

**Quan hệ giữa PPR và φ:** PPR chỉ cho biết node nào gần s (điểm cao = gần). Nó không cho biết nên dừng ở đâu. Sweep thêm dần từng node theo thứ tự điểm PPR giảm dần, tính φ ở mỗi bước, rồi lấy chỗ φ nhỏ nhất làm cụm của s.

**PPR so với PageRank thường:** công thức vẫn là r = β·M·r + (1−β)·e_s. Chỉ khác ở vector teleport: PageRank dùng [1/N, …, 1/N], còn PPR dùng e_s (bằng 1 tại s, 0 ở các node khác) nên luôn kéo về nhà s. [Công thức PPR viết theo dạng PageRank ở chương 8, tự viết lại, chưa đối chiếu từng chữ với OT p.89–92.]
</details>

![ppr sweep](images/ch09_ppr_sweep.png)

Hình (đồ thị mô phỏng 3 cụm × 15 node): thêm node theo thứ tự PPR, φ rơi xuống **đáy** khi vừa đủ 15 node của cụm chứa s, rồi tăng lại khi bắt đầu lấn sang cụm khác.

### 2.3 Tính PPR nhanh: không cần chạy cả đồ thị
Power iteration mỗi vòng phải đụng **mọi node**, quá tốn cho đồ thị lớn (GR p.19). Slide dùng **Approximate PPR bằng thao tác "push"**: chỉ lan điểm từ s ra các node lân cận (OT p.94–98, dạng hình). Chỉ cần nhớ ý: **chỉ chạm vùng gần s**.

### 2.4 Ứng dụng
| Ứng dụng | s là gì | PPR cao nghĩa là |
|---|---|---|
| **Tìm cộng đồng** trên mạng xã hội | 1 người dùng | những người cùng nhóm |
| **Gợi ý** (phim, bạn bè) | 1 user | món/người "gần" user đó |
| Đồ thị phim–diễn viên (GR p.6) | 1 phim | phim cùng "cụm" diễn viên |

[Hai dòng đầu là diễn giải của mình; slide nêu "Movies-to-Actors" (GR p.6).]

## 3. Bài tập có ngữ cảnh

**Bài 1 (conductance).** Câu lạc bộ có 7 người. Nhóm bạn thân **An, Bình, Chi, Dũng** ai cũng quen nhau (6 cạnh). Nhóm **Hà, Khoa, Lan** quen nhau (3 cạnh). Thêm 2 cạnh nối: Dũng–Hà, Chi–Khoa. Tổng m = 11 cạnh.
So sánh φ của A₁ = {An, Bình, Chi, Dũng} và A₂ = {An, Bình}. Nhóm nào là "cụm" tốt hơn?
<details><summary>💡 Lời giải</summary>

**A₁ = {An, Bình, Chi, Dũng}:**
- Bậc: An 3, Bình 3, Chi 4, Dũng 4, nên vol = 14. 2m − vol = 22 − 14 = 8.
- Cạnh ra ngoài: Dũng–Hà, Chi–Khoa = 2.
- φ = 2 / min(14, 8) = **0.25**

**A₂ = {An, Bình}:**
- vol = 3 + 3 = 6.
- Cạnh ra ngoài: An–Chi, An–Dũng, Bình–Chi, Bình–Dũng = 4.
- φ = 4 / min(6, 16) = **0.667**

→ **A₁ tốt hơn** (φ thấp hơn). Đúng trực giác: cả nhóm 4 người mới là cụm thật. [tự tính]
</details>

**Bài 2 (chọn kỹ thuật).** Facebook muốn gợi ý nhóm "bạn cùng lớp" cho một sinh viên mới vào, **không muốn chạy trên toàn bộ 3 tỉ người dùng**. Dùng gì?
<details><summary>💡 Lời giải</summary>

**PPR với teleport = {sinh viên đó}**, tính **xấp xỉ bằng push** (chỉ chạm vùng gần), rồi **sweep** theo PPR giảm dần, chọn tập có **φ cực tiểu** làm nhóm gợi ý (OT p.90–92; GR p.19).
</details>

**Bài 3 (so sánh).** PageRank (Ch8) và PPR khác nhau ở đâu?
<details><summary>💡 Lời giải</summary>

| | PageRank | PPR |
|---|---|---|
| Teleport tới | **mọi** node (đều nhau) | **chỉ node s** |
| Trả lời câu hỏi | node nào quan trọng **trên toàn mạng** | node nào **gần/liên quan tới s** |
| Dùng cho | xếp hạng web | tìm cộng đồng, gợi ý |
</details>

---

<sub>Ký hiệu nguồn (OT = slide ôn tập của thầy, các chữ khác): xem [README](README.md#ký-hiệu-nguồn). [tự tính] = mình tự tính; [diễn giải] = slide không nói thẳng.</sub>

<details>
<summary>📄 Trích nguyên văn từ slide (để kiểm chứng)</summary>

> Ký hiệu nguồn: **[OT p.N]** = slide tổng hợp của thầy `On tap_Big data_English_2026.pdf`; **[C1]** Ch1_Big Data Intro, **[LSH26]** slide3-lsh-2026, **[DR]** slide11-dimred-BK-v3-0104, **[MR]** Chapter 4_MapReduce, **[Spark]** Chapter 4_Spark, **[RS]** slide5-recsys-full-BK-2026, **[CL]** clustering-BK-2025, **[ST]** Data Streaming_Lecture, **[PR]** PageRank_2021, **[GR]** Graph_2024, **[VIZ]** Big Data Visualization_2024. Nhãn: [TỰ TÍNH] mình tính; [ĐOÁN]/[DIỄN GIẢI] suy ra, slide không nói thẳng.


> **Note của Kiên (lời thầy dặn):** Personalized PageRank.

- **Personalized PageRank (Ch9)**: chọn seed node s, chạy PPR với teleport set = {s}, "if s belongs to a nice cluster, the random walk will get trapped inside the cluster" [OT p.89; GR p.9]. Sắp node theo điểm PPR giảm dần, **sweep** và chọn chỗ **conductance** φ cực tiểu = cụm tốt [OT p.90–92]. Conductance = đo mức nối ra ngoài so với độ dày của nhóm [OT p.91]. Tính xấp xỉ bằng thao tác push [OT p.94–98; GR p.19–22]. Ứng dụng: tìm community quanh 1 người (mạng xã hội, movies-actors) [GR p.6–7].

</details>

---

[⬅ CH08 PageRank](ch08-pagerank.md) · [📚 Mục lục](README.md) · [CH10 Visualization ➡](ch10-visualization.md)
