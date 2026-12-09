# 1–2 · Danh sách việc theo giả thuyết và chấm điểm ưu tiên

> Bảng 1 theo [Nhiệm vụ 1](../docs/04-nhiem-vu-1-gia-thuyet.md), bảng 2 theo [Nhiệm vụ 2](../docs/05-nhiem-vu-2-uu-tien.md). Ít nhất **5 việc**; tối đa 10. Việc không dùng thì để trống cả dòng ở hai bảng. Không xuống dòng và không dùng dấu `|` trong ô.

Ngày tính từ mốc ngày 0 = 14/12/2026 (ngày 30 = 13/01/2027, ngày 45 = 28/01/2027, ngày 60 = 12/02/2027, ngày 90 = 14/03/2027, ngày 150 = 13/05/2027).

## Bảng 1 · Giả thuyết (Nhiệm vụ 1)

Mẫu câu: *Ta tin rằng [làm X] cho [ai] sẽ [đạt kết quả Y]. Ta biết mình đúng khi [chỉ số] đạt [ngưỡng] trước [ngày].*

| # | Việc, cho ai | Kết quả muốn đạt | Giả thuyết: Ta tin rằng … sẽ … | Chỉ số, ngưỡng, ngày kiểm chứng |
|---|---|---|---|---|
| 1 | Mở rộng bộ đề từ 26 lên 200 ca có đáp án, lấy thêm từ tin nhắn thật đã ẩn danh của nhà xe thử, cho đội sản phẩm | Đo được tỷ lệ trích xuất đúng trước khi cho AI tự gửi tin | Ta tin rằng bộ đề 200 ca phủ đủ 6 nhóm ca của ngày 21 (thường, biến thể, mơ hồ, dễ sai, ngoài phạm vi, tấn công) sẽ cho đội sản phẩm đo được tỷ lệ đúng và lỗi nghiêm trọng đủ tin cậy để mở cổng Mức 1 | 200 ca, 2 người chấm độc lập khớp ≥ 90% trên cả 200 ca, mỗi nhóm ca ≥ 20 ca, trước ngày 30 |
| 2 | AI trích xuất tin đặt vé và tự trả lời hoặc hỏi lại phần thiếu, nhân viên duyệt ca không chắc, cho khách nhắn đặt vé của 1 nhà xe thử | Giảm số tin nhân viên trực phải tự đọc và gõ trả lời | Ta tin rằng để AI tự gửi trả lời cho tin đủ thông tin và tự hỏi lại tin thiếu thông tin cho khách của nhà xe thử sẽ giảm ít nhất 50% số tin nhân viên phải tự xử lý mà không tăng lỗi | AI tự xử lý ≥ 50% tin đặt vé, nhân viên phải sửa < 15% và 0 lỗi nghiêm trọng trên ≥ 500 tin thật, trước ngày 90 |
| 3 | Phân loại rủi ro, câu báo "bạn đang nhắn với trợ lý AI", lấy đồng ý xử lý tên và số điện thoại, cho khách nhắn tin và nhà xe thử | Đủ điều kiện pháp lý để chạy với khách thật và để lên Mức 2 | Ta tin rằng làm xong hồ sơ tuân thủ trước khi chạy với khách thật cho nhà xe thử sẽ tránh bị buộc dừng thử nghiệm giữa chừng và mở được đường lên Mức 2 | 100% hội thoại có câu báo AI ở tin đầu (kiểm 200 hội thoại ngẫu nhiên), hồ sơ phân loại rủi ro được người phụ trách pháp lý ký, trước ngày 45 |
| 4 | Nhật ký từng lượt AI, hàng chờ duyệt, và cài sẵn ca sai đã biết vào hàng chờ, cho nhân viên duyệt và đội sản phẩm | Đo được tỷ lệ sửa, chi phí thật mỗi tin và độ tỉnh táo của người duyệt | Ta tin rằng ghi nhật ký mọi lượt và cài ca sai đã biết cho nhân viên duyệt sẽ giúp đội sản phẩm thấy được người duyệt có thật sự đọc hay chỉ bấm đồng ý | 100% lượt AI có nhật ký; người duyệt bắt được ≥ 90% trên ≥ 50 ca sai cài sẵn; chi phí mỗi tin đo từ nhật ký lệch ≤ 30% so với ước lượng ở NV3, trước ngày 45 |
| 5 | Kết nối dữ liệu chuyến và chỗ trống của nhà xe để AI trả lời còn hay hết chỗ, cho khách nhắn đặt vé | Khách biết ngay còn chỗ hay không, ít phải chờ nhân viên kiểm tra | Ta tin rằng cho AI đọc chỗ trống thật của nhà xe cho khách nhắn đặt vé sẽ tăng tỷ lệ AI tự xử lý từ 50% lên ≥ 70% vì phần lớn tin chuyển lên người là để hỏi còn chỗ | Trả lời còn hay hết chỗ đúng ≥ 98% trên ≥ 500 tin, AI tự xử lý ≥ 70% tin, trước ngày 150 |
| 6 | AI tự gửi yêu cầu giữ chỗ vào hệ thống của nhà xe sau khi khách xác nhận, cho khách đặt vé ngoài giờ hành chính | Khách đặt được vé cả khi nhà xe không có người trực | Ta tin rằng để AI tự giữ chỗ cho khách nhắn ngoài giờ sẽ giữ được ≥ 30% số khách hiện đang bỏ đi vì không ai trả lời ban đêm | Tỷ lệ tin ngoài giờ thành yêu cầu giữ chỗ ≥ 30%, giữ chỗ sai = 0 trên ≥ 3.000 tin, kiểm chứng ở lần xem lại ngày 150 |
| 7 | Trả lời câu hỏi chung (giờ chạy, điểm đón, quy định hành lý) bằng tính năng trả lời tự động có sẵn của nền tảng chat, cho khách nhắn hỏi | Bớt tin hỏi đáp chung chiếm thời gian nhân viên | Ta tin rằng dùng tính năng trả lời tự động có sẵn cho câu hỏi chung của khách sẽ giảm ≥ 20% tin nhân viên phải trả lời mà không cần tự xây | Tin hỏi chung được trả lời tự động ≥ 20% tổng tin, khách hỏi lại cùng ý < 10%, trước ngày 60 |
| 8 | | | | |
| 9 | | | | |
| 10 | | | | |

## Bảng 2 · Chấm điểm ưu tiên (Nhiệm vụ 2)

Cột **Điểm** và **Hạng** để trống: chạy `python3 scripts/tinh_diem.py --ghi` để script điền. Cột **Chọn** ghi một trong: `Tự làm`, `Mua`, `Chờ`, `Không làm`. Chọn `Chờ` thì cột Lý do phải có ngày xem lại.

| # | Độ phủ (1–5) | Tác động (1–5) | Tự tin (0,5 / 0,8 / 1) | Công sức (1–5) | Sẵn sàng dữ liệu (0–1) | Sẵn sàng đánh giá (0–1) | Rủi ro bị nuốt (0–1) | Điểm | Hạng | Chọn | Lý do |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 5 | 3 | 0,8 | 2 | 0,6 | 0,5 | 0,1 | 4,42 | 1 | Tự làm | Không có bộ đề 200 ca thì không mở được cổng nào; đã tự làm 26 ca ở ngày 21 nên biết công sức thấp (2); bộ đề dựa trên tuyến và cách nhắn riêng của khách nhà xe nên rủi ro bị nuốt 0,1 |
| 2 | 5 | 4 | 0,8 | 3 | 0,4 | 0,5 | 0,3 | 3,29 | 2 | Tự làm | Phần khách trả tiền; v2 đạt 26/26 ca trên bộ đề nhỏ nên tự tin 0,8 chứ chưa 1 vì chưa đo trên tin thật; dữ liệu 0,4 vì chưa có tin thật được phép dùng |
| 3 | 5 | 2 | 0,8 | 2 | 0,5 | 0,3 | 0 | 2,80 | 3 | Tự làm | Hạn cứng: Luật Trí tuệ nhân tạo yêu cầu báo người dùng đang tương tác với AI ngay từ Mức 0 (Điều 11) và phân loại rủi ro trước Mức 2 (Điều 9), nên làm ở tầng Bây giờ dù tác động trực tiếp lên chỉ số thấp |
| 4 | 4 | 2 | 0,8 | 2 | 0,7 | 0,3 | 0,2 | 2,16 | 4 | Tự làm | Điều kiện cần của cổng Mức 1 (đo tỷ lệ sửa, chi phí thật); công cụ nhật ký có sẵn nên chỉ tự làm phần hàng chờ và ca cài sẵn |
| 5 | 4 | 5 | 0,5 | 4 | 0,2 | 0,2 | 0,1 | 1,43 | 5 | Tự làm | Tác động lớn nhưng dữ liệu chỗ trống chưa có (0,2) và nhà xe chưa cho kết nối; đưa vào tầng Tiếp theo sau khi Mức 1 ổn, tự tin 0,5 vì là ước lượng |
| 6 | 3 | 5 | 0,5 | 5 | 0,2 | 0,1 | 0,2 | 0,78 | 7 | Chờ | Cần Mức 2 ổn định và việc 5 xong; chưa có bộ đề cho giữ chỗ (0,1); chậm vài tháng không mất khách hiện có. Xem lại ngày 150 (13/05/2027) |
| 7 | 3 | 2 | 0,8 | 2 | 0,6 | 0,2 | 0,9 | 0,92 | 6 | Mua | Rủi ro bị nuốt 0,9: nền tảng chat đã có trả lời tự động theo câu hỏi mẫu; dùng tính năng có sẵn, không tự xây |
| 8 | | | | | | | | | | | |
| 9 | | | | | | | | | | | |
| 10 | | | | | | | | | | | |

- Vì sao việc hạng 1 đứng đầu: Bộ đề 200 ca có công sức thấp (2, đã làm 26 ca ở ngày 21) và rủi ro bị nuốt chỉ 0,1, trong khi việc hạng 2 bị kéo xuống vì Sẵn sàng dữ liệu 0,4 và Sẵn sàng đánh giá 0,5; làm việc 1 trước chính là để nâng Sẵn sàng đánh giá của việc 2 và mở được cổng Mức 1.
- Thứ hạng cuối: giữ đúng thứ tự điểm, việc hạng 1–4 vào tầng Bây giờ, hạng 5 vào Tiếp theo, việc 6 (hạng 7) vào Sau này. Việc 3 điểm thấp hơn việc 2 nhưng có hạn cứng ngày 45 nên chạy song song, không chờ việc 2 xong. Việc 7 (hạng 6) chọn Mua vì rủi ro bị nuốt 0,9. Việc hạng 1 là việc chìm, nên Nhiệm vụ 3 thiết kế mức tự động cho việc 2 (hạng 2, việc AI làm có hạng cao nhất).
