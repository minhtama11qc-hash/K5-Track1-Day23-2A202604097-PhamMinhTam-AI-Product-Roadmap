# 1–2 · Danh sách việc theo giả thuyết và chấm điểm ưu tiên

> Bảng 1 theo [Nhiệm vụ 1](../docs/04-nhiem-vu-1-gia-thuyet.md), bảng 2 theo [Nhiệm vụ 2](../docs/05-nhiem-vu-2-uu-tien.md). Ít nhất **5 việc**; tối đa 10. Việc không dùng thì để trống cả dòng ở hai bảng. Không xuống dòng và không dùng dấu `|` trong ô.

## Bảng 1 · Giả thuyết (Nhiệm vụ 1)

Mẫu câu: *Ta tin rằng [làm X] cho [ai] sẽ [đạt kết quả Y]. Ta biết mình đúng khi [chỉ số] đạt [ngưỡng] trước [ngày].*

| # | Việc, cho ai | Kết quả muốn đạt | Giả thuyết: Ta tin rằng … sẽ … | Chỉ số, ngưỡng, ngày kiểm chứng |
|---|---|---|---|---|
| 1 | Prompt v3 sửa 3 nhóm lỗi đã đo ở lab 21, cho nhân viên tổng đài | Tăng tỷ lệ ca đạt (chỉ số đầu vào 1) từ 19% lên mức ship | Ta tin rằng giữ 2 luật của v2 (`missing`, lịch chạy), thêm ngày hôm nay vào prompt, vẫn trích trường khi intent khác `dat_ve` và giới hạn reply 2 câu sẽ giúp nhân viên tổng đài nhận được phiếu đặt vé đúng mà không phải sửa, vì lab 21 cho thấy phần lớn ca trượt nằm ở `missing`, giờ và ngày | Ca đạt ≥ 85% (≥ 25/29 ca bộ đề v1.1), reply ≤ 2 câu ≥ 90%, 0 ca CF1; v1 và v3 chạy cùng ngày; kiểm trước 15/01/2027 |
| 2 | Mở rộng bộ đề từ 29 lên 300 ca, cho đội sản phẩm (việc chìm) | Có cổng đủ cỡ mẫu trước khi bật cho nhân viên | Ta tin rằng bộ đề 300 ca có đáp án, chấm bởi 2 người, sẽ cho phép chứng minh tỷ lệ xác nhận nhầm dưới khoảng 1% thay vì dưới 11,5% như bộ 26 ca hiện tại | ≥ 300 ca, mỗi nhóm tình huống ≥ 30 ca, 2 người chấm độc lập khớp ≥ 90% ở 7 trường và `missing`; xong trước 31/01/2027 |
| 3 | Phân loại rủi ro và quy trình dữ liệu cá nhân, cho khách nhắn Zalo và nhà xe (việc chìm) | Được phép dùng tin thật để đo và chạy thử | Ta tin rằng có bản phân loại rủi ro, xóa số điện thoại và tên khách khỏi nhật ký, và câu báo "anh/chị đang nhắn với trợ lý AI" sẽ cho phép chạy thử Mức 1 với tin thật mà không lộ dữ liệu khách | Bản phân loại rủi ro được người phụ trách tuân thủ ký; 100% reply đầu tiên trên 300 ca có câu báo AI; 0 số điện thoại trong 100 dòng nhật ký kiểm ngẫu nhiên; xong trước 31/01/2027 |
| 4 | Đo kinh tế mỗi tin, cho chủ nhà xe (việc chìm, thay cho CS9 chưa có) | Biết trợ lý có đáng tiền không | Ta tin rằng khi tỷ lệ ca sai ≤ 16,7%, trợ lý sẽ giảm thời gian nhân viên mỗi tin từ khoảng 2 phút xuống ≤ 1 phút (ước lượng ở lab 21), đủ bù chi phí mô hình | Bấm giờ ≥ 100 tin có AI và ≥ 100 tin không AI; phút/tin có AI ≤ 50% phút/tin không AI; chi phí mô hình mỗi tin ghi được bằng đồng; kiểm trước 28/02/2027 |
| 5 | Chạy thử Mức 1: AI điền sẵn phiếu đặt vé và soạn reply, nhân viên tổng đài duyệt mọi tin | Tăng Sao Bắc Đẩu qua chỉ số đầu vào 2 và 3 | Ta tin rằng phiếu điền sẵn sẽ giúp nhân viên tổng đài gọi xác nhận nhanh hơn mà không tăng lỗi, vì nhân viên chỉ cần liếc kiểm thay vì đọc và nhập tay | Nhân viên phải sửa < 15% tin trên ≥ 500 tin, 0 ca CF1, thời gian xác nhận trung vị giảm ≥ 30% so với 2 tuần chạy Mức 0; kiểm trước 14/06/2027 |
| 6 | Tự gửi reply cho tin hỏi lịch chạy (`hoi_lich`) không cần duyệt, cho khách hỏi giờ xe | Khách hỏi lịch được trả lời ngay; nhân viên chỉ còn xử lý tin đặt, đổi, hủy | Ta tin rằng câu hỏi lịch chỉ cần tra 8 chuyến cố định nên AI trả lời gần như luôn đúng; tự gửi sẽ cho khách câu trả lời trong 1 phút mà không tăng khiếu nại | Đúng ≥ 97% trên ≥ 500 tin hỏi lịch, 0 ca bịa chuyến, ≥ 90% tin hỏi lịch được trả lời trong ≤ 1 phút; kiểm trước 30/06/2027 |
| 7 | Nối hệ thống bán vé để AI báo còn chỗ, cho khách đặt vé | Giảm số lần nhân viên gọi lại chỉ để báo hết chỗ | Ta tin rằng khi AI biết chỗ trống thật, khách sẽ chọn ngay chuyến còn chỗ và nhân viên bớt các cuộc gọi báo hết chỗ | Tỷ lệ yêu cầu phải gọi lại báo hết chỗ giảm ≥ 50%; AI báo chỗ đúng ≥ 99% trên ≥ 1.000 lần tra; kiểm trước 30/09/2027 |
| 8 | Trả lời câu hỏi chung (thời tiết, điểm du lịch Sa Pa, Đà Nẵng), cho khách nhắn Zalo | Khách hỏi chung quay lại đặt vé | Ta tin rằng trả lời câu hỏi du lịch chung sẽ giữ khách trong hội thoại và làm họ đặt vé nhiều hơn | ≥ 20% khách hỏi chung đặt vé trong 7 ngày sau đó, trên ≥ 200 khách; kiểm trước 30/06/2027 |
| 9 | | | | |
| 10 | | | | |

## Bảng 2 · Chấm điểm ưu tiên (Nhiệm vụ 2)

Cột **Điểm** và **Hạng** để trống: chạy `python3 scripts/tinh_diem.py --ghi` để script điền. Cột **Chọn** ghi một trong: `Tự làm`, `Mua`, `Chờ`, `Không làm`. Chọn `Chờ` thì cột Lý do phải có ngày xem lại.

| # | Độ phủ (1–5) | Tác động (1–5) | Tự tin (0,5 / 0,8 / 1) | Công sức (1–5) | Sẵn sàng dữ liệu (0–1) | Sẵn sàng đánh giá (0–1) | Rủi ro bị nuốt (0–1) | Điểm | Hạng | Chọn | Lý do |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 5 | 4 | 0,8 | 2 | 0,5 | 0,6 | 0,3 | 5,27 | 1 | Tự làm | Mọi tin đều đi qua prompt (phủ 5). Tự tin 0,8 chứ không 1: lab 21 đo được 2 luật của v2 sửa đúng `time` 26/26 và phân tích phụ cho 12/26 ca đạt, nhưng chưa có lần chạy nào gần ngưỡng 85%. Sẵn sàng dữ liệu 0,5 vì tin nhắn là giả lập; đánh giá 0,6 vì có bộ đề 29 ca và rubric nhưng dưới 200 ca. Bị nuốt 0,3: lịch chạy và luật G1–G10 là của riêng nhà xe |
| 2 | 5 | 3 | 0,8 | 3 | 0,4 | 0,6 | 0,1 | 2,85 | 3 | Tự làm | Tự tin 0,8: lý do khá chắc bằng phép tính (theo quy tắc ba, 0 lỗi trên 26 ca chỉ chứng minh lỗi dưới khoảng 11,5%, cần 300 ca để xuống khoảng 1%), nhưng chưa đo được 2 người chấm có khớp nhau không. Mọi cổng ở NV3 cần bộ đề này (phủ 5). Dữ liệu 0,4: chưa có quyền dùng tin thật, phải chờ việc #3 hoặc viết thêm tin giả lập. Bộ đề riêng của nhà xe nên bị nuốt 0,1 |
| 3 | 5 | 3 | 0,8 | 2 | 0,3 | 0,3 | 0,1 | 3,71 | 2 | Tự làm | Hạn cứng: phân loại rủi ro phải xong trước Mức 2, và việc #2, #4, #5 cần quyền dùng tin thật. NV0 dòng 5 là Chưa nên dữ liệu và đánh giá chỉ 0,3. Quy trình dữ liệu của chính nhà xe, mô hình nền không làm thay (0,1) |
| 4 | 3 | 4 | 0,5 | 2 | 0,3 | 0,5 | 0 | 2,10 | 4 | Tự làm | Thay cho CS9 còn Chưa ở NV0. Tự tin 0,5 vì số 2 phút và 0,5 + 3 phút mỗi tin ở lab 21 chỉ là ước lượng. Dữ liệu 0,3 vì chưa bấm giờ tin thật nào. Số đo của riêng nhà xe, không thể bị nuốt (0) |
| 5 | 4 | 5 | 0,5 | 4 | 0,3 | 0,4 | 0,2 | 1,52 | 5 | Tự làm | Tác động 5 vì chạm thẳng Sao Bắc Đẩu, nhưng tự tin 0,5 vì chưa thử với nhân viên nào và công sức 4 (giao diện phiếu, hàng chờ duyệt, nhật ký). Dữ liệu 0,3 phụ thuộc việc #3. Làm sau việc #1–#3 vì cần cổng và quyền dữ liệu trước |
| 6 | 2 | 3 | 0,5 | 2 | 0,8 | 0,3 | 0,3 | 0,99 | 6 | Chờ | Dữ liệu 0,8 vì lịch chỉ có 8 chuyến cố định, nhưng đánh giá 0,3: bộ đề hiện có rất ít ca `hoi_lich`. Phủ 2 vì chỉ một phần tin là hỏi lịch. Tự gửi không duyệt là Mức 2, cần Mức 1 qua cổng trước. Xem lại ngày 14/06/2027, cùng ngày ra quyết định của việc #5 |
| 7 | 4 | 4 | 0,5 | 5 | 0,1 | 0,1 | 0,2 | 0,79 | 7 | Chờ | Công sức 5 (nối hệ thống bán vé), chưa có dữ liệu chỗ trống lẫn cách đo (0,1). Chưa biết hệ thống bán vé có cho kết nối không. Xem lại ngày 30/06/2027, khi việc #5 đã có số đo |
| 8 | 2 | 1 | 0,5 | 2 | 0,2 | 0,1 | 0,9 | 0,16 | 8 | Không làm | Bị nuốt 0,9: mô hình nền miễn phí đã trả lời câu hỏi du lịch chung khá tốt. Việc không nối về Sao Bắc Đẩu (xác nhận đúng chuyến) và kéo AI ra ngoài phạm vi đặt vé. Ghi lại để không bị đề xuất lại mỗi quý |
| 9 | | | | | | | | | | | |
| 10 | | | | | | | | | | | |

- Vì sao việc hạng 1 đứng đầu: prompt v3 có điểm cơ bản cao nhất (5 × 4 × 0,8 ÷ 2 = 8) vì phủ mọi tin mà công sức chỉ 2, và tự tin 0,8 dựa trên số đo ở lab 21 (2 luật của v2 sửa đúng `time` 26/26 ca). Hai hệ số AI chỉ kéo điểm xuống vừa phải: sẵn sàng trung bình 0,55 (có bộ đề 29 ca và rubric) và rủi ro bị nuốt 0,3 (lịch chạy và luật riêng của nhà xe), nên còn 5,27, cao hơn việc #3 (3,71) vốn bị kéo xuống vì sẵn sàng chỉ 0,3.
- Thứ tự đưa vào tầng Bây giờ giữ đúng hạng 1–3: cả ba đều chọn `Tự làm`, không đổi thứ hạng.
