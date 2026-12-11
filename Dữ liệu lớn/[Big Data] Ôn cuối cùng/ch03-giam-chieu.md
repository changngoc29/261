# Ch3 – Giảm chiều (PCA, SVD, CUR)

> Ký hiệu nguồn: **[OT p.N]** = slide tổng hợp của thầy `On tap_Big data_English_2026.pdf`; **[C1]** Ch1_Big Data Intro, **[LSH26]** slide3-lsh-2026, **[DR]** slide11-dimred-BK-v3-0104, **[MR]** Chapter 4_MapReduce, **[Spark]** Chapter 4_Spark, **[RS]** slide5-recsys-full-BK-2026, **[CL]** clustering-BK-2025, **[ST]** Data Streaming_Lecture, **[PR]** PageRank_2021, **[GR]** Graph_2024, **[VIZ]** Big Data Visualization_2024. Nhãn: [TỰ TÍNH] mình tính; [ĐOÁN]/[DIỄN GIẢI] suy ra, slide không nói thẳng.


> **Note của Kiên (lời thầy dặn):** Bảo tồn khoảng cách giữa các điểm. PCA, SVD: không hỏi quá kĩ, chủ yếu khái niệm, cách chạy, điểm mạnh/yếu của từng cách.

- Vì sao: curse of dimensionality – "Sparsity of data… Overfitting the model"; lợi ích "Better visualization… Faster and more efficient model" [DR p.3–4]. Giả định: dữ liệu nằm gần không gian con ít chiều [DR p.4].
- PCA: "Find k-dimension projection that best preserves variance"; tính eigenvalue/eigenvector của MᵀM, giữ k vector đầu, chiếu điểm [DR p.20]. PC1 = hướng có phương sai lớn nhất; PC2 trực giao với PC1 [OT p.17].
- SVD: A = U Σ Vᵀ; U: user-to-concept, V: movie-to-concept, Σ: độ mạnh mỗi concept [DR p.31–34; OT p.20]. Giảm chiều = đặt các singular value nhỏ nhất bằng 0 [OT p.23]. Giữ bao nhiêu: "keep 80-90% of 'energy' = Σσᵢ²" [DR p.53].
- Mạnh/yếu SVD: "+ Optimal low-rank approximation in terms of Frobenius norm"; "- Interpretability problem… - Lack of sparsity: Singular vectors are dense!" [DR p.64]. Chỉ tuyến tính: "SVD is limited to linear projections" → phi tuyến dùng Isomap [DR p.76].
- CUR: chọn cột/hàng thật của A. "+ Easy interpretation… + Sparse basis; - Duplicate columns and rows" [DR p.71]. SVD: dày nhưng nhỏ; CUR: thưa nhưng lớn hơn [OT p.27].
- Power iteration để tìm eigenvector [OT p.18; DR p.22].

---
[⬅ Mục lục](README.md)
