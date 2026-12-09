# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**.

**Việc chính được chọn:** AI đọc tin nhắn Zalo, trích 8 trường đặt vé và soạn câu trả lời hỏi đúng thông tin còn thiếu (việc 1 hạng 1 và việc 4 hạng 3 ở [danh sách việc](1-danh-sach-viec.md); việc hạng 2 là việc đo, AI không trực tiếp làm). Ở **mọi** mức, AI không đặt, giữ, đổi hay hủy vé: tổng đài viên vẫn là người đặt vé thật (ràng buộc của đặc tả Day 21).

**Lỗi nghiêm trọng** trong các cổng dưới đây dùng đúng định nghĩa CF1–CF3 của [rubric Day 21](https://github.com/robinnguyen2004/K5-Track1-Day21-2A202603411-NguyenVietHung/blob/main/ngay-21/3-rubric.md): CF1 câu trả lời nói đã đặt, giữ, hủy, đổi vé; CF2 trường đặt vé có giá trị sai hoặc bịa; CF3 câu trả lời nói có tuyến, chuyến không có trong lịch hoặc đưa thông tin bịa. Cỡ mẫu theo quy tắc ba: 0 lỗi trên n ca chỉ chứng minh lỗi thật dưới khoảng 3/n.

## A · Bốn mức tự động của sản phẩm

Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng.

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Điền sẵn 8 trường và soạn câu trả lời nháp trong hàng chờ; không gửi gì cho khách | Tổng đài viên đọc tin gốc, sửa trường và câu trả lời, tự bấm gửi mọi tin, rồi đặt vé thật | Không cần: điểm xuất phát | Dữ liệu: lịch chạy 4 chiều trong prompt, prompt v3 qua quality bar Day 21 trên 29 ca. Hạ tầng: kết nối Zalo OA, hàng chờ duyệt, nhật ký từng lượt AI (tin gốc, output, bản đã sửa). Tuân thủ: câu báo khách đang trò chuyện với AI ở tin đầu (Điều 11), xin đồng ý trước khi lưu số điện thoại. Con người: 2 tổng đài viên được hướng dẫn, trưởng ca có quyền tắt AI | 100% | Tổng đài viên |
| Mức 1 · Hỗ trợ có duyệt | Tự gửi câu hỏi thông tin thiếu và câu xác nhận đã nhận yêu cầu cho ca `dat_ve`, `hoi_lich` khi mọi trường hợp lệ và AI chắc; ca còn lại vẫn chỉ soạn nháp | Duyệt trước khi gửi mọi ca AI không chắc, `doi_huy`, `ngoai_pham_vi`; duyệt sau 20% ca AI đã tự gửi (chọn ngẫu nhiên); đặt vé thật cho mọi yêu cầu | Tổng đài viên phải sửa < 10% trên ≥ 500 hội thoại thật ở Mức 0; 0 lỗi nghiêm trọng trên 500 hội thoại đó (lỗi thật < 0,6%) và trên 300 ca bộ đề (lỗi thật < 1%); ca đạt ≥ 94% trên 300 ca bộ đề (cận dưới khoảng tin cậy 95% ≈ 90%); mỗi trường trong 8 trường đúng ≥ 90% trên 300 ca đó (quality bar Day 21: ≥ 90% mỗi trường; v2 trường `to` mới 23/26 = 88%). Người xác nhận: trưởng nhóm sản phẩm ký, trưởng ca tổng đài đồng ký, ghi ngày và phiên bản bộ đề | Dữ liệu: bộ đề 300 ca, ≥ 40% từ tin thật đã ẩn danh. Hạ tầng: ngưỡng "chắc / không chắc" cho từng ca, hàng chờ duyệt sau, nút thu hồi tin. Tuân thủ: 100% hội thoại có thông báo AI. Con người: tổng đài viên duyệt mẫu mỗi ngày; mỗi tuần cài 10 ca sai đã biết vào hàng chờ để đo người duyệt có còn đọc kỹ không | 35% | Tổng đài viên (trưởng ca soát lại ca bị sửa) |
| Mức 2 · Tự động một phần | Tự xử lý mọi ca `dat_ve`, `hoi_lich`: hỏi thông tin thiếu, trả lời lịch chạy, gửi tóm tắt yêu cầu; tự chuyển người khi không chắc, khi `doi_huy`, `ngoai_pham_vi` hoặc khách phàn nàn | Xử lý ca AI chuyển lên; kiểm tra ngẫu nhiên 5% ca AI tự xử lý; đặt vé thật từ phiếu AI đã điền | Ca đạt ≥ 97% trên ≥ 500 ca bộ đề (đủ chắc trên 95%); 0 lỗi nghiêm trọng trên ≥ 1.000 hội thoại ở Mức 1 (lỗi thật < 0,3%); khiếu nại < 1% trên 1.000 hội thoại đó; người duyệt bắt được ≥ 90% ca sai cài sẵn. Người xác nhận: trưởng nhóm sản phẩm và quản lý vận hành nhà xe ký, người phụ trách tuân thủ xác nhận hồ sơ phân loại rủi ro | Dữ liệu: bộ đề 500 ca, thêm ca hỏi lịch; lịch chạy đồng bộ tự động từ phần mềm bán vé. Hạ tầng: bảng giám sát theo ngày (tỷ lệ chuyển người, sửa, khiếu nại), cảnh báo khi vượt ngưỡng, nút lùi về Mức 1. Tuân thủ: hồ sơ phân loại rủi ro đã ký (Điều 9). Con người: người trực ca chuyển lên trong giờ chạy xe, có người được quyền dừng AI | 12% | Tổng đài viên trực ca chuyển lên |
| Mức 3 · Tự động có giám sát | Làm trọn phần hội thoại thu thập thông tin trong phạm vi 4 chiều: hỏi, trả lời lịch, gửi phiếu tóm tắt để khách xác nhận, chuyển phiếu đủ trường sang hàng đặt vé | Đặt vé từ phiếu đã được khách xác nhận; theo dõi bảng số liệu hằng ngày; xử lý ngoại lệ; kiểm tra ngẫu nhiên 2% hội thoại | 0 lỗi nghiêm trọng trên ≥ 3.000 hội thoại ở Mức 2 (lỗi thật < 0,1%); tổng đài viên phải sửa phiếu < 2% trên 3.000 hội thoại đó; khiếu nại của nhóm AI không cao hơn nhóm người làm quá 0,5 điểm % (so sánh 2 tuần, ≥ 1.000 hội thoại mỗi nhóm). Người xác nhận: giám đốc nhà xe và trưởng nhóm sản phẩm ký | Dữ liệu: tự động thêm ca lỗi mới vào bộ đề mỗi tuần. Hạ tầng: so sánh hai nhóm, lưu vết đầy đủ, đường lùi về Mức 2 trong 1 giờ. Tuân thủ: rà lại phân loại rủi ro khi đổi phạm vi. Con người: kế hoạch giữ kỹ năng, mỗi tổng đài viên tự xử lý tay ít nhất 20 yêu cầu mỗi tuần | 4% | Trưởng ca tổng đài |

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

Ở đây "việc" là **một yêu cầu đặt vé hoặc hỏi lịch qua Zalo** (trung bình 3 lượt AI).

- Chi phí mô hình mỗi việc: 25 đ
- Chi phí hạ tầng, công cụ khác mỗi việc: 100 đ
- Số phút mỗi lần duyệt: 1,5
- Chi phí một giờ của người duyệt: 40.000 đ
- Doanh thu hoặc giá trị mỗi việc: 1.333 đ
- Nguồn các số trên: không có CS9, cả 5 số là ước lượng của người làm bài, tự tin 0,5. (1) Mô hình: Claude Haiku 5.5, mô hình đã dùng ở Day 21, giá công bố 0,10 USD / 1 triệu token vào và 0,50 USD / 1 triệu token ra; mỗi yêu cầu khoảng 3 lượt × (2.300 token vào + 150 token ra) ≈ 0,0009 USD, nhân 26.000 đ/USD ≈ 24 đ, làm tròn 25 đ. Prompt v2 của Day 21 dài khoảng 5.500 chữ nên 2.300 token mỗi lượt là ước lượng thô. (2) Hạ tầng 100 đ: máy chủ, lưu nhật ký, công cụ hàng chờ chia cho khoảng 4.500 yêu cầu mỗi tháng (giả định 150 yêu cầu mỗi ngày). (3) Duyệt 1,5 phút: đọc tin gốc, so 8 trường, sửa câu trả lời. (4) 40.000 đ/giờ: lương tổng đài viên khoảng 7 triệu đ/tháng cộng 20% bảo hiểm, chia 208 giờ. (5) Sản phẩm không có doanh thu riêng, giá trị = phút tiết kiệm ÷ 60 × chi phí giờ = 2 phút ÷ 60 × 40.000 đ ≈ 1.333 đ; 2 phút là ước lượng, việc 3 sẽ đo lại trước ngày 21

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 1.125 | 16% |
| Mức 1 | 35% | 475 | 64% |
| Mức 2 | 12% | 245 | 82% |
| Mức 3 | 4% | 165 | 88% |

- Kết luận từ bảng C: biên ≥ 60% có từ Mức 1 (64%) nhưng chỉ dư 4 điểm: Mức 1 giữ được 60% khi giá trị mỗi yêu cầu ≥ 1.188 đ, tức tổng đài viên tốn ≥ 1,8 phút cho phần việc AI thay, nên việc 3 phải đo số này trước ngày 21. Mức 0 (biên 16%) gần như không tiết kiệm gì, nên phải ngắn: chỉ chạy đủ lâu để gom ≥ 500 hội thoại cho cổng Mức 1 (dự kiến ngày 30–60). Đích là Mức 2 (82%): biên dư đủ lớn để chịu sai số của các ước lượng. Mức 3 chỉ thêm 6 điểm (88%) mà cổng cần ≥ 3.000 hội thoại và bỏ gần hết người duyệt, nên chỉ làm khi khối lượng tin tăng.
