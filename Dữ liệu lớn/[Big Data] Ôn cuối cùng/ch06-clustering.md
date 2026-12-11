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

**Bài 1 (chạy tay, 1 chiều).** Ngân hàng chia 7 khách theo **chi tiêu thẻ mỗi tháng (triệu đồng)**: 1, 2, 3, 8, 9, 10, 25. Chạy k-means với k = 2, tâm ban đầu 1 và 2.
<details><summary>💡 Lời giải</summary>

| Vòng | Gán điểm | Tâm mới |
|---|---|---|
| 1 | {1} và {2, 3, 8, 9, 10, 25} | 1 và 57/6 = **9.5** |
| 2 | {1, 2, 3} và {8, 9, 10, 25} | **2** và **13** |
| 3 | không ai đổi nhóm | **dừng** |

Kết quả: nhóm "chi ít" (tâm 2) và nhóm "chi nhiều" (tâm 13).

**Nhận xét:** khách 25 triệu là **outlier**, kéo tâm nhóm 2 lên 13 dù 3 người còn lại chỉ 8–10. Đúng điểm yếu "Unable to handle noisy data and outliers" (CL p.31). [Số liệu tự đặt, tự tính.]
</details>

**Bài 2 (chọn k).** Chạy k = 1…8 cho dữ liệu khách hàng, khoảng cách trung bình tới tâm giảm mạnh đến k = 3 rồi gần như đi ngang. Chọn k mấy? Vì sao không chọn k = 8 cho "khoảng cách nhỏ nhất"?
<details><summary>💡 Lời giải</summary>

Chọn **k = 3** (điểm khuỷu, OT p.61). k càng lớn khoảng cách càng nhỏ (k = n thì bằng 0) nhưng mỗi nhóm vô nghĩa, slide gọi là "Too many: little improvement".
</details>

**Bài 3 (bài trong slide, CL p.75).** 8 điểm: P1(1,10) P2(2,10) P3(2,8) P4(1,9) P5(7,10) P6(10,10) P7(8,7) P8(9,9). k = 2, khoảng cách **Manhattan**, tâm ban đầu P5, P7, chạy 2 vòng.
<details><summary>💡 Lời giải</summary>

Manhattan = |x₁ − x₂| + |y₁ − y₂|.

- **Vòng 1** (tâm P5(7,10), P7(8,7)): khoảng cách tới (P5, P7): P1 (6, 10), P2 (5, 9), P3 (7, 7) **hoà**, P4 (7, 9), P6 (3, 5), P8 (3, 3) **hoà**.
  Nếu hoà thì gán vào tâm 1 *(đề không nói, đây là giả định của mình)*: cụm 1 = {P1, P2, P3, P4, P5, P6, P8}, cụm 2 = {P7}.
  Tâm mới: (4.57, 9.43) và (8, 7).
- **Vòng 2:** cụm 1 = {P1, P2, P3, P4, P5}, cụm 2 = {P6, P7, P8}. Tâm mới: (2.6, 9.4) và (9, 8.67).
- (Chạy thêm vòng 3 thì P5 chuyển sang cụm 2, ra {P1–P4} và {P5–P8}.)

> [!WARNING]
> Có điểm hoà nên đi thi nhớ **ghi rõ quy tắc hoà mình chọn**. [tự tính]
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
