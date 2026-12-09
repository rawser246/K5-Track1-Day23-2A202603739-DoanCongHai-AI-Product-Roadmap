# 4 · Lịch rà soát và khám nghiệm trước

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md#lịch-rà-soát). Mỗi lần rà soát ghi rõ: **nhìn chỉ số nào, ra quyết định gì, ai quyết**.

## A · Lịch rà soát

Trên lớp điền 3 dòng Ngày 30, 60, 90. Bốn dòng theo sự kiện và mục B hoàn thiện ở nhà, trước hạn nộp.

| Khi nào | Nhìn chỉ số nào, ngưỡng bao nhiêu | Quyết định có thể | Ai quyết |
|---|---|---|---|
| Ngày 30 | Bộ đề đủ 200 ca, 2 người chấm khớp ≥ 90%; case_pass trên bộ đề ≥ 85% và 0 lỗi nghiêm trọng; nhà xe thử đã ký cho dùng tin nhắn | Đạt: bật Mức 0 với nhà xe thử. Bộ đề chưa đủ hoặc case_pass < 85%: lùi bật Mức 0 thêm 2 tuần, sửa prompt theo ca lỗi | Trưởng nhóm sản phẩm |
| Ngày 60 | Ở Mức 0 đã có ≥ 500 tin thật; nhân viên phải sửa < 15%; 0 lỗi nghiêm trọng; câu báo AI có ở 100% hội thoại; chi phí mỗi hội thoại đo từ nhật ký ≤ 210 đ (ước lượng 160 đ cộng 30%) | Qua cổng: chuẩn bị bật Mức 1 ngày 75 (sau cao điểm Tết). Sửa 15–25%: ở lại Mức 0, sửa prompt và bộ đề. Chi phí vượt 210 đ: tính lại biên trước khi lên mức | Trưởng nhóm sản phẩm |
| Ngày 90 | Ở Mức 1: AI tự xử lý ≥ 50% tin; nhân viên sửa < 15%; 0 lỗi nghiêm trọng trên ≥ 500 tin; người duyệt bắt ≥ 90% ca sai cài sẵn | Đi tiếp: giữ Mức 1, bắt đầu việc 5. Sửa: tỷ lệ tự xử lý 30–50% thì chỉnh ngưỡng tin cậy. Lùi mức: sửa > 25% hoặc ≥ 1 lỗi nghiêm trọng. Đổi hướng: tự xử lý < 30% thì chuyển sang bán công cụ gợi ý | Giám đốc sản phẩm cùng trưởng nhóm sản phẩm |
| Có mô hình mới, hoặc mô hình đang dùng bị báo ngừng | Chạy lại bộ đề 200 ca (và tập giữ kín) trên mô hình mới: case_pass ≥ 85%, 0 lỗi nghiêm trọng, không tụt ca nào đang đạt; chi phí mô hình mỗi hội thoại | Đạt và rẻ hơn: đổi mô hình, báo nhân viên duyệt, theo dõi khiếu nại 2 tuần. Tụt ca hoặc có lỗi nghiêm trọng: giữ mô hình cũ; mô hình cũ sắp ngừng thì lùi một mức trong lúc sửa | Kỹ sư chạy bộ đề; trưởng nhóm sản phẩm quyết |
| Giá mô hình thay đổi | Biên theo mức ở bảng C tính lại: Mức 2 còn ≥ 60% không; chi phí mô hình mỗi hội thoại tăng > 50% so với 60 đ | Biên Mức 2 < 60%: thử mô hình rẻ hơn trên bộ đề, hoặc tăng giá thu nhà xe. Giá giảm mạnh: cân nhắc hạ giá để ký thêm nhà xe, không lên mức sớm hơn cổng | Giám đốc sản phẩm |
| Đối thủ hoặc nền tảng lớn ra tính năng tương tự | Tính năng mới có trích xuất tin đặt vé tiếng Việt đúng ≥ 90% trên bộ đề 200 ca của mình không; nhà xe thử có định chuyển không | Đạt ≥ 90% và miễn phí: bỏ việc bị nuốt, chuyển sang Mua phần đó, giữ phần dựa trên dữ liệu riêng của nhà xe (chỗ trống, tuyến). Dưới 90%: giữ lộ trình, dùng kết quả so sánh để bán | Giám đốc sản phẩm |
| Quy định mới hoặc hạn tuân thủ | Số yêu cầu mới phải đáp ứng và hạn hiệu lực; 100% hội thoại vẫn có câu báo AI; hồ sơ phân loại rủi ro còn đúng với mức đang chạy | Thêm biện pháp kiểm soát và bằng chứng; ghi hạn tuân thủ thành mốc cứng ở tầng Bây giờ; chưa đáp ứng kịp thì lùi về mức thấp hơn mà quy định cho phép | Người phụ trách pháp lý cùng giám đốc sản phẩm |

## B · Khám nghiệm trước (ở nhà)

Giả định 12 tháng sau dự án đã thất bại. Mỗi người tự viết lý do, rồi chọn 3 lý do đáng lo nhất. Cột "Xử lý" chọn một: `Điều kiện dừng`, `Việc tầng Bây giờ`, `Rủi ro theo dõi`.

| # | Lý do dự án có thể đã thất bại | Xử lý | Đã đưa vào đâu trong lộ trình |
|---|---|---|---|
| 1 | AI đạt bộ đề nhưng trên tin thật vẫn xác nhận đặt vé giả hoặc bịa giá (lỗi adversarial của v1 ngày 21), khách ra bến không có vé, nhà xe bỏ dịch vụ | Điều kiện dừng | Dòng 8 tầng Bây giờ: ≥ 1 lỗi nghiêm trọng trên ≥ 500 tin vào ngày 90 thì lùi về Mức 0 và dừng ký thêm nhà xe |
| 2 | Không có đủ tin nhắn thật được phép dùng nên bộ đề chỉ là tin tự viết, cổng đo sai và không có bằng chứng tuân thủ khi cơ quan quản lý hỏi | Việc tầng Bây giờ | Dòng 6 tầng Bây giờ (thỏa thuận dùng tin đã ẩn danh, đồng ý xử lý dữ liệu, phân loại rủi ro trước ngày 45); việc 1 và việc 3 ở danh sách việc |
| 3 | Một nền tảng bán vé lớn hoặc nền tảng chat ra trợ lý đặt vé miễn phí cho nhà xe, khách hàng không còn lý do trả 1.000 đ mỗi hội thoại | Rủi ro theo dõi | Dòng "Đối thủ hoặc nền tảng lớn ra tính năng tương tự" ở bảng A: so trên bộ đề 200 ca, đạt ≥ 90% thì chuyển sang Mua phần bị nuốt |
