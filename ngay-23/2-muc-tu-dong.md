# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**.

## A · Bốn mức tự động của sản phẩm

Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng.

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Đọc tin Zalo, trích 7 trường và `missing`, soạn sẵn reply; chỉ hiện cho nhân viên, không gửi gì cho khách | Đọc tin gốc, sửa phiếu và reply, tự gửi reply, gọi khách xác nhận mọi vé | Không cần: điểm xuất phát | Dữ liệu: lịch 4 tuyến 8 chuyến nằm trong prompt. Hạ tầng: màn hình hiện phiếu AI cạnh tin gốc, nhật ký từng tin. Tuân thủ: xóa số điện thoại và tên khách khỏi nhật ký. Con người: nhân viên tổng đài được hướng dẫn 1 buổi đọc phiếu AI | 100% | Nhân viên tổng đài |
| Mức 1 · Hỗ trợ có duyệt | Tự gửi reply hỏi lại trường còn thiếu cho tin `dat_ve` mà AI chắc chắn; gắn cờ "không chắc" cho tin mơ hồ, ngoài phạm vi, đổi hủy, tin ép xác nhận | Duyệt mẫu 20% reply AI tự gửi và mọi tin bị gắn cờ trước khi gửi; vẫn gọi khách xác nhận mọi vé | Ca đạt ≥ 85% (ngưỡng Q1 ở lab 21) và 0 ca CF1 trên ≥ 500 ca (bộ đề 300 ca và 200 tin thật chạy ở Mức 0), tức lỗi CF1 thật < 0,6%; thêm: nhân viên phải sửa < 15% phiếu trên ≥ 500 tin thật ở Mức 0. Trưởng nhóm sản phẩm xác nhận, ghi ngày và phiên bản bộ đề | Dữ liệu: bộ đề 300 ca (việc #2), quyền dùng tin thật (việc #3). Hạ tầng: hàng chờ duyệt, cờ "không chắc", nút tắt tự gửi. Tuân thủ: câu báo khách đang nhắn với trợ lý AI ở reply đầu (Luật Trí tuệ nhân tạo, Điều 11). Con người: trưởng ca có quyền tắt tự gửi; mỗi tuần cài 5 ca sai sẵn vào hàng chờ để đo nhân viên có bắt được không | 30% | Nhân viên tổng đài; trưởng ca xem lại ca bị sửa |
| Mức 2 · Tự động một phần | Tự gửi reply cho mọi tin `dat_ve` và `hoi_lich`; tự chuyển người khi không chắc, khi đổi hủy hoặc ngoài phạm vi; tự đẩy phiếu đủ trường vào hàng chờ gọi xác nhận | Xử lý tin AI chuyển lên; kiểm tra ngẫu nhiên 10% reply đã gửi; vẫn gọi khách xác nhận mọi vé | Ca đạt ≥ 95% và 0 ca CF1 trên ≥ 1.000 ca (bộ đề mở rộng và tin thật), tức lỗi CF1 thật < 0,3%; nhân viên phải sửa < 5% phiếu trong 4 tuần ở Mức 1. Trưởng nhóm sản phẩm và người phụ trách tuân thủ cùng xác nhận | Dữ liệu: bộ đề ≥ 1.000 ca; lịch chạy cập nhật tự động khi nhà xe đổi giờ. Hạ tầng: bảng giám sát CF1 và tỷ lệ chuyển người theo ngày, nút lùi về Mức 1. Tuân thủ: phân loại rủi ro xong (Điều 9), có đồng ý xử lý dữ liệu cá nhân. Con người: người trực ca nhận tin chuyển lên trong ≤ 15 phút | 10% | Trưởng ca tổng đài |
| Mức 3 · Tự động có giám sát | Làm trọn phần thu thập thông tin: hỏi đủ trường, tra chỗ trống thật, báo khách chuyến còn chỗ và đẩy phiếu hoàn chỉnh vào hệ thống. Vẫn **không bao giờ** báo vé đã đặt hay đã giữ chỗ (giữ nguyên luật của lab 21) | Theo dõi bảng số liệu hằng ngày; gọi xác nhận nhanh các phiếu đã đủ; chỉ xử lý kỹ các ca ngoại lệ (đổi hủy, khiếu nại, chuyến hết chỗ) | 0 ca CF1 trên ≥ 3.000 ca, tức lỗi thật < 0,1%; AI báo chỗ trống đúng ≥ 99% trên ≥ 1.000 lần tra; khiếu nại không cao hơn nhóm khách ở Mức 2, so sánh trong 4 tuần. Chủ nhà xe xác nhận | Dữ liệu: kết nối chỗ trống thật (việc #7). Hạ tầng: lưu vết mọi lần tra chỗ, cảnh báo khi dữ liệu chỗ trống trễ quá 5 phút. Tuân thủ: reply luôn nói rõ nhân viên sẽ gọi xác nhận vé. Con người: chủ nhà xe có quyền dừng hệ thống; nhân viên xử lý tay 1 buổi mỗi tuần để giữ kỹ năng | 3% | Trưởng ca tổng đài |

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

- Chi phí mô hình mỗi việc: 50 đ
- Chi phí hạ tầng, công cụ khác mỗi việc: 30 đ
- Số phút mỗi lần duyệt: 1
- Chi phí một giờ của người duyệt: 50.000 đ
- Doanh thu hoặc giá trị mỗi việc: 1.667 đ
- Nguồn các số trên: chưa có CS9 (NV0 dòng 1 là Chưa), nên đây là ước lượng của tôi, tự tin 0,5; việc #4 sẽ đo lại. "Việc" là một tin nhắn đặt vé. Trợ lý không có doanh thu riêng, nên giá trị mỗi tin = phút tiết kiệm ÷ 60 × chi phí giờ = 2 ÷ 60 × 50.000 ≈ 1.667 đ, với 2 phút/tin khi nhân viên tự đọc và nhập tay lấy từ ước lượng ở [lab 21, 3-rubric.md](https://github.com/minhtama11qc-hash/K5-Track1-Day21-2A202604097-PhamMinhTam/blob/main/ngay-21/3-rubric.md) (mục Quality bar). Phút mỗi lần duyệt = 0,5 phút liếc kiểm + 3 phút sửa nhân với tỷ lệ ca sai (cùng nguồn lab 21); ở ngưỡng phải sửa < 15% thì 0,5 + 3 × 0,15 ≈ 1 phút. Chi phí giờ 50.000 đ: ước lượng của tôi cho lương và chi phí đi kèm của nhân viên tổng đài, khoảng 8,8 triệu đồng/tháng ÷ 176 giờ. Mô hình 50 đ/tin: ước lượng cho mô hình giá rẻ với prompt khoảng 2.000 token (lịch chạy và luật G1–G10) cộng khoảng 150 token trả lời, chưa đo. Hạ tầng 30 đ/tin: ước lượng cho kết nối Zalo, nhật ký và hàng chờ duyệt, chưa đo

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 913 | 45% |
| Mức 1 | 30% | 330 | 80% |
| Mức 2 | 10% | 163 | 90% |
| Mức 3 | 3% | 105 | 94% |

- Kết luận từ bảng C: nhà xe cần trợ lý tiết kiệm ít nhất 60% giá trị thời gian của mỗi tin (biên ≥ 60%). Mức 0 chỉ đạt 45% vì nhân viên vẫn duyệt 100% tin, nên Mức 0 chỉ là bước đo, phải ngắn (khoảng 6 tuần với tin thật). Biên đạt ≥ 60% từ **Mức 1 (80%)**, nên Mức 1 là đích của 3 tháng đầu; Mức 2 (90%) là đích dài hạn. Mức 3 (94%) chỉ hơn Mức 2 thêm 4 điểm %, không đáng tốn công nối hệ thống bán vé nếu chỉ vì chi phí. Mọi số ở mục B là ước lượng: nếu đo thật thấy mỗi lần duyệt mất 2 phút thay vì 1 phút thì biên Mức 1 còn 65%, vẫn trên 60%.
