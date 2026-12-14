# Ch6 – Phân cụm (thầy dặn: tập trung **k-means**)

> [!TIP]
> **Một câu:** Không có nhãn, tự chia dữ liệu thành **k nhóm** sao cho trong nhóm thì gần nhau. k-means làm bằng cách lặp 2 bước: **gán điểm vào tâm gần nhất → dời tâm về trung bình nhóm**, đến khi không đổi.

## 1. Hiểu bằng ví dụ đời thường
Mở 3 cửa hàng tiện lợi cho một khu dân cư:
1. Đặt tạm 3 cửa hàng ở 3 chỗ bất kỳ.
2. Mỗi nhà đi tới cửa hàng **gần nhất**.
3. Dời mỗi cửa hàng về **giữa** những nhà đang tới nó.
4. Lặp lại bước 2–3 đến khi không ai đổi cửa hàng.

Đó chính là k-means.

![kmeans](images/ch06_kmeans.png)

## 2. Thầy muốn bạn nắm

### 2.1 Thuật toán (OT p.60)
```mermaid
flowchart LR
  A["Chọn k<br/>và k tâm ban đầu"] --> B["Gán mỗi điểm<br/>vào tâm gần nhất"]
  B --> C["Tính lại tâm<br/>= trung bình nhóm"]
  C --> D{"Có điểm<br/>đổi nhóm?"}
  D -- có --> B
  D -- không --> E[Dừng]
```

### 2.2 Chọn k thế nào? Phương pháp "khuỷu tay" (elbow)
"Average falls rapidly until right k, then changes little" (OT p.61). Chọn k ở chỗ đường **gãy gập**.

![elbow](images/ch06_elbow.png)

### 2.3 Mạnh/yếu (CL p.31)
| ✅ Mạnh | ❌ Yếu |
|---|---|
| Nhanh: O(t·k·n), t, k nhỏ hơn n rất nhiều | Phải **chọn k trước** |
| Đơn giản, dễ chạy song song (MapReduce-KMeans, CL p.60) | Chỉ dùng khi **tính được trung bình** (không hợp dữ liệu phân loại) |
| | **Nhạy với nhiễu, outlier** |
| | Không tìm được cụm **hình cong, lõm** (non-convex) |
| | Thường dừng ở **tối ưu cục bộ**, phụ thuộc tâm ban đầu |

Dữ liệu quá lớn không vừa RAM thì dùng biến thể **BFR** (CL p.40–41). Cụm hình dạng lạ thì dùng **CURE** (CL p.54). Chỉ cần biết tên và lý do.

## 3. Bài tập có ngữ cảnh

> [!TIP]
> **Mỗi vòng k-means làm đúng 2 việc:** (1) **gán** mỗi điểm về tâm **gần nhất**; (2) **dời tâm** về trung bình của nhóm. Điểm "đổi nhóm" là điểm mà sau khi tâm dời, tâm kia trở nên gần hơn. Hết điểm đổi nhóm thì dừng.

### Bài 1 (chạy tay, 1 chiều)
Ngân hàng chia 7 khách theo **chi tiêu thẻ mỗi tháng (triệu đồng)**: 1, 2, 3, 8, 9, 10, 25. Chạy k-means với k = 2, tâm ban đầu 1 và 2.

<details><summary>💡 Lời giải chi tiết</summary>

Khoảng cách giữa hai số là **hiệu tuyệt đối** |a − b|. Điểm nào gần tâm nào hơn thì về nhóm đó.

**Vòng 1** (tâm 1 và 2):

| Điểm | Cách tâm 1 | Cách tâm 2 | Về |
|---|---|---|---|
| 1 | 0 | 1 | nhóm tâm 1 |
| 2 | 1 | 0 | nhóm tâm 2 |
| 3 | 2 | **1** | nhóm tâm 2 |
| 8, 9, 10, 25 | xa hơn | gần hơn | nhóm tâm 2 |

Nhóm 1 = {1}, nhóm 2 = {2, 3, 8, 9, 10, 25}. **Tâm mới:** nhóm 1 → 1; nhóm 2 → (2+3+8+9+10+25)/6 = 57/6 = **9,5**.

**Vòng 2** (tâm 1 và 9,5). Tâm 2 đã dịch sang 9,5 nên có điểm **đổi nhóm**:

| Điểm | Cách tâm 1 | Cách tâm 9,5 | Về |
|---|---|---|---|
| 2 | **1** | 7,5 | nhóm 1 (đổi) |
| 3 | **2** | 6,5 | nhóm 1 (đổi) |
| 8 | 7 | **1,5** | nhóm 2 |

Nhóm 1 = {1, 2, 3}, nhóm 2 = {8, 9, 10, 25}. **Tâm mới:** (1+2+3)/3 = **2**; (8+9+10+25)/4 = **13**.

**Vòng 3** (tâm 2 và 13). Kiểm tra điểm sát ranh giới: điểm 8 cách tâm 2 là 6 và cách tâm 13 là **5** → vẫn nhóm 2. Điểm 3 cách tâm 2 là 1, tâm 13 là 10 → vẫn nhóm 1. Không ai đổi nhóm → **dừng**.

**Kết quả:** nhóm "chi ít" (1, 2, 3, tâm 2) và nhóm "chi nhiều" (8, 9, 10, 25, tâm 13).

**Nhận xét (hay hỏi):** khách 25 triệu là **outlier**, kéo tâm nhóm 2 lên 13 dù ba người còn lại chỉ chi 8–10. Tâm 13 không đại diện cho ai thật. Đúng điểm yếu "Unable to handle noisy data and outliers" (CL p.31). [Số liệu tự đặt, tự tính.]
</details>

---

### Bài 2 (chọn k bằng khuỷu tay)
Chạy k-means với k = 1…6 trên dữ liệu khách hàng, đo **khoảng cách trung bình từ điểm tới tâm** (càng nhỏ càng tốt): k=1: 12; k=2: 7; k=3: 3,5; k=4: 3,0; k=5: 2,8; k=6: 2,7. Chọn k mấy? Vì sao không chọn k = 6 vì khoảng cách nhỏ nhất?

<details><summary>💡 Lời giải chi tiết</summary>

**Đọc từng bước giảm** (số liệu tự đặt):
- k: 1→2 giảm 12→7 (giảm **5**).
- k: 2→3 giảm 7→3,5 (giảm **3,5**).
- k: 3→4 giảm 3,5→3,0 (giảm chỉ 0,5).
- k: 4→5 giảm 0,2. k: 5→6 giảm 0,1.

Từ k = 3 trở đi, thêm nhóm gần như không cải thiện gì. Đồ thị bị **gập ở k = 3**, giống cái "khuỷu tay". Slide: "Average falls rapidly until right k, then changes little" (OT p.61).

**Chọn k = 3.**

**Vì sao không chọn k = 6 (hoặc k = số khách)?** Khoảng cách luôn giảm khi k tăng (nếu k = n thì mỗi khách một nhóm, khoảng cách bằng 0) nhưng nhóm vô nghĩa, không còn "nhóm khách hàng" nào để marketing. Slide gọi là "Too many: little improvement" (OT p.61).
</details>

---

### Bài 3 (bài trong slide, CL p.75: Manhattan)
8 điểm: P1(1,10) P2(2,10) P3(2,8) P4(1,9) P5(7,10) P6(10,10) P7(8,7) P8(9,9). k = 2, khoảng cách **Manhattan**, tâm ban đầu P5 và P7, chạy 2 vòng.

<details><summary>💡 Lời giải chi tiết</summary>

**Manhattan** = |x₁ − x₂| + |y₁ − y₂| (đi theo ô bàn cờ, như đi bộ trong khu phố vuông vức, không đi đường chéo).

**Vòng 1** (tâm 1 = P5(7,10), tâm 2 = P7(8,7)). Với mỗi điểm tính khoảng cách tới 2 tâm:

| Điểm | Cách P5 | Cách P7 | Về |
|---|---|---|---|
| P1 (1,10) | 6 + 0 = 6 | 7 + 3 = 10 | tâm 1 |
| P2 (2,10) | 5 + 0 = 5 | 6 + 3 = 9 | tâm 1 |
| P3 (2,8) | 5 + 2 = **7** | 6 + 1 = **7** | **hoà** |
| P4 (1,9) | 6 + 1 = 7 | 7 + 2 = 9 | tâm 1 |
| P5 (7,10) | 0 | 1 + 3 = 4 | tâm 1 |
| P6 (10,10) | 3 + 0 = 3 | 2 + 3 = 5 | tâm 1 |
| P7 (8,7) | 4 | 0 | tâm 2 |
| P8 (9,9) | 2 + 1 = **3** | 1 + 2 = **3** | **hoà** |

**Điểm hoà là gì?** Điểm cách đều hai tâm nên chưa biết xếp nhóm nào. Đề không nói quy tắc, **mình chọn "hoà thì gán vào tâm 1"** (nhớ ghi rõ quy tắc này khi đi thi). [giả định của mình]

Cụm 1 = {P1, P2, P3, P4, P5, P6, P8}, cụm 2 = {P7}.
**Tâm mới (trung bình):**
- Cụm 1: x = (1+2+2+1+7+10+9)/7 = 32/7 ≈ 4,57; y = (10+10+8+9+10+10+9)/7 = 66/7 ≈ 9,43 → **(4,57; 9,43)**.
- Cụm 2: **(8, 7)**.

**Vòng 2** (tâm (4,57; 9,43) và (8,7)). Các điểm chính:
- P1: 3,57+0,57 = 4,14 (tâm 1) so với 7+3 = 10 (tâm 2) → cụm 1.
- P3: 2,57+1,43 = 4 so với 6+1 = 7 → cụm 1.
- P5 (7,10): 2,43+0,57 = 3 so với 1+3 = 4 → cụm 1.
- **P6 (10,10): 5,43+0,57 = 6 so với 2+3 = 5 → cụm 2** (đổi nhóm).
- **P8 (9,9): 4,43+0,43 = 4,86 so với 1+2 = 3 → cụm 2** (đổi nhóm).
- P7 → cụm 2.

Cụm 1 = {P1, P2, P3, P4, P5}, cụm 2 = {P6, P7, P8}.
**Tâm mới:** cụm 1: (2,6; 9,4); cụm 2: (9; 8,67).

**(Nếu chạy tiếp vòng 3):** P5 cách tâm cụm 1 (2,6; 9,4) là 4,4+0,6 = 5, cách tâm cụm 2 (9; 8,67) là 2+1,33 = 3,33 → P5 **đổi sang cụm 2**. Kết quả ổn định: {P1–P4} và {P5–P8}. [tự tính, đã kiểm tra lại]

> [!WARNING]
> Có điểm hoà nên đi thi nhớ **ghi rõ quy tắc hoà mình chọn**.
</details>

---

### Bài 4 (bài thực tế hoàn chỉnh): phân khúc khách hàng ngân hàng
**Đề:** Một ngân hàng có 5 triệu khách thẻ. Mỗi khách có: tổng chi tiêu tháng, số giao dịch tháng, số dư trung bình. Ngân hàng chưa có nhãn nào (chưa biết khách thuộc nhóm nào). Đề xuất cách chia khách thành các nhóm để làm khuyến mãi phù hợp.

<details><summary>💡 Phương án hoàn chỉnh (viết được vào bài thi)</summary>

**① Bài toán là gì?** Chia dữ liệu thành nhóm **khi không có nhãn**. Đó là bài toán **phân cụm**, dùng **k-means** (Ch6).

**② Vì sao k-means?** Đơn giản, nhanh: độ phức tạp O(t·k·n), chạy được trên dữ liệu lớn và dễ song song bằng MapReduce (CL p.31, p.60). Khách có số đo (chi tiêu, số giao dịch) nên **tính được trung bình**, đúng điều kiện dùng k-means.

**③ Các bước:**
1. **Chọn đặc trưng:** chi tiêu tháng, số giao dịch, số dư. Mỗi khách là một điểm 3 chiều.
2. **Chuẩn hoá thang đo:** nếu chi tiêu tính bằng triệu đồng (hàng chục) mà số giao dịch chỉ vài chục thì đặc trưng có số lớn sẽ lấn át khoảng cách. Đưa các đặc trưng về cùng thang (ví dụ trừ trung bình rồi chia độ lệch chuẩn). [kiến thức chung của mình]
3. **Chọn k bằng elbow:** chạy k = 2…10, vẽ khoảng cách trung bình theo k, chọn k ở chỗ đồ thị gãy (Bài 2), ví dụ k = 4.
4. **Chạy k-means:** chọn k tâm ban đầu, lặp gán điểm → dời tâm đến khi ổn định (Bài 1). Với 5 triệu khách chạy bằng MapReduce: Map gán mỗi khách vào tâm gần nhất, Reduce tính tâm mới.
5. **Diễn giải nhóm:** nhìn tâm mỗi nhóm để đặt tên, ví dụ "chi ít, giao dịch ít", "chi nhiều, ít giao dịch", "trẻ năng động nhiều giao dịch nhỏ".
6. **Hành động:** mỗi nhóm một chương trình (hoàn tiền, ưu đãi lãi suất, nhắc tiết kiệm).

**④ Hạn chế:**
- **Outlier** (Bài 1: khách 25 triệu) kéo tâm lệch → cần loại hoặc tách khách quá lớn trước khi chạy.
- **Phải chọn k** trước, và kết quả phụ thuộc tâm ban đầu (có thể dừng ở nghiệm cục bộ) → chạy vài lần khác nhau.
- Chỉ hợp cụm hình tròn đều; cụm hình cong cần CURE (CL p.54). Dữ liệu quá lớn không vừa RAM thì dùng BFR (CL p.40–41).

*Bài toán này là mình tự đặt; các bước dựa trên OT p.60–61 và CL p.31.*
</details>

Muốn đọc kỹ hơn (hierarchical, BFR, CURE): [ch06-clustering-chi-tiet.md](ch06-clustering-chi-tiet.md).

---

<sub>Ký hiệu nguồn (OT = slide ôn tập của thầy, các chữ khác): xem [README](README.md#ký-hiệu-nguồn). [tự tính] = mình tự tính; [diễn giải] = slide không nói thẳng.</sub>

<details>
<summary>📄 Trích nguyên văn từ slide (để kiểm chứng)</summary>

> Ký hiệu nguồn: **[OT p.N]** = slide tổng hợp của thầy `On tap_Big data_English_2026.pdf`; **[C1]** Ch1_Big Data Intro, **[LSH26]** slide3-lsh-2026, **[DR]** slide11-dimred-BK-v3-0104, **[MR]** Chapter 4_MapReduce, **[Spark]** Chapter 4_Spark, **[RS]** slide5-recsys-full-BK-2026, **[CL]** clustering-BK-2025, **[ST]** Data Streaming_Lecture, **[PR]** PageRank_2021, **[GR]** Graph_2024, **[VIZ]** Big Data Visualization_2024. Nhãn: [TỰ TÍNH] mình tính; [ĐOÁN]/[DIỄN GIẢI] suy ra, slide không nói thẳng.


> **Note của Kiên (lời thầy dặn):** Quan trọng, tập trung vào k-means.

Chi tiết (trích C25, trang `tr.X`) ở [ch06-clustering-chi-tiet.md](ch06-clustering-chi-tiet.md). Lõi:
- K-means: chọn k → gán điểm vào centroid gần nhất → cập nhật centroid → lặp đến hội tụ [OT p.60; CL tr.27].
- Chọn k: thử nhiều k, khoảng cách trung bình tới centroid "falls rapidly until right k, then changes little" (elbow) [OT p.61]. Silhouette [CL tr.37].
- Ưu/nhược: O(tkn); local optimum; cần biết k; nhạy outlier; không hợp cụm non-convex [CL tr.31, theo tóm tắt].
- Euclid dùng centroid; không-Euclid dùng clustroid [OT p.57; CL tr.20–21]. Hierarchical: agglomerative vs divisive [OT p.54].
- Lỗi slide cần nhớ: [CL tr.52] 98% (thường 99.7%); [CL tr.63] 73,000 nhưng tính ra 73,600 (theo tóm tắt).

</details>

---

[⬅ CH05 Recommender](ch05-recommender.md) · [📚 Mục lục](README.md) · [CH07 Streaming ➡](ch07-data-streaming.md)
