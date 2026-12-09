# 1–2 · Danh sách việc theo giả thuyết và chấm điểm ưu tiên

> Bảng 1 theo [Nhiệm vụ 1](../docs/04-nhiem-vu-1-gia-thuyet.md), bảng 2 theo [Nhiệm vụ 2](../docs/05-nhiem-vu-2-uu-tien.md). Ít nhất **5 việc**; tối đa 10. Việc không dùng thì để trống cả dòng ở hai bảng. Không xuống dòng và không dùng dấu `|` trong ô.

Quy ước ngày: **ngày 0** là ngày bắt đầu lộ trình (dự kiến Thứ Hai 2026-12-14); "ngày N" tính từ ngày 0. Một "yêu cầu" là một khách nhắn Zalo để đặt vé hoặc hỏi lịch, có thể gồm vài lượt nhắn. Nguồn việc: đặc tả và báo cáo đánh giá Day 21 (việc 1, 4, 6), các dòng `Chưa` và bộ đề quá nhỏ ở Nhiệm vụ 0 (việc 2, 3, 5), ý tưởng mở rộng (việc 7, 8, 9).

## Bảng 1 · Giả thuyết (Nhiệm vụ 1)

Mẫu câu: *Ta tin rằng [làm X] cho [ai] sẽ [đạt kết quả Y]. Ta biết mình đúng khi [chỉ số] đạt [ngưỡng] trước [ngày].*

| # | Việc, cho ai | Kết quả muốn đạt | Giả thuyết: Ta tin rằng … sẽ … | Chỉ số, ngưỡng, ngày kiểm chứng |
|---|---|---|---|---|
| 1 | Gỡ 3 lỗi nghiêm trọng còn lại của trợ lý bằng prompt v3, cho khách đặt vé và tổng đài viên | Trợ lý qua quality bar của Day 21 (chỉ số đầu vào 1) | Ta tin rằng thêm luật "điểm đi, điểm đến chỉ nhận Hà Nội, Đà Nẵng, Sa Pa; nơi khác để trống" và "thiếu điểm đi thì hỏi mở, không liệt kê đầu tuyến" sẽ gỡ 3 lỗi nghiêm trọng còn lại (A05, A22, A14) mà không làm trượt ca nào đang đạt | Trên 29 ca bộ đề v1.1, chạy 2 lần: 0 lỗi nghiêm trọng, ca đạt ≥ 85% (v2 đang 81%), mỗi trường ≥ 90%, 0 ca thụt lùi, trước ngày 14 |
| 2 | Mở rộng bộ đề từ 29 lên 300 ca, có ca lấy từ tin nhắn Zalo thật đã ẩn danh, cho nhóm sản phẩm và người ký cổng | Đo được tỷ lệ đúng và lỗi nghiêm trọng đủ cỡ mẫu để ký cổng Mức 1 | Ta tin rằng bộ đề 300 ca (≥ 40% từ tin thật đã xóa tên, số điện thoại) có đáp án do 2 người chấm sẽ cho phép chứng minh lỗi nghiêm trọng dưới 1% trước khi cho AI tự gửi tin | Đủ 300 ca, 2 người chấm độc lập khớp ≥ 90% trước khi hòa giải, 6 nhóm tình huống, mỗi nhóm ≥ 30 ca, trước ngày 45 |
| 3 | Đo thời gian tổng đài viên xử lý tay một yêu cầu đặt vé, cho quản lý nhà xe | Kiểm chứng biến kinh tế nguy hiểm nhất: giá trị mỗi yêu cầu, hiện chỉ là ước lượng 2 phút | Ta tin rằng phần việc AI thay (đọc tin, tra lịch, hỏi lại thông tin thiếu, gõ 8 trường) tốn của tổng đài viên ít nhất 1,8 phút mỗi yêu cầu, đủ để Mức 1 đạt biên ≥ 60% | Bấm giờ ≥ 200 yêu cầu thật trong 2 tuần: trung vị ≥ 1,8 phút mỗi yêu cầu, trước ngày 21 |
| 4 | Hàng chờ duyệt: AI điền sẵn 8 trường và soạn câu trả lời, tổng đài viên duyệt rồi gửi (Mức 0), cho tổng đài viên và khách nhắn Zalo | Tổng đài viên xử lý mỗi yêu cầu nhanh hơn, khách nhận phản hồi đầu tiên sớm hơn (chỉ số đầu vào 2, 3) | Ta tin rằng đưa cho tổng đài viên bản nháp 8 trường và câu hỏi thông tin thiếu sẽ rút thời gian phản hồi đầu tiên cho khách xuống ≤ 2 phút mà không làm tăng vé đặt nhầm | Trên ≥ 500 hội thoại thật: tổng đài viên phải sửa < 10%, thời gian phản hồi đầu tiên trung vị ≤ 2 phút, 0 vé đặt nhầm do trường AI điền sai, trước ngày 60 |
| 5 | Tuân thủ: báo khách đang trò chuyện với AI, xin đồng ý xử lý dữ liệu cá nhân, phân loại rủi ro, cho khách và nhà xe | Đủ điều kiện pháp lý để chạy Mức 0 ngay và để được lên Mức 2 | Ta tin rằng câu thông báo AI ở tin đầu, bước xin đồng ý trước khi lưu số điện thoại và hồ sơ phân loại rủi ro sẽ cho phép chạy thật mà không vi phạm Luật Trí tuệ nhân tạo (Điều 9, 11) và quy định về dữ liệu cá nhân | Kiểm 200 hội thoại: 100% có thông báo AI ở tin đầu, 100% số điện thoại chỉ lưu sau khi khách đồng ý, trước ngày 30; hồ sơ phân loại rủi ro có chữ ký người phụ trách tuân thủ trước ngày 90 |
| 6 | AI tự trả lời câu hỏi lịch chạy và tự hỏi thông tin thiếu, chuyển người khi không chắc (Mức 2), cho khách nhắn Zalo | Khách hỏi lịch được trả lời ngay; tổng đài viên chỉ đọc ca khó | Ta tin rằng với lịch chạy cố định 4 chiều, cho AI tự trả lời câu hỏi lịch và tự hỏi thông tin thiếu sẽ giảm ≥ 60% số yêu cầu tổng đài viên phải đọc | AI tự xử lý ≥ 60% yêu cầu, đúng ≥ 97% trên ≥ 500 ca bộ đề, khiếu nại < 1% hội thoại, trước ngày 150 |
| 7 | Tóm tắt các hội thoại chưa xong cuối ca, cho trưởng ca tổng đài | Bàn giao ca nhanh, không sót yêu cầu đang dở | Ta tin rằng bản tóm tắt tự động các hội thoại chưa xong sẽ giúp trưởng ca bàn giao ca trong ≤ 5 phút mà không bỏ sót khách | Thời gian bàn giao trung vị ≤ 5 phút, 0 yêu cầu dở bị bỏ sót trong 20 lần bàn giao liên tiếp, trước ngày 120 |
| 8 | AI tự giữ chỗ tạm trong phần mềm bán vé khi khách đủ thông tin, cho khách đặt vé | Khách có chỗ ngay, không phải chờ tổng đài viên | Ta tin rằng cho AI giữ chỗ tạm 15 phút khi đủ 5 trường bắt buộc sẽ tăng tỷ lệ yêu cầu thành vé | Tỷ lệ yêu cầu đủ thông tin thành vé tăng ≥ 10 điểm % so với nhóm không dùng, 0 chỗ giữ sai trên ≥ 1.000 lượt, đo trong 4 tuần, trước ngày 300 |
| 9 | Trả lời mọi câu hỏi du lịch chung (ăn ở Sa Pa, thời tiết), cho khách nhắn Zalo | Khách quay lại kênh Zalo của nhà xe nhiều hơn | Ta tin rằng trả lời câu hỏi du lịch chung sẽ làm khách quay lại đặt vé nhiều hơn | Tỷ lệ khách quay lại đặt vé trong 90 ngày tăng ≥ 5 điểm %, trước ngày 180 |
| 10 | | | | |

## Bảng 2 · Chấm điểm ưu tiên (Nhiệm vụ 2)

Cột **Điểm** và **Hạng** để trống: chạy `python3 scripts/tinh_diem.py --ghi` để script điền. Cột **Chọn** ghi một trong: `Tự làm`, `Mua`, `Chờ`, `Không làm`. Chọn `Chờ` thì cột Lý do phải có ngày xem lại.

Mốc thang tự đặt trước khi chấm: Độ phủ 5 = gần như mọi yêu cầu Zalo trong một quý, 3 = khoảng một phần ba, 1 = vài người; Công sức 1 = vài ngày một người, 3 = vài người-tuần, 5 = nhiều người-tháng. Không việc nào tự tin 1, vì chưa có số đo trên tin nhắn thật.

| # | Độ phủ (1–5) | Tác động (1–5) | Tự tin (0,5 / 0,8 / 1) | Công sức (1–5) | Sẵn sàng dữ liệu (0–1) | Sẵn sàng đánh giá (0–1) | Rủi ro bị nuốt (0–1) | Điểm | Hạng | Chọn | Lý do |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 3 | 4 | 0,8 | 1 | 0,7 | 0,6 | 0,2 | 7,13 | 1 | Tự làm | Điều kiện chặn: quality bar Day 21 đòi 0 lỗi nghiêm trọng, v2 còn 3. Dựa trên lịch và luật riêng của nhà xe (rủi ro bị nuốt 0,2); bộ đề, rubric, script chấm đã có (đánh giá 0,6); công sức 1. Tự tin 0,8 vì hai lần sửa ở Day 21 (Δ1, Δ2) gỡ đúng lỗi đã nhắm, nhưng prompt v3 chưa chạy |
| 2 | 5 | 3 | 0,8 | 3 | 0,4 | 0,6 | 0,1 | 2,85 | 4 | Tự làm | Hạng 4 nhưng vào tầng Bây giờ cùng việc hạng 3: cổng Mức 1 cần ≥ 300 ca để chứng minh lỗi < 1% (quy tắc ba), bộ đề hiện 29 ca tự tạo. Dữ liệu 0,4 vì phải xin quyền và ẩn danh tin thật; là tài sản riêng, khó bị nuốt (0,1) |
| 3 | 5 | 2 | 0,8 | 1 | 0,5 | 0,6 | 0 | 6,20 | 2 | Tự làm | Chưa có CS9 nên giá trị mỗi yêu cầu là ước lượng; mọi biên ở Nhiệm vụ 3 phụ thuộc số này. Công sức 1 (bấm giờ 2 tuần), quy trình riêng của nhà xe nên rủi ro bị nuốt 0. Trung vị < 1,8 phút thì Mức 1 không đạt biên 60% |
| 4 | 5 | 4 | 0,8 | 3 | 0,6 | 0,6 | 0,3 | 3,63 | 3 | Tự làm | Phần lõi: lịch, luật 8 trường, quy tắc không xác nhận đặt vé là riêng của nhà xe (rủi ro bị nuốt 0,3). Dữ liệu 0,6: lịch có, tin thật chưa xin quyền; đánh giá 0,6: bộ đề 29 ca, dưới 200. Tự tin 0,8: 81% ca đạt mới đo trên tin tự tạo |
| 5 | 5 | 2 | 0,8 | 2 | 0,5 | 0,3 | 0,1 | 2,66 | 5 | Tự làm | Hạn cứng nên vào tầng Bây giờ dù hạng 5: thông báo AI bắt buộc từ Mức 0 (Điều 11), phân loại rủi ro phải xong trước Mức 2 (Điều 9). Đánh giá 0,3 vì Nhiệm vụ 0 ghi kế hoạch tuân thủ `Chưa` |
| 6 | 3 | 3 | 0,5 | 2 | 0,7 | 0,3 | 0,3 | 1,43 | 6 | Tự làm | Lịch cố định 4 chiều (dữ liệu 0,7) nhưng đánh giá 0,3: bộ đề có ít ca hỏi lịch và rubric Day 21 chưa phạt reply không nêu giờ (ca A09). Tự tin 0,5 vì chưa biết tỷ lệ tin hỏi lịch. Làm ở tầng Tiếp theo khi bộ đề đủ 500 ca |
| 7 | 2 | 2 | 0,5 | 1 | 0,6 | 0,2 | 0,8 | 0,84 | 7 | Mua | Rủi ro bị nuốt 0,8: tóm tắt hội thoại là việc chung, mô hình nền và công cụ chăm sóc khách hàng đã làm sẵn. Dùng tính năng có sẵn, không tự xây |
| 8 | 4 | 4 | 0,5 | 5 | 0,2 | 0,1 | 0,3 | 0,78 | 8 | Chờ | Công sức 5, dữ liệu 0,2 (chưa có API phần mềm bán vé), đánh giá 0,1; cần Mức 2 qua cổng trước để biết AI đủ đúng. Xem lại ngày 180 |
| 9 | 2 | 1 | 0,5 | 3 | 0,1 | 0 | 0,9 | 0,10 | 9 | Không làm | Rủi ro bị nuốt 0,9: mô hình miễn phí đã trả lời câu hỏi du lịch tốt; đánh giá 0 vì không định nghĩa được câu trả lời đúng; không phục vụ việc ghi nhận đúng yêu cầu đặt vé. Ghi lại để không bị đề xuất lại mỗi quý |
| 10 | | | | | | | | | | | |

- Vì sao việc hạng 1 đứng đầu: việc 1 có công sức thấp nhất (1, vài ngày một người) mà tác động 4, vì gỡ lỗi nghiêm trọng là điều kiện chặn của quality bar; rủi ro bị nuốt chỉ 0,2 vì dựa trên lịch và luật riêng của nhà xe, nên điểm cơ bản 9,6 sau hai hệ số AI vẫn còn 7,13, gần gấp đôi việc hạng 3.
