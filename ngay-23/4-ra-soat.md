# 4 · Lịch rà soát và khám nghiệm trước

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md#lịch-rà-soát). Mỗi lần rà soát ghi rõ: **nhìn chỉ số nào, ra quyết định gì, ai quyết**.

## A · Lịch rà soát

Trên lớp điền 3 dòng Ngày 30, 60, 90. Bốn dòng theo sự kiện và mục B hoàn thiện ở nhà, trước hạn nộp.

| Khi nào | Nhìn chỉ số nào, ngưỡng bao nhiêu | Quyết định có thể | Ai quyết |
|---|---|---|---|
| Ngày 30 | Prompt v3: 0 lỗi nghiêm trọng, ca đạt ≥ 85% trên 29 ca (chạy 2 lần). Thời gian xử lý tay trung vị (việc 3): ≥ 1,8 phút. Tuần đầu Mức 0: tỷ lệ tổng đài viên phải sửa < 15%; 100% hội thoại có thông báo AI | Tiếp tục gom hội thoại cho cổng Mức 1 / sửa prompt nếu sửa ≥ 15% / đổi điều kiện mở rộng sang Mức 2 nếu xử lý tay < 1,8 phút / tắt AI nếu thiếu thông báo AI | Trưởng nhóm sản phẩm, có ý kiến trưởng ca tổng đài |
| Ngày 60 | Cổng Mức 1: sửa < 10% trên ≥ 500 hội thoại; 0 lỗi nghiêm trọng trên 500 hội thoại và 300 ca bộ đề; ca đạt ≥ 94% trên 300 ca. Điều kiện dừng: sửa ≥ 20% hoặc ≥ 1 vé đặt nhầm do AI | Lên Mức 1 / ở lại Mức 0 và sửa tiếp (sửa 10–20%) / dừng lên Mức 1 (chạm điều kiện dừng), báo lãnh đạo ngay trong tuần | Trưởng nhóm sản phẩm ký, trưởng ca tổng đài đồng ký |
| Ngày 90 | AI tự gửi ≥ 50% yêu cầu, < 5% số đó bị sửa; 0 lỗi nghiêm trọng; biên Mức 1 tính lại bằng số đo thật ≥ 60%; phản hồi đầu tiên trung vị ≤ 2 phút | Đi tiếp: bắt đầu xây Mức 2 / sửa: ở lại Mức 1 thêm 30 ngày / đổi hướng: mua giải pháp có sẵn nếu chưa qua cổng Mức 1 / dừng nếu biên < 40% ở mọi mức | Giám đốc nhà xe, theo đề xuất của trưởng nhóm sản phẩm |
| Có mô hình mới, hoặc mô hình đang dùng bị báo ngừng | Chạy lại toàn bộ bộ đề và 3 ca regression A29–A31 trên mô hình mới: ca đạt không giảm quá 2 điểm %, 0 lỗi nghiêm trọng; tính lại chi phí mỗi yêu cầu; xem lại rủi ro bị nuốt của từng việc | Đổi mô hình / giữ mô hình cũ / lùi một mức trong lúc chạy lại; báo tổng đài viên khi hành vi đổi và theo dõi khiếu nại 2 tuần. Mô hình báo ngừng thì hạn ngừng ghi thành mốc cứng | Kỹ sư chạy bộ đề, trưởng nhóm sản phẩm quyết |
| Giá mô hình thay đổi | Chi phí mô hình mỗi yêu cầu (đang 25 đ); biên của mức đang chạy phải còn ≥ 60%; chi phí mô hình > 200 đ mỗi yêu cầu thì xét mô hình rẻ hơn | Giữ / đổi mô hình rẻ hơn sau khi chạy lại bộ đề / lên mức sớm hơn nếu giá giảm mạnh mà cổng đã qua | Trưởng nhóm sản phẩm |
| Đối thủ hoặc nền tảng lớn ra tính năng tương tự | Chạy bộ đề trên sản phẩm đó (ví dụ trợ lý của Zalo hoặc phần mềm bán vé): ca đạt không thấp hơn của mình quá 5 điểm % và giá ≤ 125 đ mỗi yêu cầu | Chuyển phần trích trường sang `Mua`, giữ phần lịch và luật riêng / giữ tự làm / bỏ việc bị nuốt khỏi lộ trình | Trưởng nhóm sản phẩm đề xuất, giám đốc nhà xe quyết |
| Quy định mới hoặc hạn tuân thủ | 100% hội thoại có thông báo AI; 100% số điện thoại lưu sau khi khách đồng ý; hồ sơ phân loại rủi ro cập nhật trong ≤ 30 ngày sau khi quy định có hiệu lực | Thêm biện pháp kiểm soát và bằng chứng; ghi hạn tuân thủ thành mốc cứng; chưa đủ trước hạn thì lùi về Mức 0 | Người phụ trách tuân thủ, giám đốc nhà xe ký |

## B · Khám nghiệm trước (ở nhà)

Giả định 12 tháng sau dự án đã thất bại. Mỗi người tự viết lý do, rồi chọn 3 lý do đáng lo nhất. Cột "Xử lý" chọn một: `Điều kiện dừng`, `Việc tầng Bây giờ`, `Rủi ro theo dõi`.

| # | Lý do dự án có thể đã thất bại | Xử lý | Đã đưa vào đâu trong lộ trình |
|---|---|---|---|
| 1 | Tin nhắn thật khác xa bộ đề 29 ca tự tạo (viết tắt lạ, gửi ảnh, nhiều yêu cầu trong một tin), nên tổng đài viên phải sửa quá nhiều và AI không bao giờ qua cổng Mức 1. Đây là lý do lớn nhất vì mọi số chất lượng hiện có đều đo trên tin tự tạo | Điều kiện dừng | Dòng 8, tầng Bây giờ: NẾU ngày 60 sửa ≥ 20% trên ≥ 500 hội thoại THÌ dừng lên Mức 1; NẾU ngày 90 chưa qua cổng THÌ chuyển sang đánh giá giải pháp mua sẵn. Phòng sớm bằng việc 2 (≥ 40% bộ đề từ tin thật) |
| 2 | Tổng đài viên quen tay bấm duyệt mà không đọc (thiên lệch tự động), nên vé bị đặt nhầm vẫn lọt dù "có người duyệt", nhà xe mất niềm tin và tắt AI | Việc tầng Bây giờ | Dòng 6, tầng Bây giờ (con người): mỗi tuần cài 10 ca sai đã biết vào hàng chờ, người duyệt phải bắt ≥ 9 ca; cổng Mức 2 đòi bắt ≥ 90% ca sai cài sẵn |
| 3 | Zalo hoặc phần mềm bán vé ra trợ lý đặt vé miễn phí có sẵn lịch chạy, làm phần mình tự xây không còn giá trị | Rủi ro theo dõi | Dòng "Đối thủ hoặc nền tảng lớn ra tính năng tương tự" ở mục A (chạy bộ đề trên sản phẩm đó, chuyển sang `Mua` nếu không kém quá 5 điểm %); dòng 8, tầng Sau này |
