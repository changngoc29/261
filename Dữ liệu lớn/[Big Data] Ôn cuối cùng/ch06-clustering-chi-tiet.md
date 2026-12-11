# Clustering – tóm tắt ôn quiz (CO5135 Dữ liệu lớn)

Nguồn chính: `clustering-BK-2025.pdf` (76 trang, ký hiệu **C25 tr.X**). `slide4-clustering-BK.pdf` (bản 2020, 68 trang, **S4**) là tập con của bản 2025; bản 2025 thêm Silhouette, Bisecting K-means, Distributed/Deep clustering, Min-max normalization.

## 1. Khái niệm
- Cluster: giống nhau trong cụm, khác cụm khác; similarity đo bằng khoảng cách (Euclidean, Cosine, Jaccard, edit distance). Clustering = **unsupervised**, không có lớp định trước. Dùng độc lập hoặc làm tiền xử lý. (C25 tr.4)
- Khó vì nhiều chiều: trong không gian nhiều chiều, hầu hết các cặp điểm có khoảng cách xấp xỉ nhau. (C25 tr.8)
- Data matrix = two modes (n×p); dissimilarity matrix = one mode (n×n, tam giác dưới). (C25 tr.14)

## 2. Hierarchical clustering (C25 tr.17–25)
- Không cần k, nhưng cần điều kiện dừng. Agglomerative (gộp dần, AGNES) vs Divisive (tách dần, DIANA).
- 3 câu hỏi: biểu diễn cụm? đo "gần" giữa cụm? khi nào dừng?
- Euclidean: đại diện = **centroid** (trung bình các điểm); khoảng cách cụm = khoảng cách centroid. (tr.18)
- Non-Euclidean: không có "trung bình" → **clustroid (medoid)** = điểm thật "gần nhất" với các điểm khác, theo: max nhỏ nhất / trung bình nhỏ nhất / tổng bình phương nhỏ nhất. (tr.20–21)
- Nearness: Approach 2 = min khoảng cách giữa 2 điểm thuộc 2 cụm (single link); Approach 3 = cohesion: diameter (max khoảng cách), avg distance, density-based (diameter hoặc avg chia số điểm). (tr.22)
- AGNES: Kaufmann & Rousseeuw 1990, **single-link** + dissimilarity matrix, gộp cặp ít khác biệt nhất, cuối cùng còn 1 cụm. DIANA: ngược lại, cuối cùng mỗi điểm 1 cụm. (tr.23–24)
- Độ phức tạp: naive **O(N³)**; dùng priority queue **O(N² log N)**, vẫn quá đắt với dữ liệu không vừa RAM. (tr.25)

## 3. Partitioning, K-means (C25 tr.26–37)
- k-means (MacQueen'67), k-medoids; CURE = mở rộng cho cụm hình dạng bất kỳ; BFR (Bradley, Fayyad, Reina '98) = biến thể k-means cho dữ liệu lớn trên đĩa. (tr.26)
- K-means: giả định Euclidean; chọn k; khởi tạo (vd. 1 điểm ngẫu nhiên rồi k−1 điểm xa nhất có thể); gán điểm vào centroid gần nhất → cập nhật centroid → gán lại; lặp đến khi hội tụ (điểm không đổi cụm, centroid ổn định). (tr.27)
- Ưu: **O(tkn)**, k,t ≪ n; thường dừng ở **local optimum**. Nhược: cần mean xác định (dữ liệu categorical?), phải biết k trước, nhạy noise/outlier, không hợp cụm **non-convex**. (tr.31)
- Chọn k: **Elbow** – khoảng cách trung bình tới centroid giảm nhanh đến k đúng rồi gần như không đổi. (tr.35–36)
- **Silhouette** (tr.37): s(i) = (b(i) − a(i)) / max{a(i), b(i)}, s(i) = 0 nếu |Ci| = 1 (slide in "Ci = 0", có vẻ lỗi gõ – đoán).
  - a(i) = trung bình khoảng cách từ i tới các điểm cùng cụm (chia |Ci|−1).
  - b(i) = min trên các cụm khác Cj của trung bình khoảng cách từ i tới Cj.
  - Miền [−1, 1], gần 1 = đúng cụm. Score = mean s(i).
- **Bisecting K-means** (tr.38–39): lai divisive + k-means. Bắt đầu 1 cụm → k-means k=2 tách → chọn cụm SSD/SSE lớn nhất (hoặc cụm lớn nhất) tách tiếp → đến khi đủ k* cụm lá.

## 4. BFR (C25 tr.40–53)
- Giả định: cụm phân phối **chuẩn quanh centroid**, Euclidean, độ lệch chuẩn mỗi chiều có thể khác nhau, cụm là **ellipse song song trục (axis-aligned)**. Bộ nhớ O(số cụm), không O(dữ liệu).
- Đọc từng "memory-load". Khởi tạo k centroid: k điểm ngẫu nhiên / cluster tối ưu trên mẫu nhỏ / chọn xa nhất. (tr.41)
- 3 tập (tr.42):
  - **DS (Discard set)**: đủ gần centroid → tóm tắt rồi bỏ.
  - **CS (Compression set)**: nhóm điểm gần nhau nhưng không gần centroid nào → tóm tắt, **chưa gán cụm**.
  - **RS (Retained set)**: điểm cô lập, chờ vào CS.
- Tóm tắt mỗi cụm: **N, SUM, SUMSQ** → **2d + 1** giá trị. Centroid_i = SUM_i/N; Variance_i = SUMSQ_i/N − (SUM_i/N)²; std = căn. Bỏ giả định axis-aligned thì cần ma trận hiệp phương sai d×d → quá lớn. (tr.44–45)
- Xử lý mỗi load (tr.46–47): (1) điểm đủ gần → DS; (2) phân cụm phần còn lại + RS cũ: cụm → CS, điểm lẻ → RS; (3) cập nhật N, SUM, SUMSQ; (4) cân nhắc gộp các CS; (5) vòng cuối: gộp mọi CS và RS vào cụm gần nhất.
- "Đủ gần" (tr.50): Mahalanobis distance < ngưỡng, hoặc likelihood cao thuộc centroid gần nhất.
- **Mahalanobis** (tr.51–52): d(x,c) = √Σ((x_i − c_i)/σ_i)². Điểm lệch 1σ mỗi chiều → MD = √d. Slide: 68% điểm MD ≤ √d, 95% ≤ 2√d, **98%** ≤ 3√d; ngưỡng ví dụ 3√d. (Lưu ý: slide ghi 98%, quy tắc chuẩn thường là 99.7% – nếu quiz hỏi theo slide thì chọn 98%.)
- Gộp 2 CS (tr.53): tính variance của cụm gộp (dùng N, SUM, SUMSQ), gộp nếu dưới ngưỡng.

## 5. CURE – Clustering Using REpresentatives (C25 tr.54–59)
- Khắc phục BFR/k-means (giả định chuẩn, trục cố định). Euclidean, cụm **hình dạng bất kỳ**, dùng **tập điểm đại diện**.
- **2 pass**. Pass 1: lấy mẫu ngẫu nhiên vừa RAM → phân cụm **hierarchical** → mỗi cụm chọn các điểm **phân tán nhất**, dời chúng **~20% về phía centroid** làm representative.
- Pass 2: quét toàn bộ dữ liệu, gán mỗi điểm vào cụm của **representative gần nhất**.

## 6. Distributed / Deep clustering (C25 tr.60–61)
- **MapReduce-KMeans**: Map = gán điểm vào centroid gần nhất; Shuffle = gom theo cụm; Reduce = tính lại centroid; lặp. Ưu: scale tuyến tính. Nhược: kém với cụm hình phức tạp, cần k.
- **DBDC**: DBSCAN trên từng partition cục bộ → lấy representative → phân cụm toàn cục. Ưu: cụm hình bất kỳ, không cần k. Nhược: nhạy tham số mật độ/khoảng cách, khó với mật độ thay đổi.
- **Deep clustering network**: autoencoder + k-means. L = L_r + λ·L_c; L_r = ‖X − X'‖²_F; L_c = ‖Z − C·Sᵀ‖²_F (slide ghi vậy); S ∈ {0,1}^(n×k), mỗi điểm thuộc đúng 1 cụm; tối ưu luân phiên.

## 7. Độ đo và chuẩn hóa (C25 tr.62–72)
- Min-max: v' = (v − min)/(max − min)·(new_max − new_min) + new_min. Ví dụ slide: (73,600 − 12,000)/(98,000 − 12,000) = **0.716** (chữ trên slide ghi 73,000 nhưng tính bằng 73,600). (tr.63)
- Z-score: v' = (v − μ)/σ; ví dụ (73,600 − 54,000)/16,000 = **1.225**. Decimal scaling: v' = v/10^j, j nhỏ nhất để max|v'| < 1. (tr.63)
- Interval: dùng **mean absolute deviation** s_f = (1/n)Σ|x_if − m_f|, z_if = (x_if − m_f)/s_f. S4 tr.56: MAD **robust hơn** std. (C25 tr.64)
- Minkowski: d = (Σ|x_i − y_i|^q)^(1/q); q=1 Manhattan, q=2 Euclidean. Tính chất metric: d ≥ 0, d(i,i)=0, đối xứng, bất đẳng thức tam giác. (tr.65–66)
- Binary (bảng a,b,c,d): **symmetric** → simple matching d = (b+c)/(a+b+c+d); **asymmetric** → Jaccard d = (b+c)/(a+b+c) (bỏ d). Ví dụ: d(Jack,Mary)=0.33, d(Jack,Jim)=0.67, d(Jim,Mary)=0.75 (bỏ Gender vì symmetric, Y/P=1, N=0). (tr.68–69)
- Nominal: d = (p − m)/p, hoặc one-hot thành M biến binary. (tr.70)
- Ordinal: thay bằng rank r ∈ {1..M}, z = (r − 1)/(M − 1), rồi coi như interval. (tr.71)
- Mixed: d(i,j) = Σ w_f d_f / Σ w_f; binary/nominal: 0 nếu bằng, 1 nếu khác; interval: khoảng cách chuẩn hóa; ordinal/ratio: rank → z. (tr.72)

## 8. Bài tập trong slide (lời giải do mình tự tính, không có trong slide)
**K-means (C25 tr.75)**: 8 điểm, Manhattan, k=2, seed P5(7,10), P7(8,7), 2 epoch. Giả định cập nhật centroid bằng trung bình (k-means chuẩn).
- Epoch 1: P3(2,8) cách đều 2 seed (7 và 7) → gán C1 (quy ước tie, đoán). C1 = {1,2,3,4,5,6,8}, C2 = {7}. Centroid mới: C1 = (4.57, 9.43), C2 = (8, 7).
- Epoch 2: C1 = {1,2,3,4,5}, C2 = {6,7,8}. Centroid: C1 = (2.6, 9.4), C2 = (9, 8.67).
- (Epoch 3 nếu chạy tiếp: {1,2,3,4} và {5,6,7,8}.)

**Single link (C25 tr.76)**: AB=1, AC=4, AD=5, BC=2, BD=6, CD=3.
- Gộp A,B tại 1 → d(AB,C)=min(4,2)=2, d(AB,D)=min(5,6)=5, d(C,D)=3 → gộp AB+C tại 2 → d(ABC,D)=min(5,6,3)=3 → gộp tại 3. Dendrogram: A–B (1), +C (2), +D (3).

**Mixed types (C25 tr.74)**: chưa giải; slide không nói cách xử lý cột Activity (tập hợp). Lưu ý: bản 2025 C có Satisfaction = −2, bản 2020 (S4 tr.66) = 2.

## Không có trong 2 file này
DBSCAN chi tiết (chỉ nhắc trong DBDC), k-medoids/PAM chi tiết, GMM/EM. Nếu quiz hỏi thì sẽ báo là không có nguồn trong slide.
