# 🇻🇳 Big Data ở Việt Nam: smart city, y tế và các lĩnh vực khác

> [!TIP]
> **Vì sao có file này:** thầy dặn sẽ hỏi *"liệt kê các vấn đề của dữ liệu lớn trong smart city, rồi y tế"*, nhưng slide **không có** danh sách này và thầy bảo tự tìm. File này cho bạn **(1) chuyện thật ở Việt Nam có link báo, (2) danh sách vấn đề giải thích bằng ví dụ, (3) bài làm mẫu hoàn chỉnh** để đọc, hiểu và viết lại.
>
> **Cách trả lời mọi câu kiểu này (4 bước):** ① **Vấn đề gì?** (nhìn qua 4V) → ② **Chọn kỹ thuật nào và vì sao** → ③ **Luồng xử lý từng bước, kèm ví dụ số** → ④ **Hạn chế**. Chi tiết khung này ở [file 11](11-bang-bai-toan-ky-thuat.md).

Lưu ý: nội dung báo **không thuộc slide môn học**. Phần nối với kỹ thuật và bài làm mẫu là **mình thiết kế**, báo không nói thuật toán.

**Từ điển nhanh các từ sẽ gặp** (nếu quên thì quay lại đây):
| Từ | Hiểu đơn giản |
|---|---|
| **Kafka** | "băng chuyền": nhận dữ liệu từ nhiều nguồn và xếp hàng chờ, nên bên xử lý bận cũng không rơi mất dữ liệu (Ch7) |
| **Spark Streaming** | "công nhân cuối băng chuyền": phân tích dữ liệu ngay khi nó tới (Ch7) |
| **In-memory store** | kho lưu trên **RAM**: nhanh nhưng mất khi tắt máy, dùng cho kết quả "nóng" cần hiển thị ngay (Ch7) |
| **MapReduce / Spark (lô)** | chia việc lớn cho nhiều máy cùng làm rồi gộp kết quả, dùng để thống kê dữ liệu cũ (Ch4) |
| **k-means** | tự gom dữ liệu thành nhóm giống nhau, không cần nhãn (Ch6) |
| **LSH** | tìm nhanh các thứ "giống nhau" mà không phải so từng cặp (Ch2) |
| **Recommender** | gợi ý món/việc hợp với từng người (Ch5) |

---

## 1. 🏙️ Smart city: giao thông TP.HCM

### Chuyện thật
| | Chuyện gì | Con số |
|---|---|---|
| 📷 | TP.HCM có mạng camera giám sát, trong đó có camera AI phạt nguội (vượt đèn đỏ, quá tốc độ, đi ngược chiều…) | **gần 2.000 camera**, phát hiện **hơn 84.500 vi phạm** từ đầu năm đến 16/03/2026 ([Tuổi Trẻ 16/03/2026](https://tuoitre.vn/hon-2-thang-dau-nam-camera-giam-sat-o-tp-hcm-phat-hien-84-500-truong-hop-vi-pham-giao-thong-20260316155002842.htm)) |
| 🚦 | TP.HCM đưa AI, Big Data, Digital Twin vào quản lý giao thông, phân tích dữ liệu **thời gian thực**, thử dùng AI **dự đoán sự cố** | từ quý 3/2025, phối hợp ĐH Monash ([Tuổi Trẻ 10/07/2025](https://tuoitre.vn/tp-hcm-tap-trung-ung-dung-ai-big-data-quan-ly-giao-thong-thong-minh-20250710173559979.htm)) |

### ✍️ Các vấn đề big data trong smart city (giải thích để hiểu, chép được vào bài)
| Vấn đề | Nghĩa là gì, ví dụ TP.HCM | Cách giải quyết bằng kỹ thuật của môn |
|---|---|---|
| **Volume** (quá nhiều) | 2.000 camera quay suốt ngày đêm, một máy không lưu nổi toàn bộ | **Lưu phân tán** nhiều máy, thống kê bằng **MapReduce/Spark** (Ch4); chỉ **giữ mẫu** bằng reservoir sampling (Ch7) |
| **Velocity** (quá nhanh) | kẹt xe, tai nạn cần cảnh báo trong vài giây, không chờ cuối ngày | **Kafka** đệm + **Spark Streaming** phân tích ngay (Ch7) |
| **Variety** (nhiều loại) | video, biển số, GPS xe buýt, cảm biến, bản đồ, bài đăng mạng xã hội | chuẩn hoá, tích hợp về một khuôn chung trước khi phân tích |
| **Veracity** (có đáng tin không) | camera mờ khi mưa, nhận sai biển số | lọc nhiễu, kiểm tra lại ca nghi ngờ, đối chiếu nhiều nguồn |
| **Hiển thị** (quá nhiều điểm) | bản đồ hàng nghìn xe cùng lúc thành một mảng chấm | **Aggregation/LOD**, **query based** (Ch10) |
| **Quyền riêng tư** | camera theo dõi người dân | ẩn danh hoá, phân quyền truy cập |

Slide Ch7 có sẵn ví dụ **Smart Bus** dùng edge/fog/cloud (ST p.61) và Ch1 có hình smart city (C1 p.9).

### 📝 Bài làm mẫu 1: "Liệt kê vấn đề big data trong smart city và đề xuất giải pháp"

<details><summary>💡 Bài làm mẫu đầy đủ (đọc kỹ rồi viết lại bằng lời của bạn)</summary>

**① Các vấn đề (theo 4V + 2 vấn đề khác).**
- **Volume:** hệ thống giao thông một thành phố lớn như TP.HCM có gần 2.000 camera giám sát (Tuổi Trẻ 16/03/2026) cộng GPS xe buýt, cảm biến đèn tín hiệu… Dữ liệu sinh ra mỗi ngày rất lớn, không lưu nổi trên một máy.
- **Velocity:** cảnh báo kẹt xe hay tai nạn chỉ có giá trị nếu ra trong vài giây.
- **Variety:** nhiều loại dữ liệu: video, văn bản biển số, toạ độ GPS, số liệu cảm biến.
- **Veracity:** camera mờ khi mưa, biển số bẩn, nhận diện sai nên dữ liệu không hoàn toàn đáng tin.
- **Hiển thị:** vẽ hàng nghìn điểm lên bản đồ gây rối mắt, người điều hành không đọc nổi.
- **Quyền riêng tư:** camera theo dõi người dân, cần bảo vệ.

**② Giải pháp và lý do chọn:**
- Dùng **kiến trúc xử lý dòng** (Ch7) vì cần phản ứng thời gian thực: **Kafka** xếp hàng dữ liệu để không mất khi giờ cao điểm, **Spark Streaming** phân tích ngay.
- Dùng **lưu phân tán + MapReduce/Spark** (Ch4) để thống kê lịch sử (ví dụ vi phạm theo tuyến, theo giờ).
- Dùng **reservoir sampling** (Ch7) để chỉ giữ một số ảnh ngẫu nhiên kiểm tra chất lượng thay vì lưu hết.
- Dùng **aggregation và query based** (Ch10) để vẽ dashboard: thành phố → quận → tuyến.

**③ Luồng xử lý (từng bước):**
1. Camera và cảm biến gửi dữ liệu về (collection).
2. **Kafka** nhận và đệm, chia theo khu vực.
3. **Spark Streaming** đếm số xe mỗi camera mỗi phút, so với mức bình thường; nếu số xe/phút giảm mạnh và mật độ cao thì đánh dấu "nghi kẹt".
4. Kết quả "nóng" lưu **in-memory** để hiển thị tức thì; đồng thời lưu **kho lâu dài** để thống kê và huấn luyện mô hình dự đoán sự cố.
5. **Dashboard** hiển thị bản đồ tô màu theo quận; bấm vào quận thì xem tuyến, bấm tiếp thì xem từng camera (drill down).

**④ Ví dụ chạy:** tuyến Nguyễn Huệ bình thường 30 xe/phút, bỗng còn 5 xe/phút trong 3 phút liên tiếp trong khi mật độ xe cao → cảnh báo "kẹt xe" hiện đỏ trên dashboard và gửi cho điều độ, trước khi người dân kịp gọi báo. (Số liệu tự đặt.)

**⑤ Hạn chế:** mưa lớn làm camera nhận sai (cần đối chiếu cảm biến khác); dự đoán sự cố trước khi xảy ra (như TP.HCM đang thử nghiệm) cần nhiều dữ liệu lịch sử và mô hình, không chỉ đếm; phải ẩn danh dữ liệu người dân; hệ thống nhỏ thì không nhất thiết cần cả Kafka + Spark (ST p.32).
</details>

### 📝 Bài làm mẫu 2: "Smart Bus" (thiết kế một hệ thống nhỏ)
**Đề:** Thành phố muốn biết **xe buýt đang ở đâu và sẽ đến trạm sau mấy phút**, hiển thị cho hành khách trên app.

<details><summary>💡 Bài làm mẫu đầy đủ</summary>

**① Bài toán:** mỗi xe gửi vị trí GPS liên tục (**Velocity**), hàng nghìn xe (**Volume**), hành khách cần thấy ngay. Đó là bài toán **xử lý dòng** (Ch7); slide có sẵn ví dụ Smart Bus dùng edge/fog/cloud (ST p.61).

**② Kỹ thuật và vì sao:** **Kafka** nhận vị trí từ mọi xe (nếu xe nào mất sóng vài giây thì dữ liệu cũ vẫn nằm hàng chờ); **Spark Streaming** tính thời gian đến trạm; **in-memory store** giữ "vị trí mới nhất của từng xe" để app tra tức thì.

**③ Luồng:** xe gửi (mã xe, toạ độ, giờ) mỗi 10 giây → Kafka → Spark Streaming: với mỗi xe, so toạ độ với lộ trình, ước lượng thời gian đến trạm kế tiếp = khoảng cách còn lại / tốc độ trung bình gần đây → ghi vào in-memory store → app tra theo mã tuyến.

**④ Ví dụ:** xe tuyến 56 cách trạm 2 km, tốc độ gần đây 20 km/h → dự kiến đến sau 6 phút → app hiện "6 phút".

**⑤ Hạn chế:** GPS sai số hoặc mất tín hiệu trong hầm (**Veracity**); kẹt xe làm tốc độ thay đổi nên dự báo chỉ gần đúng; chọn **at-least-once** (không được mất tin vị trí, trùng thì chấp nhận) (ST p.14).
</details>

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

### ✍️ Các vấn đề big data trong y tế (giải thích để hiểu, chép được vào bài)
| Vấn đề | Nghĩa là gì, ví dụ | Cách giải quyết bằng kỹ thuật của môn |
|---|---|---|
| **Volume** | hồ sơ của hơn 35 triệu người; ảnh X-quang, CT rất nặng | lưu phân tán, **MapReduce/Spark** để thống kê (Ch4) |
| **Velocity** | theo dõi bệnh nhân hồi sức, thiết bị đeo: chỉ số bất thường phải phản ứng ngay (C1 p.14) | **xử lý dòng** Kafka + Spark Streaming (Ch7) |
| **Variety** | ảnh y tế, kết quả xét nghiệm, ghi chú bác sĩ viết tay | chuẩn hoá dữ liệu; giảm chiều (Ch3) |
| **Veracity** | mỗi bệnh viện nhập một kiểu, có chỗ sai/thiếu, có hồ sơ trùng | làm sạch, đối chiếu; tìm hồ sơ trùng bằng **LSH** (Ch2; slide LSH có "Healthcare", LSH26 p.60) |
| **Chuẩn hoá, liên thông** *(báo nêu)* | bệnh án điện tử chưa liên thông toàn quốc | thống nhất định dạng dữ liệu |
| **Pháp lý, bảo mật** *(báo nêu)* | thiếu hành lang pháp lý cho AI trong y tế; dữ liệu bệnh nhân nhạy cảm | phân quyền, ẩn danh |

Hai dòng cuối là **báo Nhân Dân nêu thẳng**; các dòng trên là mình suy ra từ 4V.

### 📝 Bài làm mẫu 3: "Liệt kê vấn đề big data trong y tế và đề xuất giải pháp"

<details><summary>💡 Bài làm mẫu đầy đủ</summary>

**① Các vấn đề.**
- **Volume:** sổ sức khoẻ điện tử trên VNeID đã có thông tin khám chữa bệnh của hơn 35 triệu người (CAND 05/12/2026); thêm ảnh X-quang, CT dung lượng lớn.
- **Velocity:** bệnh nhân hồi sức có chỉ số (nhịp tim, SpO₂) gửi về mỗi giây, bất thường phải phản ứng ngay (C1 p.14).
- **Variety:** ảnh y tế, kết quả xét nghiệm dạng bảng, ghi chú bác sĩ dạng văn bản.
- **Veracity:** mỗi bệnh viện nhập liệu một kiểu, có sai/thiếu/trùng.
- **Liên thông và pháp lý:** bệnh án điện tử cần chuẩn hoá để liên thông toàn quốc, cần hành lang pháp lý cho AI y tế (Nhân Dân 21/07/2025).
- **Bảo mật:** dữ liệu bệnh nhân rất nhạy cảm.

**② Giải pháp và lý do:**
- **Xử lý dòng (Kafka + Spark Streaming)** cho theo dõi bệnh nhân thời gian thực, vì cần phản ứng trong vài giây (Ch7).
- **Lưu phân tán + MapReduce/Spark** để thống kê trên dữ liệu 35 triệu hồ sơ (ví dụ bệnh phổ biến theo tỉnh) (Ch4).
- **LSH** để tìm hồ sơ trùng của cùng một bệnh nhân giữa các bệnh viện (Ch2).
- **Giảm chiều + phân cụm** để nhìn ra các nhóm bệnh nhân chính (Ch3, Ch6).
- **Phân quyền và ẩn danh** cho dữ liệu nhạy cảm.

**③ Luồng cho theo dõi hồi sức (ví dụ):** cảm biến → Kafka (topic theo khoa) → Spark Streaming so ngưỡng/mô hình bất thường → in-memory store → màn hình điều dưỡng báo động; đồng thời lưu kho lâu dài.

**④ Ví dụ chạy:** SpO₂ bệnh nhân giường 5 giảm từ 97% xuống 88% trong 2 phút → Spark phát hiện vượt ngưỡng → màn hình điều dưỡng hiện báo động giường 5 trong vài giây.

**⑤ Hạn chế:** cảnh báo là việc quan trọng nên chọn **at-least-once** (không được mất tin, trùng thì lọc) (ST p.14); cảm biến có nhiễu nên báo động giả; dữ liệu liên thông phải tuân thủ pháp luật về bảo mật.
</details>

### 📝 Bài làm mẫu 4: "Tìm hồ sơ bệnh nhân bị trùng giữa các bệnh viện"
**Đề:** Cùng một người có hồ sơ ở nhiều bệnh viện, nhập khác nhau (sai dấu, viết tắt tên). Cần gộp lại.

<details><summary>💡 Bài làm mẫu đầy đủ</summary>

**① Bài toán:** tìm các cặp bản ghi **gần giống nhau** trong hàng chục triệu bản ghi. So từng cặp thì không làm nổi (hàng nghìn tỉ cặp). Đó là việc của **LSH** (Ch2); slide LSH có nhắc ứng dụng y tế (LSH26 p.60).

**② Các bước:**
1. **Shingling:** ghép họ tên + ngày sinh + địa chỉ thành chuỗi, cắt thành các mẩu 3 ký tự liên tiếp (shingle).
2. **MinHash:** biến tập shingle của mỗi hồ sơ thành chữ ký ngắn (ví dụ 100 số).
3. **LSH:** chia chữ ký thành band (ví dụ 20 band × 5 số). Hồ sơ nào chung bucket ở ít nhất một band là **ứng viên trùng**.
4. **Kiểm tra chi tiết:** với ứng viên, so kỹ (tên, ngày sinh, số căn cước) để xác nhận trùng; loại các false positive.

**③ Ví dụ:** "Nguyễn Văn An, 01/02/1990, Q.1" và "Nguyen Van An, 01/02/1990, Quan 1" có phần lớn shingle giống nhau → chữ ký giống nhau nhiều vị trí → chung bucket → thành ứng viên → bước 4 xác nhận cùng một người.

**④ Hạn chế:** hai người khác nhau có tên và ngày sinh giống nhau (false positive) → cần thêm số căn cước; LSH có thể bỏ sót cặp thật (hiếm, chỉnh b, r để giảm).

*Cách làm là mình suy ra từ Ch2; báo và slide không nói chi tiết.*
</details>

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

### 📝 Bài làm mẫu 5: giáo dục (cá nhân hoá học tập)
Làm theo [Ch5 Bài 4](ch05-recommender.md) (phương án đầy đủ: bảng sinh viên × bài tập, item-item CF, cold start). Câu mở đầu ghi: "Thầy nói cá nhân hoá học tập là bài toán khuyến nghị (Recommender)."

### 📝 Bài làm mẫu 6: thương mại điện tử
Làm theo [Ch5 Bài 5](ch05-recommender.md) (gợi ý hybrid cho sản phẩm mới và cũ) và [Ch2 Bài 5](ch02-finding-similar-items-lsh.md) (tìm tin đăng trùng bằng LSH).

### 📝 Bài làm mẫu 7: nông nghiệp ĐBSCL (tưới thông minh)
**Đề:** Vùng trồng sầu riêng ở ĐBSCL muốn **tự động tưới nước theo độ ẩm đất** và cảnh báo **xâm nhập mặn**.

<details><summary>💡 Bài làm mẫu đầy đủ</summary>

**① Bài toán:** cảm biến đặt ở nhiều vườn gửi độ ẩm đất, độ mặn nước mỗi vài phút (**Velocity, Volume**, nhiều loại cảm biến là **Variety**), cần phản ứng nhanh (tưới ngay khi đất khô, cảnh báo ngay khi mặn tăng). Đó là **xử lý dòng** (Ch7). Slide có sẵn kịch bản **tưới thông minh** (ST p.60).

**② Kỹ thuật và vì sao:**
- **Kafka** nhận dữ liệu từ hàng nghìn cảm biến (mạng nông thôn chập chờn, Kafka đệm để không mất).
- **Spark Streaming** tính trung bình độ ẩm mỗi vườn trong 10 phút gần nhất.
- Hệ thống nhỏ ở từng vườn thì có thể không cần Kafka + Spark (ST p.32).

**③ Luồng:**
1. Cảm biến → gửi (mã vườn, độ ẩm, độ mặn, giờ).
2. Kafka đệm → Spark Streaming tính trung bình 10 phút.
3. Nếu độ ẩm < ngưỡng (ví dụ 30%) thì gửi lệnh **bật máy bơm** cho vườn đó; nếu độ mặn > ngưỡng (ví dụ 4 g/l) thì **cảnh báo** và **đóng cống lấy nước**.
4. Lưu kết quả vào kho lâu dài để theo dõi theo mùa và so với bản đồ rủi ro của Knowledge Hub.

**④ Ví dụ:** vườn A đo độ ẩm 25% (dưới ngưỡng 30%) → bơm bật 20 phút → độ ẩm lên 40% → tắt. (Số liệu tự đặt.)

**⑤ Hạn chế:** cảm biến hỏng, đo sai (**Veracity**); mất mạng nên cần chạy tại chỗ (edge) khi không có đường truyền; ngưỡng phải điều chỉnh theo giống cây và mùa.
</details>

<details>
<summary>📰 Ghi chú thêm về nguồn</summary>

- TMĐT: thị trường Việt Nam 25 tỷ USD "last year" (bài đăng 11/2025 nên mình hiểu là năm 2024), tăng hơn 25%; big data giúp "understand markets, forecast trends, and optimise supply chains" (Vietstock). Bài không nói thuật toán cụ thể.
- Giáo dục: "Thời hạn lưu trữ dữ liệu hồ sơ học tập suốt đời của người học là vĩnh viễn." (NĐ 88/2026, Điều 8.3). Bản tiếng Anh trên trang bị khoá một phần.
- Nông nghiệp: "Khi có chung hệ thống bằng chứng, quyết định sẽ khách quan và dài hạn hơn." (Nhân Dân). Bài không nêu cách thu thập hay phân tích dữ liệu. INSPIRE Mekong là cuộc thi, chưa triển khai đại trà.
</details>

---

## 4. Viết vào bài thi thế nào?
- Dùng khung 4 bước ở đầu file (xem thêm [file 11](11-bang-bai-toan-ky-thuat.md)).
- Ví dụ Việt Nam chỉ cần **1 câu** ở bước ① cho bài có sức nặng, ví dụ: *"Như TP.HCM hiện có gần 2.000 camera giám sát giao thông…"*. **Không nhớ chắc con số thì đừng ghi số.**
- Cách nhanh nhất để nhớ: mỗi lĩnh vực (smart city, y tế, giáo dục, nông nghiệp) nhớ **1 chuyện thật + 1 kỹ thuật chính + 1 ví dụ số**. Bài làm mẫu 1 (smart city) và 3 (y tế) là hai bài **nên đọc kỹ nhất** vì thầy nói sẽ hỏi hai lĩnh vực này.

---
[📚 Mục lục](README.md)
