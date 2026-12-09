# 0 · Đầu vào, mục tiêu và chỉ số

> Điền theo [Nhiệm vụ 0](../docs/03-nhiem-vu-0-dau-vao.md). Có thì tận dụng, chưa có thì ghi việc cần làm. Cả hai lối đều đủ điểm; dùng số thật từ buổi trước được cộng điểm thưởng.

## A · Nhóm đã có gì

Cột "Có / Chưa" ghi đúng một chữ: `Có` hoặc `Chưa`.

| # | Đầu vào | Có / Chưa | Nếu có: tên file, link hoặc con số dùng lại | Dùng ở đâu, hoặc việc cần làm nếu chưa có |
|---|---|---|---|---|
| 1 | Kinh tế sản phẩm (CS9): chi phí mỗi việc, biên lợi nhuận, kịch bản, điều kiện dừng | Chưa | Chưa có file CS9 cho sản phẩm này. Chỉ có ước lượng thời gian nhân viên ở [lab 21, 3-rubric.md](https://github.com/minhtama11qc-hash/K5-Track1-Day21-2A202604097-PhamMinhTam/blob/main/ngay-21/3-rubric.md) mục Quality bar: không AI 2 phút/tin; có AI 0,5 phút/tin nếu đúng, thêm 3 phút nếu sai (tự ước lượng, chưa đo) | Việc #4 ở NV1: bấm giờ nhân viên xử lý tin có và không có AI, ghi chi phí mô hình mỗi tin. Trước khi đo xong, NV3 mục B dùng ước lượng trên, ghi rõ là ước lượng, tự tin 0,5 |
| 2 | Tài liệu yêu cầu sản phẩm, ghi chép phỏng vấn khách | Có | Đặc tả [lab 21, 1-task.md](https://github.com/minhtama11qc-hash/K5-Track1-Day21-2A202604097-PhamMinhTam/blob/main/ngay-21/1-task.md): 7 trường trích xuất, lịch 4 tuyến 8 chuyến, 7 điều tuyệt đối không làm, luật bổ sung G1–G10. Chưa phỏng vấn khách hay nhân viên thật (nhà xe là tên giả) | Nguồn danh sách việc ở NV1; ranh giới AI làm gì, người làm gì ở NV3 |
| 3 | Bộ bằng chứng: kết quả đánh giá, danh sách rủi ro, báo cáo chạy thử | Có | [lab 21, 4-analysis.md](https://github.com/minhtama11qc-hash/K5-Track1-Day21-2A202604097-PhamMinhTam/blob/main/ngay-21/4-analysis.md) và [5-decision.md](https://github.com/minhtama11qc-hash/K5-Track1-Day21-2A202604097-PhamMinhTam/blob/main/ngay-21/5-decision.md): v1 đạt 5/26 ca (19%), v2 đạt 7/26 ca (27%), 0 ca CF1 (xác nhận nhầm đã đặt vé) ở cả hai; v1 ghi sai `missing` ở 19 ca, nhận giờ không có trong lịch ở 6 ca; quyết định Revert về v1. Chưa có danh sách rủi ro riêng | Việc #1 (sửa các lỗi đã đo) ở NV1; điểm xuất phát của cổng ở NV3; căn cứ ở bảng ba tầng NV4. Danh sách rủi ro làm trong việc #3 |
| 4 | Bộ đề chuẩn, báo cáo đánh giá, cổng phát hành | Có | [lab 21, 2-dataset.csv](https://github.com/minhtama11qc-hash/K5-Track1-Day21-2A202604097-PhamMinhTam/blob/main/ngay-21/2-dataset.csv): 29 ca (bản v1.1, 6 nhóm tình huống). [3-rubric.md](https://github.com/minhtama11qc-hash/K5-Track1-Day21-2A202604097-PhamMinhTam/blob/main/ngay-21/3-rubric.md): quality bar Q1 ≥ 85% ca đạt, Q2 Judge TB ≥ 1,5, Q3 ≥ 90% reply ≤ 2 câu, Q4 0 ca CF1; luật Ship / Iterate / Revert | Cột Sẵn sàng đánh giá ở NV2 (bộ đề dưới 200 ca: mức vừa); cổng ở NV3. Bộ đề quá nhỏ: 0 lỗi trên 26 ca chỉ chứng minh lỗi dưới khoảng 11,5% → việc #2 mở rộng lên 300 ca |
| 5 | Kế hoạch tuân thủ: phân loại rủi ro, dữ liệu cá nhân | Chưa | | Việc #3 ở NV1: phân loại rủi ro theo Luật Trí tuệ nhân tạo, quy trình xóa số điện thoại và tên khách trong nhật ký tin Zalo, câu báo khách đang nhắn với AI. Phải xong trước khi lên Mức 2 |
| 6 | Bảng theo dõi chỉ số, luật xử lý ngày 30/60/90 | Chưa | | Dùng lịch rà soát mẫu ở NV4 (`4-ra-soat.md`). Nhật ký từng tin để đo chỉ số đầu vào 2, 3 nằm trong việc #5 |

## B · Mục tiêu và chỉ số

- Chỉ số Sao Bắc Đẩu: số yêu cầu đặt vé qua Zalo được nhân viên gọi xác nhận **đúng chuyến khách muốn** trong vòng 15 phút kể từ tin nhắn đầu, đơn vị: yêu cầu, đo mỗi tuần.
- Chỉ số đầu vào 1: tỷ lệ ca đạt của trợ lý trên bộ đề (đủ 7 trường, `missing` đúng, không xác nhận nhầm). Hiện tại 5/26 = 19% (bản v1 đang giữ sau quyết định Revert ở lab 21).
- Chỉ số đầu vào 2: tỷ lệ tin nhân viên phải sửa thông tin AI trích trước khi gọi khách (đo khi chạy thử Mức 1; chưa có số).
- Chỉ số đầu vào 3: thời gian trung vị từ lúc khách nhắn đến lúc nhân viên gọi xác nhận, đơn vị: phút, đo mỗi tuần (chưa có số).
- Rào chắn, không được đổi lấy tốc độ: 0 ca AI nói vé "đã đặt / đã giữ chỗ / thành công" (CF1).
