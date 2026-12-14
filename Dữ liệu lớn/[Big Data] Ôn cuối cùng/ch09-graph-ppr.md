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

> [!TIP]
> **Nhớ 3 dòng:** PPR cho biết **ai gần s**. Sweep thêm dần node theo thứ tự đó. φ thấp nhất cho biết **cắt ở đâu** để được cụm tốt nhất quanh s.

### Bài 1 (tính conductance φ)
Câu lạc bộ có 7 người. Nhóm bạn thân **An, Bình, Chi, Dũng** ai cũng quen nhau (6 cạnh). Nhóm **Hà, Khoa, Lan** quen nhau (3 cạnh). Thêm 2 cạnh nối giữa hai nhóm: Dũng–Hà và Chi–Khoa. Tổng m = 11 cạnh. So sánh φ của A₁ = {An, Bình, Chi, Dũng} và A₂ = {An, Bình}. Nhóm nào là "cụm" tốt hơn?

<details><summary>💡 Lời giải chi tiết</summary>

**Nhắc công thức** (OT p.91): φ(A) = (số cạnh nối A ra ngoài) / min(vol(A), 2m − vol(A)). Trong đó vol(A) là **tổng bậc** của các node trong A, và 2m = 22 là tổng bậc của cả đồ thị.

**Bước 1. Tính bậc (số bạn) của từng người.**
- An: quen Bình, Chi, Dũng → **3**.
- Bình: quen An, Chi, Dũng → **3**.
- Chi: quen An, Bình, Dũng, **Khoa** → **4**.
- Dũng: quen An, Bình, Chi, **Hà** → **4**.
- (Hà, Khoa, Lan mỗi người có 2 bạn trong nhóm nhỏ, Hà và Khoa có thêm 1 bạn ở nhóm kia.)

**Bước 2. Tính cho A₁ = {An, Bình, Chi, Dũng}.**
- vol = 3 + 3 + 4 + 4 = **14**. Phần còn lại: 2m − vol = 22 − 14 = **8**. Lấy số nhỏ hơn: min(14, 8) = **8**.
- Cạnh nối ra ngoài: Dũng–Hà và Chi–Khoa → **2** cạnh.
- **φ(A₁) = 2/8 = 0,25.**

**Bước 3. Tính cho A₂ = {An, Bình}.**
- vol = 3 + 3 = **6**. 2m − vol = 22 − 6 = 16. min(6, 16) = **6**.
- Cạnh nối ra ngoài: An–Chi, An–Dũng, Bình–Chi, Bình–Dũng → **4** cạnh (cạnh An–Bình nằm trong nhóm nên không tính).
- **φ(A₂) = 4/6 ≈ 0,667.**

**Kết luận:** φ(A₁) thấp hơn nhiều → **A₁ là cụm tốt hơn**. Đúng với trực giác: 4 người bạn thân quen hết nhau, chỉ có 2 mối quen ra ngoài. Còn tách riêng {An, Bình} thì họ có tới 4 mối nối với Chi và Dũng, tức là "cắt nhầm chỗ". [tự tính]
</details>

---

### Bài 2 (chạy trọn quy trình PPR + sweep trên chính câu lạc bộ ở Bài 1)
Từ node gốc s = **An**, hãy tìm cụm tốt nhất quanh An bằng PPR + sweep. Không cần tính PPR bằng tay, dùng kết quả đã tính.

<details><summary>💡 Lời giải chi tiết</summary>

**Bước 1. Chạy PPR với teleport = {An}** (β = 0,8, mình tính bằng Python). Điểm PPR:

| Người | An | Chi | Dũng | Bình | Hà | Khoa | Lan |
|---|---|---|---|---|---|---|---|
| Điểm PPR | 0,313 | 0,179 | 0,179 | 0,155 | 0,069 | 0,069 | 0,037 |

Ai gần An thì điểm cao. Chi và Dũng bằng nhau vì vị trí đối xứng. Hà và Khoa cũng bằng nhau.

**Bước 2. Sắp xếp giảm dần:** An, Chi, Dũng, Bình, Hà, Khoa, Lan. (Hai người bằng điểm thì thứ tự nào cũng được, kết quả cuối không đổi.)

**Bước 3. Sweep: thêm dần từng người, tính φ mỗi bước.** Cut là số cạnh ra ngoài, vol là tổng bậc, φ = cut / min(vol, 22 − vol):

| Số node k | Nhóm A_k | Cut | Vol | φ |
|---|---|---|---|---|
| 1 | {An} | 3 | 3 | 3/3 = 1,0 |
| 2 | {An, Chi} | 5 | 7 | 5/7 = 0,714 |
| 3 | {An, Chi, Dũng} | 5 | 11 | 5/11 = 0,455 |
| **4** | **{An, Chi, Dũng, Bình}** | **2** | **14** | **2/8 = 0,25** ← **đáy** |
| 5 | + Hà | 3 | 17 | 3/5 = 0,6 |
| 6 | + Khoa | 2 | 20 | 2/2 = 1,0 |

**Bước 4. Chọn cụm.** φ thấp nhất (đáy) ở k = 4. Cụm của An là **{An, Chi, Dũng, Bình}**, trùng với nhóm bạn thân ở Bài 1. Khi thêm Hà thì φ tăng lại (đã lấn sang nhóm kia).

**Đọc kết quả:** đường cong φ đi xuống rồi lên, chỗ thấp nhất cho cụm tốt nhất (OT p.92: "Local minima of φ(A_i) correspond to good clusters"). Slide dùng cách cập nhật dần: Vol(A_{i+1}) = Vol(A_i) + d_{i+1}; Cut(A_{i+1}) = Cut(A_i) + d_{i+1} − 2·#(cạnh của node mới nối tới A_i) (OT p.93).
</details>

---

### Bài 3 (bài thực tế hoàn chỉnh): gợi ý nhóm "bạn cùng lớp" trên mạng xã hội
**Đề:** Facebook muốn gợi ý nhóm "bạn cùng lớp" cho một sinh viên mới vào, **không muốn chạy trên toàn bộ 3 tỉ người dùng**. Đề xuất giải pháp.

<details><summary>💡 Phương án hoàn chỉnh (viết được vào bài thi)</summary>

**① Bài toán là gì?** Tìm **cộng đồng quanh một người cụ thể** trên đồ thị quen biết khổng lồ. Chỉ quan tâm vùng quanh sinh viên đó, không cần xử lý cả mạng. Đó là bài toán **Personalized PageRank (PPR)** (Ch9).

**② Vì sao PPR mà không dùng PageRank thường hay xem hết bạn của bạn?**
- PageRank thường cho điểm "quan trọng trên toàn mạng", không nói gì về "gần sinh viên này".
- PPR luôn **teleport về s** (sinh viên mới), nên điểm cao = **gần s**: những người bạn của bạn của s, nhiều đường nối tới s.
- Power iteration phải đụng **mọi node** mỗi vòng (3 tỉ node, quá tốn), nên dùng **xấp xỉ bằng push** chỉ chạm vùng quanh s (GR p.19–22).

**③ Các bước:**
1. **Chọn node gốc s:** tài khoản sinh viên mới.
2. **Tính PPR xấp xỉ bằng push** với teleport = {s}: mỗi node giữ điểm ước tính r và phần dư q. Chỉ "đẩy" phần dư của node nào còn dư nhiều (q/d ≥ ε) ra các hàng xóm. Dừng khi không còn node nào đáng đẩy. Chỉ vài nghìn node quanh s được chạm tới.
3. **Sắp xếp** các node đã chạm theo điểm PPR giảm dần.
4. **Sweep:** thêm dần từng node theo thứ tự đó, tính φ(A_k) (Bài 2). Cập nhật dần nên nhanh, tính cả đường cong trong thời gian tuyến tính.
5. **Chọn cụm:** lấy k tại **đáy φ** (cực tiểu cục bộ). Nhóm A_k là nhóm bạn cùng lớp gợi ý.
6. **Hiển thị gợi ý:** loại những người đã là bạn của s, sắp xếp theo điểm PPR, đưa ra top.

**④ Ví dụ nhỏ:** Chạy trên câu lạc bộ 7 người ở Bài 2 với s = An: PPR xếp An, Chi, Dũng, Bình, …, sweep có đáy φ = 0,25 tại k = 4, nên nhóm gợi ý là {Chi, Dũng, Bình} (cùng nhóm bạn thân).

**⑤ Hạn chế:**
- Đáy φ không phải lúc nào cũng rõ ràng; có thể có nhiều đáy (nhiều cộng đồng lồng nhau). Thường chọn đáy sâu nhất hoặc đáy có kích thước hợp lý. [diễn giải của mình]
- Xấp xỉ push có sai số ε (chọn ε nhỏ thì chính xác hơn nhưng chạm nhiều node hơn).
- Quyền riêng tư: gợi ý nhóm dựa trên quan hệ quen biết, cần cho người dùng quyền tắt gợi ý.

*Bài toán là mình đặt theo ví dụ trong ghi chú thầy; các bước theo OT p.90–93 và GR p.19–22.*
</details>

---

### Bài 4 (so sánh PageRank và PPR)
PageRank (Ch8) và PPR khác nhau ở đâu? Cho ví dụ dùng riêng từng loại.

<details><summary>💡 Lời giải chi tiết</summary>

Công thức gần giống nhau: r = β·M·r + (1−β)·**a**. Khác ở **vector teleport a**:
- **PageRank:** a = [1/N, …, 1/N]. Teleport sang **mọi** node với xác suất đều nhau.
- **PPR:** a = [0, …, 1 (tại s), …, 0]. Teleport **chỉ về s**.

| | PageRank | PPR |
|---|---|---|
| Teleport tới | **mọi** node (đều nhau) | **chỉ node s** |
| Trả lời câu hỏi | node nào quan trọng **trên toàn mạng** | node nào **gần/liên quan tới s** |
| Điểm của một node | giống nhau cho mọi người xem | **khác nhau tuỳ s** |
| Ví dụ dùng | xếp hạng web, xếp hạng người ảnh hưởng toàn mạng | gợi ý bạn bè, tìm cộng đồng quanh 1 người |

**Ví dụ đời thường:** PageRank trả lời "ai nổi tiếng nhất mạng xã hội". PPR trả lời "ai nên là bạn của **tôi**" (gần tôi nhất).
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
