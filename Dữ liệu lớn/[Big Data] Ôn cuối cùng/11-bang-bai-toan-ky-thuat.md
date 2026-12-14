# 🧭 Gặp tình huống nào, dùng kỹ thuật nào?

> [!TIP]
> **Một câu:** Phần tự luận thầy hay hỏi kiểu *"tình huống X thì dùng giải pháp big data nào?"*. Cách làm có 2 bước: **(1) nhận ra đề đang hỏi loại bài toán gì** (nhìn từ khoá), **(2) viết câu trả lời theo khung 4 bước.**

## 1. Sơ đồ chọn kỹ thuật
```mermaid
flowchart TD
  Q{"Đề muốn làm gì<br/>với dữ liệu?"}
  Q -->|"tìm thứ <b>giống/trùng</b> nhau"| L["LSH<br/>(Ch2)"]
  Q -->|"<b>gợi ý</b>, cá nhân hoá"| R["Recommender<br/>(Ch5)"]
  Q -->|"<b>chia nhóm</b>, không có nhãn"| K["k-means<br/>(Ch6)"]
  Q -->|"quá <b>nhiều cột</b>, muốn nén/vẽ"| P["PCA / SVD / CUR<br/>(Ch3)"]
  Q -->|"<b>đếm, thống kê</b> dữ liệu khổng lồ"| M["MapReduce / Spark<br/>(Ch4)"]
  Q -->|"dữ liệu <b>chảy liên tục</b>, cần nhanh"| S["Kafka + Spark Streaming<br/>(Ch7)"]
  S --> S1["kiểm tra 'có trong danh sách không'<br/>→ <b>Bloom filter</b>"]
  S --> S2["giữ mẫu ngẫu nhiên<br/>→ <b>Reservoir sampling</b>"]
  Q -->|"<b>xếp hạng</b> độ quan trọng"| PR["PageRank<br/>(Ch8)"]
  Q -->|"tìm <b>cộng đồng</b> quanh 1 người"| PPR["Personalized PageRank<br/>(Ch9)"]
  Q -->|"<b>hiển thị</b> hàng triệu điểm"| V["Aggregation, query-based…<br/>(Ch10)"]
```

## 2. Bảng tra nhanh: đề có chữ gì thì nghĩ tới gì
| Đề có những chữ như… | Thực chất là bài toán | Dùng | Đọc lại |
|---|---|---|---|
| trùng lặp, đạo văn, ảnh giống, sản phẩm tương tự | tìm cặp gần giống trong dữ liệu rất lớn | Shingling → MinHash → **LSH** | [Ch2](ch02-finding-similar-items-lsh.md) |
| cá nhân hoá, gợi ý, "bạn có thể thích" | đoán sở thích còn thiếu | **Recommender** (content-based / CF) | [Ch5](ch05-recommender.md) |
| phân khúc khách hàng, chia nhóm | gom nhóm không cần nhãn | **k-means** (chọn k bằng elbow) | [Ch6](ch06-clustering.md) |
| nhiều đặc trưng, nhiều chiều, nén, trực quan | giảm chiều mà giữ khoảng cách | **PCA / SVD**, cần dễ giải thích thì **CUR** | [Ch3](ch03-giam-chieu.md) |
| log khổng lồ, đếm, tính tổng, lưu nhiều máy | xử lý lô song song | **MapReduce**, lặp nhiều vòng thì **Spark** | [Ch4](ch04-mapreduce-spark.md) |
| thời gian thực, cảm biến, camera, IoT, giao dịch | xử lý dòng | **Kafka** (đệm) + **Spark Streaming** (phân tích) | [Ch7](ch07-data-streaming.md) |
| danh sách đen, spam, "đã thấy chưa", RAM ít | kiểm tra thành viên | **Bloom filter** | [Ch7](ch07-data-streaming.md) |
| không lưu hết được, lấy mẫu đại diện | lấy mẫu trên dòng | **Reservoir** (cố định s phần tử) / **hash theo key** (cố định tỉ lệ) | [Ch7](ch07-data-streaming.md) |
| quan trọng, uy tín, ảnh hưởng, xếp hạng | xếp hạng node trên đồ thị | **PageRank** + teleport | [Ch8](ch08-pagerank.md) |
| nhóm bạn, cộng đồng, "gần với người này" | tìm cụm quanh 1 node | **PPR** + sweep (conductance) | [Ch9](ch09-graph-ppr.md) |
| dashboard, bản đồ, hiển thị hàng triệu điểm | trực quan hoá big data | **Aggregation/LOD**, query-based, sampling | [Ch10](ch10-visualization.md) |

## 3. Khung 4 bước viết câu tự luận
```mermaid
flowchart LR
  A["① Bài toán<br/>thuộc loại gì?<br/>(4V nào)"] --> B["② Chọn kỹ thuật<br/>+ 1 câu <b>vì sao</b><br/>hợp mục tiêu"]
  B --> C["③ Luồng xử lý<br/>3–5 bước ngắn"]
  C --> D["④ Hạn chế<br/>/ đánh đổi"]
```
Thầy coi trọng bước ②: **kỹ thuật đó phục vụ mục tiêu gì** (note của Kiên).

### Ví dụ làm mẫu
**Đề:** *"Bệnh viện muốn cảnh báo sớm khi chỉ số của bệnh nhân hồi sức (nhịp tim, SpO₂) bất thường. Đề xuất giải pháp big data."*

<details>
<summary>💡 Bài làm mẫu</summary>

1. **Bài toán:** dữ liệu cảm biến gửi về **liên tục từng giây** từ nhiều giường (**Velocity**, **Volume**), cần phản ứng ngay. Slide có đúng ví dụ này: "Healthcare monitoring… any abnormal measurements require immediate reaction" (C1 p.14).
2. **Kỹ thuật:** kiến trúc **xử lý dòng**: **Kafka** làm hàng đợi để không mất tin lúc nhiều thiết bị gửi cùng lúc; **Spark Streaming** phân tích ngay khi dữ liệu tới (OT p.64).
3. **Luồng:** cảm biến → Kafka (topic theo khoa) → Spark Streaming so ngưỡng/mô hình bất thường → lưu in-memory → màn hình điều dưỡng báo động.
4. **Hạn chế:** cảnh báo là việc quan trọng nên chọn **at-least-once** (không được mất tin, trùng thì lọc) (ST p.14); dữ liệu cảm biến có nhiễu (**Veracity**), dễ báo động giả; dữ liệu bệnh nhân phải bảo mật.

**Ví dụ chạy (số tự đặt):** SpO₂ của bệnh nhân giường 5 giảm từ 97% xuống 88% trong 2 phút. Spark Streaming thấy vượt ngưỡng, ghi cảnh báo vào in-memory store, màn hình điều dưỡng hiện báo động giường 5 trong vài giây.
</details>

### Danh sách bài làm mẫu hoàn chỉnh trong bộ tài liệu (đọc theo thứ tự này nếu gấp)
| Tình huống | Kỹ thuật | Ở đâu |
|---|---|---|
| Thống kê vi phạm giao thông theo tuyến, theo giờ | MapReduce | [Ch4 Bài 4](ch04-mapreduce-spark.md) |
| Cảnh báo giao dịch bất thường ví điện tử | Kafka, Spark, Bloom filter | [Ch7 Bài 4](ch07-data-streaming.md) |
| Cảnh báo kẹt xe từ camera TP.HCM | Kafka, Spark, reservoir | [Ch7 Bài 6](ch07-data-streaming.md) |
| Phát hiện tin đăng trùng 50 triệu sản phẩm | LSH | [Ch2 Bài 5](ch02-finding-similar-items-lsh.md) |
| Xếp hạng người ảnh hưởng mạng xã hội | PageRank | [Ch8 Bài 4](ch08-pagerank.md) |
| Gợi ý nhóm bạn cùng lớp cho sinh viên mới | PPR + sweep | [Ch9 Bài 3](ch09-graph-ppr.md) |
| Phân khúc khách hàng ngân hàng | k-means | [Ch6 Bài 4](ch06-clustering.md) |
| Cá nhân hoá bài tập, gợi ý sản phẩm | Recommender | [Ch5 Bài 4, Bài 5](ch05-recommender.md) |
| Nén dữ liệu xét nghiệm bệnh viện | PCA/SVD/CUR | [Ch3 Bài 6](ch03-giam-chieu.md) |
| Dashboard xe buýt, dịch bệnh | Aggregation, query based | [Ch10 Bài 1, Bài 4](ch10-visualization.md) |
| Cảnh báo sớm sốt xuất huyết | Streaming + k-means | [Ch1 Bài 1](ch01-gioi-thieu.md) |
| Smart city, y tế, nông nghiệp ĐBSCL | tổng hợp | [File 12](12-ung-dung-viet-nam.md) |

## 4. Bẫy hay gặp trong trắc nghiệm
| Câu hỏi | Đáp án đúng |
|---|---|
| Bloom filter có false negative không? | **Không**, chỉ có false positive (OT p.75) |
| LSH: lỗi nào nguy hiểm hơn? | **False negative** (bỏ sót, mất luôn); FP chỉ tốn công kiểm tra lại (LSH26 p.59) |
| Combiner dùng được cho phép tính trung bình? | **Không trực tiếp**, phải gửi (tổng, số lượng) (MR p.66, p.69) |
| Dead end khác spider trap? | Dead end: điểm **rò mất**. Spider trap: điểm **bị hút hết** (OT p.85) |
| Món mới chưa ai đánh giá thì dùng gì? | **Content-based** (CF bị first-rater) (OT p.42, 51) |
| k-means cần biết gì trước? | **Số cụm k** (CL p.31) |
| Spark nhanh hơn MapReduce vì? | Giữ dữ liệu trung gian **trong RAM**, MapReduce ghi ra đĩa (Spark p.8) |
| Hệ thống nhỏ có cần Kafka + Spark? | **Không nhất thiết** (ST p.32) |

---
[📚 Mục lục](README.md)
