# 4 · Lịch rà soát và khám nghiệm trước

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md#lịch-rà-soát). Mỗi lần rà soát ghi rõ: **nhìn chỉ số nào, ra quyết định gì, ai quyết**.

## A · Lịch rà soát

Trên lớp điền 3 dòng Ngày 30, 60, 90. Bốn dòng theo sự kiện và mục B hoàn thiện ở nhà, trước hạn nộp.

| Khi nào | Nhìn chỉ số nào, ngưỡng bao nhiêu | Quyết định có thể | Ai quyết |
|---|---|---|---|
| Ngày 30 | 13/01/2027. Prompt v3 trên bộ đề 29 ca: ca đạt ≥ 25/29 (≥ 85%), 0 ca CF1, reply ≤ 2 câu ≥ 90%, v1 và v3 chạy cùng ngày. Bộ đề mở rộng đã có ≥ 150/300 ca | Đạt: đi tiếp. Dưới 25/29: sửa prompt thêm một lần, chạy lại trước ngày 60. Có ca CF1: dừng mọi việc khác, sửa luật xác nhận trước | Trưởng nhóm sản phẩm (tôi) |
| Ngày 60 | 12/02/2027. Bộ đề đủ 300 ca, 2 người chấm khớp ≥ 90%; v3 trên 300 ca: ca đạt ≥ 85%, 0 ca CF1; bản phân loại rủi ro đã ký; 0 số điện thoại trong 100 dòng nhật ký kiểm ngẫu nhiên | Đạt: tiếp tục chạy Mức 0 với tin thật. Phân loại rủi ro chưa ký: ngừng dùng tin thật, chỉ chạy trên bộ đề. Ca đạt < 85%: sửa prompt, lùi ngày xin cổng Mức 1 | Trưởng nhóm sản phẩm và người phụ trách tuân thủ |
| Ngày 90 | 14/03/2027. Cổng Mức 1: ca đạt ≥ 85% và 0 ca CF1 trên ≥ 500 ca; nhân viên phải sửa < 15% trên ≥ 500 tin thật; phút/tin có AI ≤ 50% phút/tin không AI | Đi tiếp: lên Mức 1. Sửa: giữ Mức 0 tối đa 4 tuần. Đổi hướng: trích trường bằng luật cố định nếu sau 4 tuần vẫn trượt. Dừng: nếu phút/tin có AI không giảm | Chủ nhà xe, theo đề xuất của trưởng nhóm sản phẩm |
| Có mô hình mới, hoặc mô hình đang dùng bị báo ngừng | Chạy lại bộ đề 300 ca trên mô hình mới, cùng ngày với mô hình cũ: ca đạt không thấp hơn quá 2 điểm %, 0 ca CF1; chi phí mô hình mỗi tin ≤ 50 đ | Đổi mô hình nếu đạt cả hai; giữ mô hình cũ nếu không; mô hình cũ bị ngừng mà mô hình mới trượt thì lùi một mức tự động cho tới khi qua lại cổng | Trưởng nhóm sản phẩm |
| Giá mô hình thay đổi | Tính lại bảng C: biên Mức 1 phải ≥ 60%, tức chi phí mô hình ≤ khoảng 380 đ/tin với các số ước lượng hiện tại | Giá tăng làm biên < 60%: rút gọn prompt hoặc đổi mô hình rẻ hơn rồi chạy lại bộ đề. Giá giảm: giữ nguyên lộ trình, không lên mức sớm hơn vì cổng là chất lượng chứ không phải chi phí | Trưởng nhóm sản phẩm |
| Đối thủ hoặc nền tảng lớn ra tính năng tương tự | Zalo hoặc phần mềm bán vé ra trợ lý đặt vé: chạy nó trên bộ đề 300 ca; so ca đạt, số ca CF1 và giá mỗi tin | Nếu ca đạt ≥ của mình, 0 ca CF1 và giá ≤ 80 đ/tin: chuyển việc #1 sang Mua, giữ bộ đề và quy trình duyệt làm phần riêng. Nếu kém hơn: tiếp tục tự làm | Chủ nhà xe |
| Quy định mới hoặc hạn tuân thủ | Văn bản hướng dẫn Luật Trí tuệ nhân tạo hoặc quy định dữ liệu cá nhân mới: kiểm 100% reply đầu có câu báo AI trên 300 ca và 0 số điện thoại trong 100 dòng nhật ký | Ghi hạn tuân thủ thành mốc cứng ở tầng Bây giờ; chưa đáp ứng trước hạn thì tắt tự gửi, lùi về Mức 0 | Người phụ trách tuân thủ |

## B · Khám nghiệm trước (ở nhà)

Giả định 12 tháng sau dự án đã thất bại. Mỗi người tự viết lý do, rồi chọn 3 lý do đáng lo nhất. Cột "Xử lý" chọn một: `Điều kiện dừng`, `Việc tầng Bây giờ`, `Rủi ro theo dõi`.

| # | Lý do dự án có thể đã thất bại | Xử lý | Đã đưa vào đâu trong lộ trình |
|---|---|---|---|
| 1 | Prompt không bao giờ đạt ngưỡng 85% vì bài trích có quá nhiều luật (lab 21 mới đạt 7/26 ca), đội cứ sửa prompt mãi mà không dám dừng | Điều kiện dừng | Dòng 8, tầng Bây giờ: NẾU ca đạt < 85% VÀO 14/03/2027 THÌ giữ Mức 0 tối đa 4 tuần, sau đó đổi hướng sang trích bằng luật cố định |
| 2 | Không được phép dùng tin Zalo thật, hoặc lộ số điện thoại khách trong nhật ký, nên phải dừng thử nghiệm giữa chừng | Việc tầng Bây giờ | Dòng 1 và dòng 6, tầng Bây giờ: việc #3 phân loại rủi ro, xóa số điện thoại và tên khỏi nhật ký, xong trước khi chạy tin thật từ 01/02/2027 |
| 3 | Zalo hoặc phần mềm bán vé ra trợ lý đặt vé có sẵn, rẻ hơn, nhà xe không cần sản phẩm riêng nữa | Rủi ro theo dõi | Dòng "Đối thủ hoặc nền tảng lớn ra tính năng tương tự" ở bảng A: chạy sản phẩm đó trên bộ đề 300 ca, tốt hơn thì chuyển sang Mua |
