# Ch8 – PageRank

> [!TIP]
> **Một câu:** Trang web **quan trọng** nếu được **nhiều trang quan trọng khác** trỏ tới. Tính bằng cách cho một "người lướt web ngẫu nhiên" bấm link mãi mãi, đếm xem họ ở trang nào nhiều nhất.
>
> **Thầy dặn:** hiểu ứng dụng, và **dead end + spider trap**.

## 1. Hiểu bằng ví dụ đời thường
Một bài báo khoa học được **nhiều bài báo uy tín** trích dẫn thì uy tín. Được 1 bài trên Nature trích có giá trị hơn 10 bài vô danh trích. PageRank tính đúng ý đó cho trang web: "A 'vote' from an important page is worth more" (OT p.81).

Mô hình **người lướt ngẫu nhiên** (random surfer): bắt đầu ở trang bất kỳ, bấm ngẫu nhiên một link, lặp mãi. PageRank = **xác suất lâu dài** người đó đang ở trang đó (OT p.80).

## 2. Thầy muốn bạn nắm

### 2.1 Cách tính: power iteration (OT p.82–84)
- Ma trận M: nếu trang i có dᵢ link ra và trỏ tới j thì **M[j][i] = 1/dᵢ** (mỗi cột cộng lại = 1).
- Bắt đầu r = [1/N, …, 1/N], lặp **r ← M·r** đến khi gần như không đổi.

<details>
<summary>🔍 Chưa hiểu cách lập phương trình? Xem ví dụ từng bước</summary>

**Mạng ví dụ (mình tự đặt):** A trỏ tới B và C; B trỏ tới C; C trỏ tới A.

**Quy tắc duy nhất:** điểm của một trang = **tổng các phần được chia tới nó**. Mỗi trang chia đều điểm cho các link ra của mình, nên phần nhận từ trang i là rᵢ/dᵢ (dᵢ = số link ra của i) (OT p.81).

**Bước 1: viết phương trình cho từng trang** (hỏi "ai trỏ tới tôi?"):
- A: chỉ C trỏ tới A, C có 1 link ra → **r_A = r_C**
- B: chỉ A trỏ tới B, A có 2 link ra → **r_B = r_A/2**
- C: A trỏ tới C (A có 2 link ra) và B trỏ tới C (B có 1 link ra) → **r_C = r_A/2 + r_B**
- Thêm điều kiện tổng điểm bằng 1: **r_A + r_B + r_C = 1**

**Bước 2: giải bằng đại số (mạng nhỏ thì làm được)**
r_B = r_A/2; r_C = r_A/2 + r_A/2 = r_A. Thế vào tổng: r_A + r_A/2 + r_A = 2.5·r_A = 1, nên **r_A = 0.4, r_B = 0.2, r_C = 0.4**.

**Bước 3: viết gọn thành ma trận.** 3 phương trình trên chính là 3 hàng của **r = M·r**:
- hàng A: r_A = 0·r_A + 0·r_B + 1·r_C
- hàng B: r_B = ½·r_A + 0·r_B + 0·r_C
- hàng C: r_C = ½·r_A + 1·r_B + 0·r_C

**Bước 4: vì sao phải chạy lặp.** Web có hàng tỉ trang, không giải được hệ phương trình bằng tay hay đại số. Nên bắt đầu r = [1/N, ...] rồi lặp r ← M·r đến khi gần như không đổi (power iteration, OT p.84).

**Bước 5: thêm teleport vào phương trình.** Mỗi phương trình thành **r_j = β·(phần chia theo link) + (1−β)/N**. Với β = 0.8, N = 3, (1−β)/N = 0.067:
- r_A = 0.8·r_C + 0.067
- r_B = 0.8·(r_A/2) + 0.067
- r_C = 0.8·(r_A/2 + r_B) + 0.067

Giải ra: r_A ≈ **0.384**, r_B ≈ **0.220**, r_C ≈ **0.396**. [tự tính]
</details>

### 2.2 Hai "bệnh" và cách chữa (OT p.85–87)
```mermaid
flowchart LR
  subgraph DE["🕳️ Dead end"]
    a1[A] --> b1["B<br/>không có link ra"]
  end
  subgraph ST["🕸️ Spider trap"]
    a2[A] --> c2[C]
    c2 --> d2[D]
    d2 --> c2
  end
```
| | **Dead end** | **Spider trap** |
|---|---|---|
| Là gì | trang **không có link ra** | nhóm trang chỉ trỏ **vào nhau** (kể cả tự trỏ mình) |
| Hậu quả | điểm **rò rỉ mất**, tổng < 1 | nhóm đó **hút hết** điểm |
| Đời thường | ngõ cụt, đi vào là kẹt, không đi tiếp được | vòng xoay không lối ra, cứ đi vòng mãi |
| Cách chữa | ở dead end thì **luôn teleport** (xác suất 1) tới trang ngẫu nhiên (PR p.38) | **teleport**: với xác suất 1 − β nhảy tới trang ngẫu nhiên |

**Teleport:** mỗi bước, với xác suất **β** bấm link, với xác suất **1 − β** nhảy tới một trang bất kỳ. β thường **0.8–0.9**, tức trung bình khoảng 5 bước nhảy 1 lần (OT p.86–87).

Phương trình Google: **r = A·r**, với A = β·M + (1 − β)·[1/N] (OT p.87).

<details>
<summary>🔍 Ví dụ số: spider trap, dead end và teleport chữa thế nào</summary>

Mạng 3 trang (mình tự đặt, các số tự tính). Ban đầu mỗi trang 1/3.

**Spider trap:** A → B → C, và C chỉ trỏ vào chính nó.

| Vòng | A | B | C |
|---|---|---|---|
| 0 | 0.333 | 0.333 | 0.333 |
| 1 | 0 | 0.333 | 0.667 |
| 2 | 0 | 0 | **1** |

Điểm của A, B chảy hết vào C và không ra được, C hút 100% (OT p.85).

**Dead end:** A → B → C, C không có link ra.

| Vòng | A | B | C | Tổng |
|---|---|---|---|---|
| 0 | 0.333 | 0.333 | 0.333 | 1 |
| 1 | 0 | 0.333 | 0.333 | 0.667 |
| 2 | 0 | 0 | 0.333 | 0.333 |
| 3 | 0 | 0 | 0 | **0** |

Điểm rò mất, cuối cùng tất cả về 0.

**Teleport chữa cả hai.** Mỗi vòng: điểm mới = β·(phần chia theo link) + (1−β)/N. Với β = 0.8, N = 3 thì (1−β)/N = 0.067.
- *Chữa spider trap:* vòng 1: A = 0.8·0 + 0.067 = 0.067; B = 0.8·0.333 + 0.067 = 0.333; C = 0.8·(0.333 + 0.333) + 0.067 = 0.6. Hội tụ về A = 0.067, B = 0.12, C = 0.813. C vẫn cao nhất nhưng A, B không còn bằng 0 và tổng vẫn bằng 1.
- *Chữa dead end:* ở dead end cho **luôn teleport** (chia đều điểm cho cả N trang) (PR p.38). Với β = 0.8 hội tụ về A ≈ 0.19, B ≈ 0.34, C ≈ 0.47, tổng giữ bằng 1.

**Teleport = mỗi bước, người lướt web với xác suất β bấm link, với xác suất 1−β nhảy tới một trang bất kỳ** (OT p.86). β thường 0.8–0.9, tức trung bình khoảng 5 bước nhảy 1 lần (OT p.87).

**Vì sao cần:** (1) spider trap sẽ hút hết điểm, teleport cho người lướt thoát ra; (2) dead end làm rò điểm, teleport lấp chỗ rò.
</details>

### 2.3 Xem bằng hình
Đồ thị ví dụ trong slide: y → {y, a}, a → {y, m}, m → m (m là **spider trap**).

![pagerank](images/ch08_pagerank.png)

- **Trái:** có teleport β = 0.8, hội tụ về y = 7/33, a = 5/33, m = 21/33. m vẫn cao nhất nhưng không hút hết.
- **Phải:** nếu m là **dead end** (không link ra) và không teleport, tổng điểm rò dần: 1 → 0.67 → 0.5 → 0.42 → 0.33 …

## 3. Bài tập có ngữ cảnh

**Bài 1 (spider trap).** Một nhóm 3 web "SEO bẩn" chỉ trỏ link vào nhau, không trỏ ra ngoài. PageRank thuần (không teleport) sẽ ra sao? Google xử lý thế nào?
<details><summary>💡 Lời giải</summary>

Nhóm đó là **spider trap**: người lướt vào rồi không ra được, lâu dài **hút hết điểm** của cả web (OT p.85). Teleport với xác suất 1 − β (vd 0.2) giúp thoát ra sau vài bước, nên nhóm không chiếm hết được (OT p.86).
</details>

**Bài 2 (tính tay).** Với đồ thị y, a, m ở trên và β = 0.8, tính 1 vòng power iteration từ r₀ = [1/3, 1/3, 1/3].
<details><summary>💡 Lời giải</summary>

A = 0.8·M + 0.2·[1/3]:
- y_mới = 0.8·(½·y + ½·a) + 0.2/3 = 0.8·(1/3) + 0.0667 = **0.333**
- a_mới = 0.8·(½·y) + 0.0667 = 0.1333 + 0.0667 = **0.2**
- m_mới = 0.8·(½·a + m) + 0.0667 = 0.8·0.5 + 0.0667 = **0.467**

Lặp mãi sẽ ra **7/33 ≈ 0.212; 5/33 ≈ 0.152; 21/33 ≈ 0.636**. [tự tính]
</details>

**Bài 3 (ứng dụng ngoài web).** Nêu 2 chỗ dùng ý tưởng PageRank không phải web.
<details><summary>💡 Gợi ý</summary>

- **Xếp hạng bài báo khoa học** theo trích dẫn.
- **Mạng xã hội:** tìm người có ảnh hưởng (được người có ảnh hưởng follow).
- Bản cá nhân hoá (**Personalized PageRank**, Ch9) dùng để **gợi ý** và **tìm cộng đồng**.

[Các ví dụ này là diễn giải của mình; slide Ch8 chỉ nói về web.]
</details>

---

<sub>Ký hiệu nguồn (OT = slide ôn tập của thầy, các chữ khác): xem [README](README.md#ký-hiệu-nguồn). [tự tính] = mình tự tính; [diễn giải] = slide không nói thẳng.</sub>

<details>
<summary>📄 Trích nguyên văn từ slide (để kiểm chứng)</summary>

> Ký hiệu nguồn: **[OT p.N]** = slide tổng hợp của thầy `On tap_Big data_English_2026.pdf`; **[C1]** Ch1_Big Data Intro, **[LSH26]** slide3-lsh-2026, **[DR]** slide11-dimred-BK-v3-0104, **[MR]** Chapter 4_MapReduce, **[Spark]** Chapter 4_Spark, **[RS]** slide5-recsys-full-BK-2026, **[CL]** clustering-BK-2025, **[ST]** Data Streaming_Lecture, **[PR]** PageRank_2021, **[GR]** Graph_2024, **[VIZ]** Big Data Visualization_2024. Nhãn: [TỰ TÍNH] mình tính; [ĐOÁN]/[DIỄN GIẢI] suy ra, slide không nói thẳng.


> **Note của Kiên (lời thầy dặn):** Quan tâm ứng dụng. Chú ý dead end và spider trap.

- Ý chính: "Links as votes… Links from important pages count more. Recursive question!" [OT p.79]. Mô hình lướt web ngẫu nhiên: PageRank = xác suất giới hạn ở mỗi trang [OT p.80]. r = M·r, M cột-ngẫu nhiên, Mⱼᵢ = 1/dᵢ [OT p.82]; giải bằng **power iteration**, r⁽⁰⁾ = 1/N, lặp đến khi |r⁽ᵗ⁺¹⁾−r⁽ᵗ⁾|₁ < ε, ~50 vòng là đủ [OT p.84].
- **Dead end**: trang không có link ra → "importance to leak out". **Spider trap**: mọi link ra nằm trong nhóm → "eventually spider traps absorb all importance" [OT p.85; PR p.34]. Phân biệt cho dễ: dead end làm điểm **rò mất**; spider trap làm điểm **bị hút hết** về nhóm kẹt. Chú ý [PR p.39]: spider trap không làm hỏng toán nhưng điểm không như mong muốn; dead end làm ma trận không còn column-stochastic.
- Giải pháp: teleport. "With prob. β, follow a link at random; With prob. 1-β, jump to some random page; β typically 0.8 to 0.9" [OT p.86]; dead end thì luôn teleport (xác suất 1) [PR p.38]. Google matrix A = βM + (1−β)[1/N] [OT p.87]. Ví dụ β=0.8, dòng y: 7/15 [PR p.42].
- Hạn chế PageRank: thiên về độ phổ biến chung, dễ bị link spam → Topic-specific PR, TrustRank [PR p.55].
- Các số liệu thực nghiệm PageRank/Spark của nhóm (seminar) ở thư mục `pagerank/` của seminar nhóm; không cần cho thi.

</details>

---

[⬅ CH07 Streaming](ch07-data-streaming.md) · [📚 Mục lục](README.md) · [CH09 PPR ➡](ch09-graph-ppr.md)
