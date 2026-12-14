# Ch4 – MapReduce & Spark

> [!TIP]
> **Một câu:** Dữ liệu quá lớn cho 1 máy, nên chia cho nhiều máy cùng làm. **Map** biến từng mẩu dữ liệu thành cặp (key, value); **Reduce** gom các value cùng key lại thành kết quả.
>
> **Thầy dặn:** chắc chắn có **1 bài MapReduce**. Mẹo: **nghĩ Reduce trước** (đầu ra cần gì?), rồi mới nghĩ Map phải phát ra key gì.

## 1. Hiểu bằng ví dụ đời thường
Đếm phiếu bầu cả nước:
- **Map:** mỗi điểm bầu tự đếm, ghi ra giấy "(ứng viên A, 1), (ứng viên B, 1)…".
- **Shuffle:** gom hết giấy của **cùng một ứng viên** về cùng một bàn.
- **Reduce:** mỗi bàn cộng lại, ra tổng phiếu của ứng viên đó.

```mermaid
flowchart LR
  subgraph Map
    D1["Đoạn dữ liệu 1"] --> M1["(key, value)…"]
    D2["Đoạn dữ liệu 2"] --> M2["(key, value)…"]
  end
  M1 --> SH{{"Shuffle & Sort<br/>gom theo key"}}
  M2 --> SH
  SH --> R1["Reduce key 1 → kết quả"]
  SH --> R2["Reduce key 2 → kết quả"]
```
Thầy nói gọn: **Map: data → data**, **Reduce: data → kết quả**. Ví dụ đếm xu theo mệnh giá (OT p.31). "All values with the same key are sent to the same reducer", phần còn lại hệ thống tự lo (OT p.32).

## 2. Thầy muốn bạn nắm

### 2.1 Công thức 3 câu hỏi để giải mọi bài MapReduce
| Bước | Tự hỏi | Ví dụ WordCount |
|---|---|---|
| 1. **Reduce trước** | Kết quả cuối là gì, gom theo cái gì? | số lần xuất hiện **mỗi từ**, gom theo từ |
| 2. Key | Vậy Map phải phát ra **key** gì? | key = từ |
| 3. Value | Reduce cần **value** gì để tính? | value = 1, Reduce cộng lại |

### 2.2 Bài "bạn chung" (thầy chắc chắn hỏi kiểu này)
Mạng xã hội sinh viên. Danh sách bạn:

| Người | Bạn bè |
|---|---|
| An | Bình, Chi, Dũng |
| Bình | An, Chi, Dũng |
| Chi | An, Bình |
| Dũng | An, Bình |

**Nghĩ Reduce trước:** muốn biết **cặp (X, Y) có bạn chung nào**, nên key là **cặp (X, Y) sắp theo thứ tự**, value là **danh sách bạn của X** (người đang được xử lý; Map chỉ thấy 1 dòng nên chỉ biết danh sách của X, còn danh sách của Y do chính Y gửi lên cùng bàn khi Map xử lý dòng của Y). Reduce lấy **giao** hai danh sách (OT p.35–37; slide dùng A, B, C, D, ở đây đổi tên cho dễ nhớ).

**Map:** với mỗi người X và mỗi bạn Y của X, phát ra ((X, Y) sắp xếp, danh sách bạn của X).

| Key (sau shuffle) | Các value nhận được | Reduce = giao |
|---|---|---|
| (An, Bình) | {Bình, Chi, Dũng} và {An, Chi, Dũng} | **{Chi, Dũng}** |
| (An, Chi) | {Bình, Chi, Dũng} và {An, Bình} | **{Bình}** |
| (An, Dũng) | {Bình, Chi, Dũng} và {An, Bình} | **{Bình}** |
| (Bình, Chi) | {An, Chi, Dũng} và {An, Bình} | **{An}** |
| (Bình, Dũng) | {An, Chi, Dũng} và {An, Bình} | **{An}** |

<details>
<summary>🔍 Chưa hiểu? Xem từng bước (ví dụ "bàn dán tên cặp")</summary>

Hình dung có nhiều **cái bàn**, mỗi bàn dán nhãn một **cặp tên**. Mỗi người mang danh sách bạn của mình đặt lên các bàn có tên mình. Bạn chung của X và Y = người **có mặt trong cả 2 danh sách**.

**Map: 10 tờ được gửi đi** (khớp cột Map, OT p.37)

| Người gửi | Gửi lên bàn | Nội dung tờ |
|---|---|---|
| An | (An,Bình), (An,Chi), (An,Dũng) | {Bình, Chi, Dũng} |
| Bình | (An,Bình), (Bình,Chi), (Bình,Dũng) | {An, Chi, Dũng} |
| Chi | (An,Chi), (Bình,Chi) | {An, Bình} |
| Dũng | (An,Dũng), (Bình,Dũng) | {An, Bình} |

- **Vì sao sắp tên theo thứ tự?** Không sắp thì An ghi "An–Bình", Bình ghi "Bình–An", thành 2 bàn khác nhau, 2 danh sách không bao giờ gặp.
- **Shuffle:** hệ thống gom các tờ cùng bàn. Mỗi bàn đúng 2 tờ, vì bạn bè là quan hệ 2 chiều.
- **Reduce:** giữ tên có ở cả 2 tờ. Tên của chính 2 người trong cặp tự bị loại (tờ của Bình không có chữ "Bình").

**Nhớ 3 dòng:** Map: (X, Y sắp thứ tự) → bạn của X · Shuffle: mỗi key 2 danh sách · Reduce: lấy giao.
</details>

> [!IMPORTANT]
> Mỗi key nhận **đúng 2 value** (một từ X, một từ Y), vì quan hệ bạn bè là 2 chiều. Đây là chỗ hay bị hỏi.

### 2.3 Combiner: chạy "Reduce mini" ngay tại máy Map để bớt dữ liệu gửi đi
- Combiner là "Mini-reducers that run in memory after the map phase… to reduce network traffic" (OT p.32).
- Chỉ dùng được với phép **distributive**: "Min/Max(), Sum(), Count(), TopK()"; còn "Mean(), Median(), Rank()" thì không (MR p.69).
- **Trung bình** phải gửi (tổng, số lượng) (xem Bài 2; MR p.66).

### 2.4 Spark khác Hadoop MapReduce chỗ nào?
| | Hadoop MapReduce | Spark |
|---|---|---|
| Lưu kết quả trung gian | ghi **ra đĩa** sau mỗi bước | giữ **trong RAM** (RDD) |
| Hợp với | xử lý lô 1 lượt | thuật toán **lặp nhiều vòng** (PageRank, k-means, ML) |
| Tốc độ | chậm hơn khi lặp | nhanh hơn nhiều khi lặp |

(MapReduce: "All intermediate data had to be stored back in the file system" (Spark p.8); RDD "track lineage information… to efficiently reconstruct lost partitions" (Spark p.56).)

## 3. Bài tập có ngữ cảnh

> [!TIP]
> **Cách làm mọi bài MapReduce (học thuộc 4 dòng này):**
> 1. Nhìn **kết quả cuối** cần ra gì → đó là việc của **Reduce**.
> 2. Reduce gộp theo cái gì → cái đó là **key** của Map.
> 3. **Map:** đọc **1 dòng**, phát ra nhiều cặp `(key, value)`. Map không nhìn thấy các dòng khác.
> 4. Giữa Map và Reduce, hệ thống tự **gom mọi value cùng key** về một chỗ (bước shuffle). Mình không viết bước này.

---

### Bài 1 (đếm lượt xem mỗi trang)
Log website, mỗi dòng: `user_id, url, thời_gian`. Cần biết **mỗi trang được xem bao nhiêu lần**.

<details><summary>💡 Lời giải chi tiết</summary>

**Bước 1. Nghĩ Reduce trước.** Kết quả cần: `(trang, số lượt)`. Vậy mỗi nhóm của Reduce là **một trang**, nên **key = url**.

**Bước 2. Viết Map.** Đọc một dòng log, lấy url, phát ra `(url, 1)`. Ý nghĩa: "trang này vừa được xem 1 lần". Các cột user_id, thời_gian không cần nên bỏ.

**Bước 3. Viết Reduce.** Nhận `(url, [1, 1, 1, …])`, cộng lại, phát ra `(url, tổng)`.

**Chạy thử trên số nhỏ.** 5 dòng log chia cho 2 máy:

| Máy | Dòng log | Map phát ra |
|---|---|---|
| 1 | u1, /home | (/home, 1) |
| 1 | u2, /home | (/home, 1) |
| 1 | u1, /shop | (/shop, 1) |
| 2 | u3, /home | (/home, 1) |
| 2 | u2, /shop | (/shop, 1) |

Shuffle gom theo key: `/home → [1,1,1]`, `/shop → [1,1]`. Reduce: **/home = 3, /shop = 2**.

**Bước 4. Combiner (tuỳ chọn, để nhanh hơn).** Mỗi máy cộng gộp trước khi gửi qua mạng: máy 1 gửi `(/home,2), (/shop,1)`, máy 2 gửi `(/home,1), (/shop,1)`. Reduce vẫn cộng ra 3 và 2. Dùng được vì **phép cộng** không phụ thuộc thứ tự hay cách chia nhóm (Sum, Count, Min, Max đều vậy).

[Cách làm theo mô hình trong slide, OT p.34 (WordCount). Số liệu tự đặt.]
</details>

---

### Bài 2 (bẫy combiner: trung bình)
Tính **nhiệt độ trung bình** mỗi thành phố. Máy 1 có 3 số đo của HCM: 80, 90, 100. Máy 2 có 1 số đo của HCM: 100. Một bạn cho combiner tính trung bình tại chỗ, Reduce lại lấy trung bình tiếp. Có đúng không?

<details><summary>💡 Lời giải chi tiết</summary>

**Bước 1. Tính đáp án đúng.** Gom cả 4 số đo: (80 + 90 + 100 + 100) / 4 = **92,5**.

**Bước 2. Chạy theo cách của bạn kia.**
- Máy 1: trung bình của 80, 90, 100 là **90**.
- Máy 2: trung bình của 100 là **100**.
- Reduce lấy trung bình của hai số 90 và 100: (90 + 100)/2 = **95**. Sai, vì 95 ≠ 92,5.

**Bước 3. Vì sao sai?** Máy 1 có **3** số đo, máy 2 chỉ có **1**. Lấy trung bình của hai "trung bình" là coi hai máy nặng ngang nhau, trong khi máy 1 nên "nặng" gấp 3 lần.

**Bước 4. Cách sửa.** Combiner không gửi trung bình mà gửi **(tổng, số lượng)**:
- Máy 1 gửi (270, 3). Máy 2 gửi (100, 1).
- Reduce cộng tổng: 270 + 100 = 370. Cộng số lượng: 3 + 1 = 4. Rồi chia: 370 / 4 = **92,5** ✅.

**Quy tắc:** combiner chỉ dùng trực tiếp cho phép tính mà **gộp từng phần rồi gộp tiếp vẫn ra đúng** (Sum, Count, Min, Max). Trung bình thì không, phải gửi (tổng, số lượng) rồi chia ở bước cuối. Slide có phản ví dụ tương tự: (100, 90) ra 95, gộp với 80 thì sai (MR p.66).
</details>

---

### Bài 3 (gợi ý kết bạn cho Chi) ⭐
Danh sách bạn: An: Bình, Chi, Dũng. Bình: An, Chi, Dũng. Chi: An, Bình. Dũng: An, Bình. Facebook muốn gợi ý "người bạn có thể biết" cho **Chi**. Gợi ý ai? Làm bằng MapReduce thế nào?

<details><summary>💡 Lời giải chi tiết</summary>

**Ý tưởng:** hai người **chưa là bạn** mà có **nhiều bạn chung** thì nên gợi ý cho nhau. Người đứng giữa chính là "bạn chung".

**Bước 1. Nghĩ Reduce trước.** Cần đếm "cặp (a, b) có bao nhiêu bạn chung". Vậy **key = cặp (a, b)**, value = 1, Reduce cộng lại.

**Bước 2. Viết Map.** Đọc dòng của một người P (có danh sách bạn). Với **mọi cặp bạn của P**, phát ra `(cặp, 1)`. Lý do: nếu hai người cùng là bạn của P thì P chính là một bạn chung của họ. (Sắp tên trong cặp theo thứ tự chữ cái để (Chi, Dũng) và (Dũng, Chi) là cùng một key.)

| Người P | Danh sách bạn | Các cặp Map phát ra (value = 1) |
|---|---|---|
| An | Bình, Chi, Dũng | (Bình,Chi), (Bình,Dũng), (Chi,Dũng) |
| Bình | An, Chi, Dũng | (An,Chi), (An,Dũng), (Chi,Dũng) |
| Chi | An, Bình | (An,Bình) |
| Dũng | An, Bình | (An,Bình) |

**Bước 3. Reduce.** Cộng value theo từng cặp, được số bạn chung. Rồi **bỏ các cặp đã là bạn rồi**, vì không gợi ý người đã quen.

| Cặp | Số bạn chung | Đã là bạn? |
|---|---|---|
| (Bình,Chi) | 1 | có → bỏ |
| (Bình,Dũng) | 1 | có → bỏ |
| (An,Chi) | 1 | có → bỏ |
| (An,Dũng) | 1 | có → bỏ |
| (An,Bình) | 2 | có → bỏ |
| **(Chi,Dũng)** | **2** (là An và Bình) | **chưa** → giữ |

**Kết quả:** chỉ còn cặp (Chi, Dũng). Gợi ý **Dũng** cho Chi (và ngược lại). Hai người có 2 bạn chung là An và Bình mà chưa quen nhau.

*Cách làm này là mình tự thiết kế. Slide chỉ ghi "Suggest Friends" cạnh bước Reduce (OT p.37), không giải chi tiết.*
</details>

---

### Bài 4 (bài thực tế, viết được vào bài thi): thống kê vi phạm giao thông
**Đề:** Sở GTVT TP.HCM có log từ gần 2.000 camera, mỗi dòng: `mã_camera, tuyến_đường, loại_vi_phạm, thời_điểm`. Dữ liệu một năm có hàng tỉ dòng, **không nằm vừa trên một máy**. Cần thống kê **số vi phạm theo từng tuyến, từng khung giờ** để biết chỗ nào, lúc nào cần tăng cường CSGT. Đề xuất giải pháp.

<details><summary>💡 Phương án hoàn chỉnh</summary>

**① Đây là bài toán gì?** Dữ liệu rất lớn (**Volume**), chỉ cần **đếm và thống kê**, không cần trả lời ngay từng giây. Đó là bài toán **xử lý lô (batch)**, hợp với **MapReduce** (Ch4).

**② Vì sao chọn MapReduce?** Một máy không đọc nổi hàng tỉ dòng. MapReduce **chia dữ liệu ra nhiều máy**, mỗi máy đọc phần của mình cùng lúc (song song), sau đó gộp kết quả. Việc đếm là việc "dễ chia" nhất.

**③ Thiết kế cụ thể:**
1. **Lưu trữ:** file log được lưu phân tán trên nhiều máy (kiểu HDFS), mỗi máy giữ một phần.
2. **Reduce trước:** kết quả cần `((tuyến, giờ), số vi phạm)`. Vậy **key = (tuyến_đường, giờ)**.
3. **Map:** đọc một dòng log, đổi `thời_điểm` thành giờ (ví dụ 08:37 → "08"), phát ra `((tuyến, giờ), 1)`.
4. **Combiner:** mỗi máy cộng gộp trước (Count phân phối được, như Bài 1) để giảm lượng dữ liệu gửi qua mạng.
5. **Reduce:** nhận `((tuyến, giờ), [1,1,…])`, cộng lại, ghi ra `((tuyến, giờ), tổng)`.

**④ Ví dụ nhỏ (số tự đặt):**

| Dòng log | Map phát ra |
|---|---|
| cam01, Nguyễn Huệ, vượt đèn đỏ, 08:37 | ((Nguyễn Huệ, 08), 1) |
| cam02, Nguyễn Huệ, quá tốc độ, 08:52 | ((Nguyễn Huệ, 08), 1) |
| cam07, Võ Văn Kiệt, đi ngược chiều, 17:10 | ((Võ Văn Kiệt, 17), 1) |

Reduce ra: ((Nguyễn Huệ, 08), 2), ((Võ Văn Kiệt, 17), 1). Sắp xếp giảm dần để thấy "điểm nóng".

**⑤ Hạn chế / đánh đổi:**
- MapReduce chạy **theo lô** (ví dụ mỗi đêm), không báo ngay lúc đang kẹt xe. Cần phản ứng tức thì thì dùng xử lý dòng **Kafka + Spark Streaming** (Ch7).
- Nếu sau này muốn chạy lặp nhiều vòng (ví dụ k-means gom vùng nóng) thì dùng **Spark** vì dữ liệu giữ trong RAM, không ghi đĩa mỗi vòng (Spark p.8).
- Camera mờ/nhận sai biển số làm dữ liệu không đáng tin (**Veracity**), cần lọc trước khi đếm.

*Con số "gần 2.000 camera" lấy từ [Tuổi Trẻ 16/03/2026](https://tuoitre.vn/hon-2-thang-dau-nam-camera-giam-sat-o-tp-hcm-phat-hien-84-500-truong-hop-vi-pham-giao-thong-20260316155002842.htm). Thiết kế MapReduce là mình tự suy ra, báo không nói.*
</details>

---

Bài **bạn chung** (chắc chắn có trong đề) được giải từng bước ở mục 2.2 phía trên.

---

<sub>Ký hiệu nguồn (OT = slide ôn tập của thầy, các chữ khác): xem [README](README.md#ký-hiệu-nguồn). [tự tính] = mình tự tính; [diễn giải] = slide không nói thẳng.</sub>

<details>
<summary>📄 Trích nguyên văn từ slide (để kiểm chứng)</summary>

> Ký hiệu nguồn: **[OT p.N]** = slide tổng hợp của thầy `On tap_Big data_English_2026.pdf`; **[C1]** Ch1_Big Data Intro, **[LSH26]** slide3-lsh-2026, **[DR]** slide11-dimred-BK-v3-0104, **[MR]** Chapter 4_MapReduce, **[Spark]** Chapter 4_Spark, **[RS]** slide5-recsys-full-BK-2026, **[CL]** clustering-BK-2025, **[ST]** Data Streaming_Lecture, **[PR]** PageRank_2021, **[GR]** Graph_2024, **[VIZ]** Big Data Visualization_2024. Nhãn: [TỰ TÍNH] mình tính; [ĐOÁN]/[DIỄN GIẢI] suy ra, slide không nói thẳng.


> **Note của Kiên (lời thầy dặn):** Map là dữ liệu → dữ liệu; Reduce là dữ liệu → kết quả. Khi giải thì nghĩ hàm reduce trước. Có thể ra bài tìm bạn chung. Chắc chắn có 1 bài, đọc kĩ.

- Mô hình: "Map (k1, v1) → <k2, v2>* ; Reduce (k2, list (v2)) → list (v3) (All values with the same key are sent to the same reducer)" [OT p.32; MR p.12]. Ví dụ đếm xu: "Mapper: Categorize coins by their face values; Reducer: Count the coins in each face value in parallel" [MR p.9].
- Combiner = mini-reducer chạy sau map để giảm traffic mạng [OT p.32; MR p.44]. Chỉ dùng được với hàm **distributive**: "Min/Max(), Sum(), Count(), TopK()"; không dùng với "Mean(), Median(), Rank()" [MR p.69]. Trung bình: phải gửi cặp (tổng, số lượng) thay vì trung bình cục bộ; ví dụ sai 87.5 vs đúng 90 [MR p.65–67].
- Các bài mẫu trong slide (có lời giải, nên đọc lại hết):
  - Max nhiệt độ theo năm: Map emit (năm, nhiệt độ); Reduce lấy max [MR p.60–62].
  - Word length distribution: Map emit (length(w), w); Reduce đếm [MR p.70–72].
  - Inverted index + PageRank: Map emit (word, <page_id, rank>); Reduce sort theo rank [MR p.73–76].
  - **Bạn chung (Common Friends)**: Map: với mỗi bạn f của person, emit (<cặp person,f được sắp thứ tự>, **toàn bộ danh sách bạn của person**); Reduce: giao 2 danh sách của cùng cặp [MR p.79–81; OT p.35–37]. Ví dụ A→B,C,D; B→A,C,D … ra (A,B)→C,D [OT p.36–37].
  - Sort theo tần suất: 2 vòng MapReduce, vòng 2 đổi chỗ key/value [MR p.57]; Top-K: "the global top K must be a local top K in any reducer!" [MR p.59].
- HDFS: block, replica; "First replica… local node; Second replica… different rack; Third replica… same rack as the second" [MR p.32]; NameNode giữ metadata, DataNode giữ dữ liệu [MR p.34]. Ý tưởng "Bring Computation to Data" [OT p.30].
- Spark vs MapReduce (Chapter 4_Spark): MapReduce "multiple passes… All intermediate data had to be stored back in the file system" [Spark p.8]; Spark: RDD bất biến, transformations (lazy) vs actions [Spark p.19–29]; WordCount "3 lines of Spark" vs "50+ lines of Java MR" [Spark p.17]; sort 100TB: Hadoop 72 phút/2100 máy vs Spark 23 phút/207 máy [Spark p.18]. [OT] không có phần Spark → xếp ưu tiên thấp hơn.

</details>

---

[⬅ CH03 Giảm chiều](ch03-giam-chieu.md) · [📚 Mục lục](README.md) · [CH05 Recommender ➡](ch05-recommender.md)
