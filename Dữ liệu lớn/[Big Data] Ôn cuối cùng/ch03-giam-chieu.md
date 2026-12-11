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

**Bài 1 (chọn k).** Một rạp phim online chạy SVD trên ma trận khách × phim, ra σ = 12.4, 9.5, 1.3. Nên giữ mấy concept?
<details><summary>💡 Lời giải</summary>

- σ² = 153.76; 90.25; 1.69. Tổng = 245.7.
- Giữ 1 concept: 153.76/245.7 = **62.6%**, chưa đủ 80%.
- Giữ 2 concept: (153.76 + 90.25)/245.7 = **99.3%**, đạt.
- **Giữ k = 2**, bỏ σ = 1.3 (chỉ 0.7%).
</details>

**Bài 2 (chọn phương pháp).** Phòng marketing muốn giảm chiều dữ liệu mua hàng **nhưng phải giải thích được cho sếp** "nhóm này giống những khách hàng cụ thể nào". Chọn SVD hay CUR?
<details><summary>💡 Lời giải</summary>

**CUR.** CUR giữ lại hàng/cột **thật** (khách thật, sản phẩm thật) nên dễ giải thích và thưa (DR p.71). SVD chính xác hơn nhưng các concept là tổ hợp dày đặc, khó nói nghĩa (DR p.64).
</details>

**Bài 3 (giới hạn).** Dữ liệu nằm trên một đường **cong xoắn** (như cuộn giấy). PCA/SVD có giữ được khoảng cách không?
<details><summary>💡 Lời giải</summary>

**Không tốt.** SVD chỉ chiếu **tuyến tính** (lên mặt phẳng). Dữ liệu cong thì dùng phương pháp phi tuyến như **Isomap** (DR p.76).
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
