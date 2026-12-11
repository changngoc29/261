# 🇻🇳 Big Data ở Việt Nam: smart city, y tế và các lĩnh vực khác

> [!TIP]
> **Vì sao có file này:** thầy dặn sẽ hỏi *"liệt kê các vấn đề của dữ liệu lớn trong smart city, rồi y tế"*, nhưng slide **không có** danh sách này và thầy bảo tự tìm. File này gom **chuyện thật ở Việt Nam** (có link báo) để bạn có ví dụ khi viết bài.
>
> **Cách nhớ:** mỗi lĩnh vực, trả lời 3 câu: **Chuyện gì đang xảy ra? → 4V nằm ở đâu? → Dùng kỹ thuật nào của môn?**

Lưu ý: nội dung báo **không thuộc slide môn học**. Phần nối với kỹ thuật là **mình diễn giải**, báo không nói thuật toán.

---

## 1. 🏙️ Smart city: giao thông TP.HCM

### Chuyện thật
| | Chuyện gì | Con số |
|---|---|---|
| 📷 | TP.HCM có mạng camera giám sát, trong đó có camera AI phạt nguội (vượt đèn đỏ, quá tốc độ, đi ngược chiều…) | **gần 2.000 camera**, phát hiện **hơn 84.500 vi phạm** từ đầu năm đến 16/03/2026 ([Tuổi Trẻ 16/03/2026](https://tuoitre.vn/hon-2-thang-dau-nam-camera-giam-sat-o-tp-hcm-phat-hien-84-500-truong-hop-vi-pham-giao-thong-20260316155002842.htm)) |
| 🚦 | TP.HCM đưa AI, Big Data, Digital Twin vào quản lý giao thông, phân tích dữ liệu **thời gian thực**, thử dùng AI **dự đoán sự cố** | từ quý 3/2025, phối hợp ĐH Monash ([Tuổi Trẻ 10/07/2025](https://tuoitre.vn/tp-hcm-tap-trung-ung-dung-ai-big-data-quan-ly-giao-thong-thong-minh-20250710173559979.htm)) |

### ✍️ Vấn đề big data trong smart city (chép được vào bài)
| Vấn đề | Giải thích bằng ví dụ TP.HCM | Kỹ thuật của môn |
|---|---|---|
| **Volume**: quá nhiều dữ liệu | 2.000 camera quay 24/7, không lưu nổi hết | lưu phân tán, MapReduce/Spark (Ch4); chỉ giữ **mẫu** (reservoir, Ch7) |
| **Velocity**: phải xử lý ngay | kẹt xe, tai nạn cần cảnh báo tức thì | **Kafka + Spark Streaming** (Ch7) |
| **Variety**: nhiều loại dữ liệu | video, GPS xe buýt, cảm biến, bản đồ, mạng xã hội | tích hợp dữ liệu, chuẩn hoá trước khi phân tích |
| **Veracity**: dữ liệu không chắc đúng | camera mờ khi mưa, nhận diện sai biển số | lọc nhiễu, kiểm tra lại các ca nghi ngờ |
| **Hiển thị**: quá nhiều điểm | bản đồ hàng nghìn xe cùng lúc | aggregation, query-based (Ch10) |
| **Quyền riêng tư** | camera theo dõi người dân | ẩn danh hoá dữ liệu |

Slide Ch7 có sẵn ví dụ **Smart Bus** dùng edge/fog/cloud (ST p.61) và Ch1 có hình smart city (C1 p.9).

<details>
<summary>📰 Trích nguyên văn báo</summary>

- "một 'mạng lưới' camera giám sát với gần 2.000 camera, trong đó có hàng chục camera AI."; "đã phát hiện hơn 84.500 trường hợp vi phạm trật tự an toàn giao thông." (Tuổi Trẻ 16/03/2026)
- "đẩy nhanh triển khai ứng dụng AI, Big Data, Digital Twin vào quản lý giao thông thông minh"; "thông qua thu thập và phân tích dữ liệu giao thông thời gian thực"; "nghiên cứu thí điểm sử dụng AI để dự đoán sự cố, tối ưu hóa giao thông và điều hướng phương tiện" (Tuổi Trẻ 10/07/2025). Bài không nói rõ nguồn dữ liệu và chưa có số liệu hiệu quả.
- Bài đọc thêm (mình chỉ xem tiêu đề): [Dân Trí 10/03/2026](https://dantri.com.vn/cong-nghe/tphcm-xac-dinh-du-lieu-la-ha-tang-chien-luoc-20260310155115396.htm), [1thegioi.vn](https://1thegioi.vn/tp-hcm-kien-tao-do-thi-thong-minh-bang-ai-va-du-lieu-lon-254614.html).
</details>

---

## 2. 🏥 Y tế

### Chuyện thật
| | Chuyện gì | Con số |
|---|---|---|
| 📱 | **Sổ sức khoẻ điện tử trên VNeID**: gom thông tin khám chữa bệnh, khám định kỳ, sàng lọc từ các cơ sở y tế | **35.340.639 người** đã có thông tin khám chữa bệnh trên sổ; **22.249.990 hồ sơ** được cập nhật ([CAND 05/12/2026](https://cand.vn/hon-35-trieu-nguoi-co-ho-so-suc-khoe-dien-tu-tich-hop-vneid-post829618.html)) |
| 🩻 | **Bệnh viện TW Quân đội 108** xây nền tảng Big Data để huấn luyện AI **chẩn đoán hình ảnh**, dự báo điều trị, cảnh báo nguy cơ | ([Nhân Dân 21/07/2025](https://nhandan.vn/ung-dung-du-lieu-lon-va-tri-tue-nhan-tao-trong-y-te-post895210.html)) |

### ✍️ Vấn đề big data trong y tế (chép được vào bài)
| Vấn đề | Giải thích bằng ví dụ | Kỹ thuật của môn |
|---|---|---|
| **Volume** | hồ sơ của hơn 35 triệu người, ảnh X-quang/CT rất nặng | lưu phân tán, MapReduce/Spark để thống kê (Ch4) |
| **Velocity** | theo dõi bệnh nhân hồi sức, thiết bị đeo: bất thường phải phản ứng ngay (C1 p.14) | **xử lý dòng** Kafka + Spark (Ch7) |
| **Variety** | ảnh y tế, kết quả xét nghiệm, ghi chú bác sĩ viết tay | chuẩn hoá dữ liệu; giảm chiều ảnh (Ch3) |
| **Veracity** | mỗi bệnh viện nhập một kiểu, có chỗ sai/thiếu | làm sạch, đối chiếu; tìm hồ sơ trùng bằng **LSH** (Ch2; slide LSH có "Healthcare", LSH26 p.60) |
| **Chuẩn hoá, liên thông** *(báo nêu)* | bệnh án điện tử chưa liên thông toàn quốc | |
| **Pháp lý, bảo mật** *(báo nêu)* | thiếu hành lang pháp lý cho AI trong y tế; dữ liệu bệnh nhân nhạy cảm | phân quyền, ẩn danh |

Hai dòng cuối là **báo Nhân Dân nêu thẳng**; các dòng trên là mình suy ra từ 4V.

<details>
<summary>📰 Trích nguyên văn báo</summary>

- "Đáng chú ý, có 35.340.639 người có Sổ sức khỏe điện tử trên VNeID đã ghi nhận thông tin khám bệnh, chữa bệnh." (CAND 05/12/2026)
- "xây dựng nền tảng dữ liệu lớn (Big Data) phục vụ huấn luyện các mô hình AI hỗ trợ chẩn đoán hình ảnh"; thách thức: "cần phải chuẩn hóa dữ liệu y tế trên toàn quốc, bảo đảm liên thông bệnh án điện tử" và "xây dựng hành lang pháp lý rõ ràng cho việc ứng dụng AI trong y tế" (Nhân Dân 21/07/2025)
- Chính sách sổ sức khoẻ điện tử từ 01/7/2025: [Thư viện Pháp luật](https://thuvienphapluat.vn/chinh-sach-phap-luat-moi/vn/ho-tro-phap-luat/chinh-sach-moi/84742/su-dung-du-lieu-y-te-de-trien-khai-so-suc-khoe-dien-tu-tu-01-7-2025) (mình chưa đọc nội dung).
</details>

---

## 3. Các lĩnh vực khác
Slide liệt kê lĩnh vực ứng dụng: "Education, environment, healthcare, transportation, security, tourism, safety food, energy" (OT p.8).

| Lĩnh vực | Chuyện thật ở Việt Nam | Kỹ thuật của môn *(mình diễn giải)* |
|---|---|---|
| 🛒 **Thương mại điện tử** | Shopee, Lazada, Tiki, TikTok Shop dùng AI gợi ý sản phẩm, khuyến mãi cá nhân hoá, gợi ý món tương tự ([Vietstock 04/11/2025](https://en.vietstock.vn/2025/11/ai-and-big-data-reshape-vietnam8217s-e-commerce-landscape-38-623861.htm)) | **Recommender** (Ch5); tìm tin đăng trùng bằng **LSH** (Ch2); phân khúc khách bằng **k-means** (Ch6) |
| 🎓 **Giáo dục** | Nghị định 88/2026/NĐ-CP: lập **Cơ sở dữ liệu quốc gia về giáo dục**, hồ sơ học tập suốt đời gắn mã định danh, lưu **vĩnh viễn** (ban hành 28/03/2026, hiệu lực 15/05/2026) ([Thư viện Pháp luật](https://thuvienphapluat.vn/van-ban/EN/Cong-nghe-thong-tin/Decree-88-2026-ND-CP-management-of-data-on-education-and-training/704079/tieng-anh.aspx)) | **cá nhân hoá học tập = Recommender** (ví dụ thầy nói, theo note của Kiên); nghị định chỉ nói về cơ sở dữ liệu |
| 🌾 **Nông nghiệp ĐBSCL** | Knowledge Hub lưu dữ liệu sụt lún, xâm nhập mặn, biến bản đồ rủi ro thành khuyến nghị sản xuất ([Nhân Dân 07/03/2026](https://nhandan.vn/phu-sa-moi-cho-dong-bang-song-cuu-long-post946643.html)); đội thi INSPIRE Mekong 2026 dùng IoT + AI đo sức khoẻ đất, nhận diện bệnh lá sầu riêng ([VnEconomy 03/08/2026](https://vneconomy.vn/techconnect/ai-iot-va-truy-xuat-nguon-goc-combo-cong-nghe-moi-cua-nong-nghiep.htm)) | cảm biến → **xử lý dòng**; slide có sẵn kịch bản **tưới thông minh** (ST p.60) |

<details>
<summary>📰 Ghi chú thêm về nguồn</summary>

- TMĐT: thị trường Việt Nam 25 tỷ USD "last year" (bài đăng 11/2025 nên mình hiểu là năm 2024), tăng hơn 25%; big data giúp "understand markets, forecast trends, and optimise supply chains" (Vietstock). Bài không nói thuật toán cụ thể.
- Giáo dục: "Thời hạn lưu trữ dữ liệu hồ sơ học tập suốt đời của người học là vĩnh viễn." (NĐ 88/2026, Điều 8.3). Bản tiếng Anh trên trang bị khoá một phần.
- Nông nghiệp: "Khi có chung hệ thống bằng chứng, quyết định sẽ khách quan và dài hạn hơn." (Nhân Dân). Bài không nêu cách thu thập hay phân tích dữ liệu. INSPIRE Mekong là cuộc thi, chưa triển khai đại trà.
</details>

---

## 4. Viết vào bài thi thế nào?
Dùng khung 4 bước ở [file 11](11-bang-bai-toan-ky-thuat.md). Ví dụ Việt Nam chỉ cần **1 câu** ở bước ① cho bài có sức nặng, ví dụ: *"Như TP.HCM hiện có gần 2.000 camera giám sát giao thông…"*. **Không nhớ chắc con số thì đừng ghi số.**

---
[📚 Mục lục](README.md)
