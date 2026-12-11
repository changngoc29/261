# Ứng dụng big data ở Việt Nam (smart city, y tế…)

Lý do có file này: thầy gợi ý câu hỏi về smart city / y tế nhưng slide không có danh sách (Kiên báo 11/12; slide Ch1 p.9 chỉ là infographic). Dữ liệu dưới đây lấy từ báo mạng, **không thuộc folder môn học**. "Trích" là nguyên văn trong bài (qua công cụ đọc trang, có thể bị rút gọn); [DIỄN GIẢI] là mình nối với kĩ thuật trong slide, bài báo không nói.
Ký hiệu slide: [C1] Ch1 Intro, [ST] Data Streaming, [RS] Recsys, [LSH26], [DR] dimred, [OT] On tap.

## A. Smart city – giao thông (TP.HCM)
1. **ITS + Big Data + AI + Digital Twin (TP.HCM, từ quý 3/2025).** Trung tâm Quản lý điều hành giao thông đô thị (Sở Xây dựng) phối hợp Đại học Monash.
   - Trích: "đẩy nhanh triển khai ứng dụng AI, Big Data, Digital Twin vào quản lý giao thông thông minh"; "thông qua thu thập và phân tích dữ liệu giao thông thời gian thực"; "nghiên cứu thí điểm sử dụng AI để dự đoán sự cố, tối ưu hóa giao thông và điều hướng phương tiện". Bài không nói rõ nguồn dữ liệu (camera/GPS/cảm biến) và không có số liệu hiệu quả.
   - Nguồn: [Tuổi Trẻ, 10/07/2025](https://tuoitre.vn/tp-hcm-tap-trung-ung-dung-ai-big-data-quan-ly-giao-thong-thong-minh-20250710173559979.htm)
   - [DIỄN GIẢI] 4V: Velocity (dữ liệu thời gian thực), Volume. Kĩ thuật: streaming (Kafka + Spark) [ST p.12, 29]; edge/fog để xử lí gần nguồn [ST p.52–61]; Smart Bus là ví dụ trong slide [ST p.61].
2. **Camera giám sát và camera AI phạt nguội (TP.HCM).** Phòng CSGT (PC08) quản lý khoảng 2.000 camera, trong đó có hàng chục camera AI; hệ thống ghi nhận chạy quá tốc độ, vượt đèn đỏ, đỗ sai, lên vỉa hè, đi ngược chiều, vào đường cấm.
   - Trích: "một 'mạng lưới' camera giám sát với gần 2.000 camera, trong đó có hàng chục camera AI."; "đã phát hiện hơn 84.500 trường hợp vi phạm trật tự an toàn giao thông." (từ đầu năm 2026 đến 16/03/2026).
   - Nguồn: [Tuổi Trẻ, 16/03/2026](https://tuoitre.vn/hon-2-thang-dau-nam-camera-giam-sat-o-tp-hcm-phat-hien-84-500-truong-hop-vi-pham-giao-thong-20260316155002842.htm)
   - [DIỄN GIẢI] 4V: Volume + Variety (video/ảnh), Velocity (phát hiện tức thời), Veracity (nhận diện sai biển số?). Kĩ thuật: xử lí luồng, lọc/lấy mẫu luồng [OT p.67–74].
3. Nhiều bài khác về TP.HCM (chưa đọc kĩ, chỉ thấy tiêu đề): ["TPHCM xác định dữ liệu là hạ tầng chiến lược" – Dân Trí, 10/03/2026](https://dantri.com.vn/cong-nghe/tphcm-xac-dinh-du-lieu-la-ha-tang-chien-luoc-20260310155115396.htm); ["TP.HCM kiến tạo đô thị thông minh bằng AI và dữ liệu lớn" – 1thegioi.vn](https://1thegioi.vn/tp-hcm-kien-tao-do-thi-thong-minh-bang-ai-va-du-lieu-lon-254614.html).

## B. Y tế
1. **Sổ sức khỏe điện tử trên VNeID.** Theo Bộ Y tế: 35.340.639 người có sổ đã ghi nhận thông tin khám chữa bệnh; 20.378 tài khoản cho cơ sở y tế; 22.249.990 hồ sơ được cập nhật. Dữ liệu: khám chữa bệnh, khám sức khỏe định kỳ, khám sàng lọc, đặt lịch, liên thông từ hệ thống nguồn (ưu tiên dữ liệu từ 01/7/2025).
   - Trích: "Đáng chú ý, có 35.340.639 người có Sổ sức khỏe điện tử trên VNeID đã ghi nhận thông tin khám bệnh, chữa bệnh."
   - Nguồn: [Báo CAND, 05/12/2026](https://cand.vn/hon-35-trieu-nguoi-co-ho-so-suc-khoe-dien-tu-tich-hop-vneid-post829618.html); chính sách: [Thư viện Pháp luật](https://thuvienphapluat.vn/chinh-sach-phap-luat-moi/vn/ho-tro-phap-luat/chinh-sach-moi/84742/su-dung-du-lieu-y-te-de-trien-khai-so-suc-khoe-dien-tu-tu-01-7-2025) (chưa đọc nội dung).
   - [DIỄN GIẢI] Volume (hàng chục triệu hồ sơ), Variety (kết quả xét nghiệm, ảnh, văn bản), Veracity (dữ liệu nhập từ nhiều cơ sở). Kĩ thuật: lưu phân tán HDFS + MapReduce/Spark để thống kê [MR p.32–34].
2. **Dữ liệu lớn + AI ở Bệnh viện TW Quân đội 108.** Đang chuẩn hoá dữ liệu hình ảnh y tế và dữ liệu khám/điều trị để huấn luyện AI chẩn đoán hình ảnh, dự báo điều trị, cảnh báo nguy cơ. Ví dụ AI trong quản lý y tế nêu trong bài: bệnh án điện tử, hỗ trợ chẩn đoán/điều trị, quản lý thuốc và vật tư, dự báo dịch tễ, chatbot/hỗ trợ bệnh nhân từ xa.
   - Trích: "xây dựng nền tảng dữ liệu lớn (Big Data) phục vụ huấn luyện các mô hình AI hỗ trợ chẩn đoán hình ảnh"; thách thức: "cần phải chuẩn hóa dữ liệu y tế trên toàn quốc, bảo đảm liên thông bệnh án điện tử" và "xây dựng hành lang pháp lý rõ ràng cho việc ứng dụng AI trong y tế".
   - Nguồn: [Báo Nhân Dân, 21/07/2025](https://nhandan.vn/ung-dung-du-lieu-lon-va-tri-tue-nhan-tao-trong-y-te-post895210.html)
   - Khớp slide: "Healthcare monitoring: sensors monitoring your activities and body ➔ any abnormal measurements require immediate reaction" [C1 p.14] → streaming; LSH có "Healthcare" trong danh sách ứng dụng [LSH26 p.60].
3. Vấn đề dữ liệu lớn y tế (câu "liệt kê vấn đề"): **có trong bài**: chuẩn hoá dữ liệu toàn quốc, liên thông bệnh án, thiếu hành lang pháp lý cho AI (Nhân Dân, ở trên). **[DIỄN GIẢI] từ 4V, không phải trích**: Volume (hồ sơ, ảnh y tế), Variety (nhiều định dạng), Velocity (theo dõi bệnh nhân thời gian thực), Veracity (dữ liệu sai/thiếu), bảo mật dữ liệu cá nhân.

## C. Các lĩnh vực khác (slide liệt kê "education, environment, healthcare, transportation, security, tourism, safety food, energy" [OT p.8])
1. **Thương mại điện tử** (Shopee, Lazada, Tiki, TikTok Shop). AI gợi ý sản phẩm, khuyến mãi cá nhân hoá, gợi ý sản phẩm tương tự, tóm tắt đánh giá, chăm sóc khách hàng tự động 24/7; big data giúp "understand markets, forecast trends, and optimise supply chains". Thị trường VN 25 tỷ USD "last year" (tức 2024, vì bài đăng 2025), tăng hơn 25%.
   - Nguồn: [Vietstock, 04/11/2025](https://en.vietstock.vn/2025/11/ai-and-big-data-reshape-vietnam8217s-e-commerce-landscape-38-623861.htm). Bài không nói thuật toán cụ thể.
   - [DIỄN GIẢI] Recommender: content-based / collaborative / latent factor [RS p.13, 24, 55]; cold-start, popularity bias [RS p.34].
2. **Giáo dục.** Nghị định 88/2026/NĐ-CP (ban hành 28/03/2026, hiệu lực 15/05/2026): lập Cơ sở dữ liệu quốc gia về giáo dục và đào tạo, hồ sơ học tập suốt đời gắn mã định danh, tích hợp VNeID. Trích: "Thời hạn lưu trữ dữ liệu hồ sơ học tập suốt đời của người học là vĩnh viễn." (Điều 8.3).
   - Nguồn: [Thư viện Pháp luật (bản EN, phần tiếng Anh bị khoá một phần)](https://thuvienphapluat.vn/van-ban/EN/Cong-nghe-thong-tin/Decree-88-2026-ND-CP-management-of-data-on-education-and-training/704079/tieng-anh.aspx)
   - Nghị định chỉ nói về cơ sở dữ liệu. **Cá nhân hoá học tập = Recommender** là ví dụ Kiên ghi từ lời thầy, nối là [DIỄN GIẢI]: dữ liệu học tập + rating/điểm → gợi ý bài học [RS p.8].
3. **Nông nghiệp ĐBSCL.** Knowledge Hub (Trung tâm Khai thác dữ liệu phát triển bền vững ĐBSCL) lưu dữ liệu sụt lún, xâm nhập mặn, chuyển bản đồ rủi ro thành khuyến nghị sản xuất; mô hình cảm biến do Cần Thơ chế tạo (dự án TC2, JICA + ĐH Cần Thơ). Trích: "Khi có chung hệ thống bằng chứng, quyết định sẽ khách quan và dài hạn hơn."
   - Nguồn: [Báo Nhân Dân, 07/03/2026](https://nhandan.vn/phu-sa-moi-cho-dong-bang-song-cuu-long-post946643.html). Bài không nêu nguồn thu thập, phương pháp phân tích hay vai trò AI.
   - Thêm: INSPIRE Mekong 2026 (Cần Thơ, 31/07): Soil Rhythm (AI + IoT đo sức khoẻ đất, truy xuất QR), DuriTrust (IoT + QR + AI nhận diện bệnh lá) – [VnEconomy, 03/08/2026](https://vneconomy.vn/techconnect/ai-iot-va-truy-xuat-nguon-goc-combo-cong-nghe-moi-cua-nong-nghiep.htm). Đây là đội thi, không phải triển khai đại trà.
   - Khớp slide: kịch bản tưới thông minh (sensors → gateway → phân tích in-stream + batch) [ST p.60].

## Cách dùng khi viết câu tự luận
Theo cấu trúc trong [11-bang-bai-toan-ky-thuat.md](11-bang-bai-toan-ky-thuat.md): (1) bài toán thuộc loại gì, (2) kĩ thuật + vì sao, (3) luồng ngắn, (4) hạn chế. Ví dụ VN dùng để minh hoạ ở bước (1)–(2), đừng trích số liệu nếu không nhớ chắc.

---
[⬅ Mục lục](README.md)
