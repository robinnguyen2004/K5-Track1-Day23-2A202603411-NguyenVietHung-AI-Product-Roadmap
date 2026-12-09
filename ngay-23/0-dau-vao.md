# 0 · Đầu vào, mục tiêu và chỉ số

> Điền theo [Nhiệm vụ 0](../docs/03-nhiem-vu-0-dau-vao.md). Có thì tận dụng, chưa có thì ghi việc cần làm. Cả hai lối đều đủ điểm; dùng số thật từ buổi trước được cộng điểm thưởng.

Sản phẩm dùng lại từ [Lab Day 21](https://github.com/robinnguyen2004/K5-Track1-Day21-2A202603411-NguyenVietHung) (repo Public). Nhà xe Đồng Hành là nhà xe hư cấu, bộ đề do người làm bài tự tạo, không có dữ liệu khách thật; các con số dưới đây là kết quả đánh giá thật của Lab Day 21 (prompt v2, Claude Haiku 5.5, 26 ca dataset v1.0).

## A · Nhóm đã có gì

Cột "Có / Chưa" ghi đúng một chữ: `Có` hoặc `Chưa`.

| # | Đầu vào | Có / Chưa | Nếu có: tên file, link hoặc con số dùng lại | Dùng ở đâu, hoặc việc cần làm nếu chưa có |
|---|---|---|---|---|
| 1 | Kinh tế sản phẩm (CS9): chi phí mỗi việc, biên lợi nhuận, kịch bản, điều kiện dừng | Chưa | Không có file CS9 cho sản phẩm này | Ước lượng nhanh giá trị mỗi yêu cầu đặt vé = phút tổng đài viên tiết kiệm × chi phí giờ (2 phút × 40.000 đ/giờ ≈ 1.333 đ, tự tin 0,5). Kiểm chứng bằng việc 3 ở Nhiệm vụ 1: bấm giờ ≥ 200 yêu cầu thật trước ngày 21 |
| 2 | Tài liệu yêu cầu sản phẩm, ghi chép phỏng vấn khách | Có | Đặc tả task Day 21: [1-task.md](https://github.com/robinnguyen2004/K5-Track1-Day21-2A202603411-NguyenVietHung/blob/main/ngay-21/1-task.md) (8 trường, 5 ràng buộc, luật G1–G9, lịch chạy 4 chiều). Chưa có ghi chép phỏng vấn khách | Nguồn cho danh sách việc và giả thuyết ở Nhiệm vụ 1 (việc 1, 4, 6); ràng buộc "AI không đặt vé" giữ ở mọi mức tự động |
| 3 | Bộ bằng chứng: kết quả đánh giá, danh sách rủi ro, báo cáo chạy thử | Có | Kết quả v1 → v2 và danh sách lỗi nghiêm trọng CF1–CF3: [5-decision.md](https://github.com/robinnguyen2004/K5-Track1-Day21-2A202603411-NguyenVietHung/blob/main/ngay-21/5-decision.md), [4-analysis.md](https://github.com/robinnguyen2004/K5-Track1-Day21-2A202603411-NguyenVietHung/blob/main/ngay-21/4-analysis.md). v2: 21/26 ca đạt (81%), 3 ca lỗi nghiêm trọng (A05, A22, A14), quyết định ITERATE | Kết quả đánh giá → việc 1 (gỡ 3 lỗi nghiêm trọng) và cổng Mức 1 ở Nhiệm vụ 3; định nghĩa CF1–CF3 dùng làm "lỗi nghiêm trọng" trong mọi cổng |
| 4 | Bộ đề chuẩn, báo cáo đánh giá, cổng phát hành | Có | Bộ đề 29 ca v1.1: [2-dataset.csv](https://github.com/robinnguyen2004/K5-Track1-Day21-2A202603411-NguyenVietHung/blob/main/ngay-21/2-dataset.csv). Quality bar trong [3-rubric.md](https://github.com/robinnguyen2004/K5-Track1-Day21-2A202603411-NguyenVietHung/blob/main/ngay-21/3-rubric.md): 0 lỗi nghiêm trọng, ca đạt ≥ 85%, mỗi trường ≥ 90%, điểm reply ≥ 1,5/2 | Quality bar → cổng của việc 1 và nền cho cổng Mức 1. Bộ đề mới 29 ca, dưới 200 ca và chưa có tin thật → việc 2 "mở rộng bộ đề lên 300 ca" ở tầng Bây giờ |
| 5 | Kế hoạch tuân thủ: phân loại rủi ro, dữ liệu cá nhân | Chưa | Chưa có cho sản phẩm này | Việc 5 ở tầng Bây giờ: câu báo khách đang trò chuyện với AI từ Mức 0 (Luật Trí tuệ nhân tạo, Điều 11), bước xin đồng ý trước khi lưu số điện thoại, hồ sơ phân loại rủi ro (Điều 9) ký xong trước khi lên Mức 2 |
| 6 | Bảng theo dõi chỉ số, luật xử lý ngày 30/60/90 | Chưa | Chưa có. Day 21 chỉ có luật Ship / Iterate / Revert cho một lần sửa prompt | Dùng lịch rà soát mẫu ở Nhiệm vụ 4 (`4-ra-soat.md`), giữ cách viết luật quyết định chốt trước khi đo của Day 21; không thêm việc |

## B · Mục tiêu và chỉ số

- Chỉ số Sao Bắc Đẩu: số yêu cầu đặt vé qua Zalo được ghi nhận đủ và đúng thông tin chuyến (0 trường sai) và có phản hồi đầu tiên cho khách trong 5 phút, đếm mỗi tuần.
- Chỉ số đầu vào 1: tỷ lệ ca đạt trên bộ đề (8/8 trường đúng, 0 lỗi nghiêm trọng), đo mỗi lần đổi prompt hoặc mô hình; hiện 81% (21/26, v2 Day 21).
- Chỉ số đầu vào 2: tỷ lệ yêu cầu mà tổng đài viên không phải sửa trường hoặc câu trả lời AI soạn, đo mỗi tuần (%).
- Chỉ số đầu vào 3: thời gian phản hồi đầu tiên cho khách, trung vị theo phút, đo mỗi tuần.
