# Ch10 – Trực quan hoá dữ liệu lớn

> [!TIP]
> **Một câu:** Màn hình chỉ có khoảng **2 triệu pixel** mà dữ liệu có **hàng tỉ dòng**. Trực quan hoá big data là **gom, lọc, truy vấn, khai phá trước rồi mới vẽ**, để người xem hiểu được và ra quyết định.
>
> **Thầy dặn:** ứng dụng, **truy vấn (query)**, **data mining**.

## 1. Hiểu bằng ví dụ đời thường
Vẽ vị trí của **200.000 chuyến xe công nghệ** trong một buổi sáng lên bản đồ: chấm nào cũng vẽ thì thành **một mảng đen**, không thấy gì. Gom thành ô và tô màu theo **mật độ** thì thấy ngay chỗ nào đông.

![aggregation](images/ch10_aggregation.png)

"Squeezing millions and even billions of records into million pixels (1600 X 1200 = 2 million pixels)" (VIZ p.59).

## 2. Thầy muốn bạn nắm

### 2.1 Ba thách thức (VIZ p.60, hình)
| Thách thức | Câu hỏi trên slide |
|---|---|
| **Visual clutter** (rối mắt) | tránh chồng chéo, cắt nhau thế nào? |
| **Performance** (hiệu năng) | vẽ dữ liệu khổng lồ **thời gian thực** thế nào? |
| **Limited cognition** (giới hạn nhận thức) | người xem hiểu sao nổi khi thông tin quá nhiều? |

### 2.2 Mô hình tham chiếu: data mining và query nằm ở đâu? (VIZ p.72–74, hình)
```mermaid
flowchart LR
  R["Raw data"] -->|"<b>Data mining</b><br/>lọc, phân cụm, tóm tắt"| A["Abstract data"]
  A -->|"Encoding & layout<br/>(chọn kiểu biểu đồ)"| V["Visual form"]
  V -->|Rendering| W["View"]
  W --> U(("👤 Người dùng"))
  U -.->|"tương tác:<br/><b>query</b>, lọc, phóng to"| A
```
- **Data mining** đứng **trước** khâu vẽ: biến dữ liệu thô thành dữ liệu đã cô đọng (VIZ p.73–74). Slide chốt: "Analysis + Visualisation + Interaction" (VIZ p.74).
- **Query based visualization**: người dùng gửi **truy vấn** → REST API → **Query engine** → Database, chỉ lấy đúng phần cần vẽ (VIZ p.72).

### 2.3 Sáu kỹ thuật (OT p.99)
| # | Kỹ thuật | Ý chính (mình diễn giải từ hình slide) | Ví dụ |
|---|---|---|---|
| 1 | **Pixel oriented** | mỗi giá trị = **1 pixel màu**, nhét được nhiều dữ liệu nhất (VIZ p.61) | 10.000 dòng × 6 cột thành 6 ô màu |
| 2 | **Aggregation & LOD** | gom thành cây: **roll up** xem tổng quan, **drill down** xem chi tiết (VIZ p.63) | bản đồ: quốc gia → tỉnh → quận |
| 3 | **Distortion** | **phóng to chỗ quan trọng**, thu nhỏ phần còn lại (VIZ p.66) | sơ đồ metro, kính lúp fisheye |
| 4 | **Clutter reduction** | **lấy mẫu** (sampling), **sắp xếp lại** trục để bớt rối (VIZ p.68) | parallel coordinates bớt đường |
| 5 | **Query based** | chỉ truy vấn và vẽ phần người dùng hỏi (VIZ p.72) | dashboard có bộ lọc ngày, khu vực |
| 6 | **GPU / GPGPU** | dùng **card đồ hoạ tính song song** để vẽ kịp thời gian thực (OT p.99, chỉ có tên) | bản đồ hàng triệu điểm mượt |

### 2.4 Nguyên tắc vẽ đúng (Tufte, VIZ p.29–40)
- Biểu đồ phải **kể một câu chuyện**, **không nói dối** (Lie Factor), **càng đơn giản càng tốt**.
- **"Never use 3D!"** (VIZ p.39). Tránh **chartjunk** (trang trí thừa) (VIZ p.40).
- Ít số liệu thì **bảng tốt hơn biểu đồ** (VIZ p.34).

## 3. Bài tập có ngữ cảnh

> [!TIP]
> **Công thức trả lời mọi bài Ch10:** dữ liệu quá nhiều để vẽ hết → (1) **khai phá/tóm tắt trước** (data mining, aggregation), (2) **chỉ truy vấn phần đang xem** (query based), (3) nếu cần mượt thì dùng **GPU**, (4) vẽ **đơn giản, không 3D**.

### Bài 1 (chọn kỹ thuật hoàn chỉnh): dashboard xe buýt TP.HCM
Sở GTVT TP.HCM muốn dashboard theo dõi **GPS của hàng nghìn xe buýt, cập nhật mỗi 10 giây**. Lãnh đạo xem toàn thành phố, nhân viên điều độ cần xem chi tiết từng tuyến. Đề xuất giải pháp.

<details><summary>💡 Phương án hoàn chỉnh (viết được vào bài thi)</summary>

**① Bài toán là gì?** Hàng nghìn xe × cập nhật mỗi 10 giây = rất nhiều điểm thay đổi liên tục (**Volume + Velocity**). Hai nhóm người dùng cần mức chi tiết khác nhau. Vẽ mọi xe lên một bản đồ thì thành **một mảng chấm chồng lên nhau** (**visual clutter**) và người xem không đọc nổi (**limited cognition**) (VIZ p.60).

**② Chọn kỹ thuật và vì sao:**
- **Aggregation & LOD (VIZ p.63):** cấp thành phố chỉ hiện **mật độ xe theo quận** (roll up). Bấm vào quận thì **drill down** xuống tuyến, rồi xuống từng xe. Giống bản đồ: quốc gia → tỉnh → quận. Lãnh đạo xem tổng quan, điều độ xem chi tiết.
- **Query based (VIZ p.72):** người xem chọn tuyến/giờ thì chỉ **truy vấn đúng phần đó** từ cơ sở dữ liệu rồi vẽ, không tải hết toàn bộ xe.
- **GPU (OT p.99):** vẽ hàng nghìn điểm di chuyển mượt theo thời gian thực nhờ tính song song của card đồ hoạ.

**③ Luồng:**
1. GPS xe → **Kafka** → **Spark Streaming** (kiến trúc Ch7) → in-memory store.
2. **Bước tổng hợp:** Spark đếm số xe mỗi quận (và tính tốc độ trung bình) mỗi 10 giây = dữ liệu đã cô đọng (**Abstract data**, VIZ p.73–74).
3. Dashboard cấp thành phố vẽ bản đồ nhiệt theo quận (từ dữ liệu cô đọng).
4. Điều độ bấm tuyến 56 → gửi truy vấn "tuyến 56, 10 phút gần nhất" → vẽ các xe của tuyến đó.

**④ Ví dụ số (tự đặt):** 3.000 xe × 6 cập nhật/phút = 18.000 điểm/phút. Gom theo 24 quận chỉ còn **24 ô** màu mỗi 10 giây. Một tuyến có 40 xe thì khi drill down chỉ vẽ 40 chấm. Màn hình nhẹ nhàng thay vì 3.000 chấm chồng nhau.

**⑤ Hạn chế / đánh đổi:**
- Gom theo quận làm **mất chi tiết**: xe nào đang đứng yên một chỗ không thấy ở cấp thành phố. Bù lại bằng cảnh báo riêng (ví dụ xe đứng > 5 phút).
- GPS có sai số, mất tín hiệu trong hầm (**Veracity**).
- Dữ liệu vị trí xe và tài xế nên được bảo mật.

*Con số xe buýt là ví dụ tự đặt. Kỹ thuật theo VIZ p.60–74, OT p.99.*
</details>

---

### Bài 2 (data mining trước khi vẽ): 5 triệu hồ sơ bệnh viện
Bệnh viện có 5 triệu hồ sơ khám, muốn **một hình cho ban giám đốc thấy "các nhóm bệnh nhân chính"**. Vẽ hết 5 triệu điểm được không? Làm sao?

<details><summary>💡 Lời giải chi tiết</summary>

**Không được.** Vẽ 5 triệu điểm lên màn hình chỉ có ~2 triệu pixel thì chồng chéo thành một mảng đặc, người xem không nhìn ra gì (VIZ p.59–60: visual clutter và limited cognition).

**Làm đúng: khai phá dữ liệu trước, rồi mới vẽ.** Theo mô hình **Raw data → Data mining → Abstract data → Visual form → View** (VIZ p.72–74):
1. **Giảm chiều** (Ch3): mỗi hồ sơ có hàng trăm chỉ số, nén còn vài chiều bằng PCA/SVD.
2. **Phân cụm** (Ch6): chạy k-means chia 5 triệu bệnh nhân thành, ví dụ, 6 nhóm.
3. **Cô đọng:** mỗi nhóm chỉ giữ **tâm cụm + số lượng bệnh nhân + vài thống kê** (tuổi trung bình, bệnh nền chủ yếu). Từ 5 triệu điểm còn **6 điểm**.
4. **Vẽ:** biểu đồ bong bóng (bong bóng to = nhiều bệnh nhân, vị trí = tâm cụm). Cho phép bấm vào nhóm để xem chi tiết (**query**).

**Ví dụ:** nhóm 1 "trung niên có bệnh tim mạch" 1,2 triệu người; nhóm 2 "trẻ em nhiễm trùng hô hấp" 0,8 triệu người, … Ban giám đốc nhìn 6 bong bóng hiểu ngay thay vì 5 triệu chấm.

Slide chốt: "Analysis + Visualisation + Interaction" (VIZ p.74).
</details>

---

### Bài 3 (bắt lỗi biểu đồ)
Báo cáo doanh thu dùng **biểu đồ tròn 3D** nhiều màu cho 3 con số. Góp ý?

<details><summary>💡 Lời giải chi tiết</summary>

**Ba lỗi và cách sửa:**
1. **3D làm méo tỉ lệ:** miếng ở phía trước trông to hơn thực tế. Slide: "Never use 3D!" (VIZ p.39). → Dùng 2D.
2. **Chỉ 3 con số thì không cần biểu đồ:** **bảng** hoặc biểu đồ cột đơn giản rõ hơn (VIZ p.34: ít số liệu thì bảng tốt hơn biểu đồ).
3. **Màu mè, trang trí thừa (chartjunk):** làm người xem phân tâm khỏi dữ liệu (VIZ p.40). → Ít màu, ghi số trực tiếp lên hình.

**Nguyên tắc chung (Tufte, VIZ p.29–40):** biểu đồ phải kể một câu chuyện, **không nói dối** (Lie Factor), càng đơn giản càng tốt.
</details>

---

### Bài 4 (hoàn chỉnh): dashboard theo dõi dịch bệnh toàn quốc
**Đề:** Bộ Y tế muốn dashboard theo dõi số ca bệnh truyền nhiễm mỗi ngày của **63 tỉnh thành**, dữ liệu từ hàng nghìn cơ sở y tế. Lãnh đạo cần thấy "chỗ nào đang nóng", còn trạm y tế cần xem chi tiết từng cơ sở. Đề xuất cách trực quan hoá.

<details><summary>💡 Phương án hoàn chỉnh</summary>

**① Bài toán:** nhiều dữ liệu, nhiều tầng người xem (quốc gia, tỉnh, cơ sở). Vẽ tất cả cơ sở cùng lúc thì rối (**clutter**) và chậm (**performance**).

**② Kỹ thuật và vì sao:**
- **Aggregation & LOD (VIZ p.63):** quốc gia → tỉnh → quận → cơ sở. Cấp quốc gia chỉ hiện **bản đồ nhiệt 63 ô** (số ca trên 100.000 dân). Bấm vào tỉnh thì drill down.
- **Query based (VIZ p.72):** chọn bệnh, khoảng ngày, tỉnh thì chỉ truy vấn và vẽ phần đó.
- **Data mining trước khi vẽ (VIZ p.73–74):** tính sẵn chỉ số tăng ca so với tuần trước, gắn cờ "đang nóng" khi tăng bất thường (có thể dùng k-means hoặc ngưỡng).

**③ Luồng:** dữ liệu từ cơ sở → Kafka/Spark Streaming tổng hợp theo ngày và tỉnh (Ch7) → kho dữ liệu → dashboard với bộ lọc bệnh/ngày → vẽ bản đồ nhiệt và biểu đồ đường theo thời gian.

**④ Ví dụ:** bản đồ cả nước tô màu theo "tăng ca so với tuần trước". Tỉnh An Giang đỏ đậm → bấm vào → xem theo huyện → bấm vào huyện → danh sách cơ sở và số ca. Mỗi lúc người xem chỉ nhìn vài chục đối tượng, không phải hàng nghìn.

**⑤ Hạn chế:** gom theo tỉnh có thể che một ổ dịch nhỏ trong tỉnh, nên cần cảnh báo riêng cấp huyện; dữ liệu y tế nhạy cảm nên chỉ hiển thị số liệu tổng hợp.

*Bài toán là ví dụ mình đặt, phù hợp phần ứng dụng y tế ở file 12; kỹ thuật theo VIZ p.60–74.*
</details>

---

<sub>Ký hiệu nguồn (OT = slide ôn tập của thầy, các chữ khác): xem [README](README.md#ký-hiệu-nguồn). [tự tính] = mình tự tính; [diễn giải] = slide không nói thẳng.</sub>

<details>
<summary>📄 Trích nguyên văn từ slide (để kiểm chứng)</summary>

> Ký hiệu nguồn: **[OT p.N]** = slide tổng hợp của thầy `On tap_Big data_English_2026.pdf`; **[C1]** Ch1_Big Data Intro, **[LSH26]** slide3-lsh-2026, **[DR]** slide11-dimred-BK-v3-0104, **[MR]** Chapter 4_MapReduce, **[Spark]** Chapter 4_Spark, **[RS]** slide5-recsys-full-BK-2026, **[CL]** clustering-BK-2025, **[ST]** Data Streaming_Lecture, **[PR]** PageRank_2021, **[GR]** Graph_2024, **[VIZ]** Big Data Visualization_2024. Nhãn: [TỰ TÍNH] mình tính; [ĐOÁN]/[DIỄN GIẢI] suy ra, slide không nói thẳng.


> **Note của Kiên (lời thầy dặn):** Hỏi về ứng dụng trong big data, thực hiện câu query, data mining…

- 6 kĩ thuật: "1. Pixel Oriented 2. Aggregation & Level of Details (LOD) 3. Distortion 4. Clutter Reduction 5. Query based 6. Parallel Computing via GPU or GPGPU" [OT p.99].
- Từ hình [VIZ] (mình nhìn ảnh): Pixel-oriented: mỗi giá trị = 1 pixel, sắp theo độ quan tâm (p.61); Aggregation/LOD: cây gộp, "Roll up / Drill down" (p.63); Distortion: bản đồ tàu điện kéo giãn vùng trung tâm (p.66); Clutter reduction: sampling, reordering (p.68); Query based: Database → Query Engine → REST API → view (p.72).
- Thách thức: "Squeezing millions and even billions of records into million pixels (1600 X 1200 = 2 million pixels)" [VIZ p.59].
- Nguyên tắc biểu đồ (Tufte): kể chuyện, trung thực (lie factor ≈ 1), tối giản (data-ink ratio); tránh 3D, chartjunk [VIZ p.29–43].

</details>

---

[⬅ CH09 PPR](ch09-graph-ppr.md) · [📚 Mục lục](README.md)
