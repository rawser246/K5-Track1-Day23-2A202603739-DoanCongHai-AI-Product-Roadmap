# 4 · Bảng Bây giờ / Tiếp theo / Sau này

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md). Mỗi tầng 1–2 việc lấy từ [danh sách việc](1-danh-sach-viec.md) và [các mức tự động](2-muc-tu-dong.md).
>
> - **Bây giờ (0–3 tháng):** cam kết, có ngày giao. Đủ **8/8 dòng**.
> - **Tiếp theo (3–6 tháng):** định hướng. Có giả thuyết, chỉ số và **ngày ra quyết định**; chưa hứa ngày giao.
> - **Sau này (6–12 tháng):** khám phá. Ít chi tiết, **không ghi ngày**; ghi điều kiện để xem lại hoặc bỏ.

Ngày 0 = 14/12/2026. Quy mô thử: 1 nhà xe, ước khoảng 60 tin đặt vé mỗi ngày (ước lượng), cao hơn trong mùa Tết; đủ 500 tin trong khoảng 10 ngày.

| Dòng | Bây giờ (0–3 tháng) | Tiếp theo (3–6 tháng) | Sau này (6–12 tháng) |
|---|---|---|---|
| 1. Việc chính | Bộ đề 200 ca (việc 1), hồ sơ tuân thủ (việc 3), nhật ký và hàng chờ duyệt (việc 4); chạy Mức 0 với 1 nhà xe thử từ ngày 30 rồi lên Mức 1 cho việc trích xuất và trả lời tin đặt vé (việc 2) | Kết nối dữ liệu chỗ trống của nhà xe (việc 5) và lên Mức 2 cho việc trả lời tin đặt vé | AI tự gửi yêu cầu giữ chỗ cho khách nhắn ngoài giờ (việc 6), Mức 3 |
| 2. Giả thuyết | Ta tin rằng để AI tự trả lời tin đủ thông tin và tự hỏi lại tin thiếu sẽ giảm ít nhất một nửa số tin nhân viên trực phải tự xử lý mà không tăng lỗi | Ta tin rằng khi AI đọc được chỗ trống thật, phần lớn tin đang phải chuyển người (hỏi còn chỗ) sẽ được AI tự xử lý | Ta tin rằng giữ chỗ tự động ngoài giờ sẽ giữ được khách đang bỏ đi vì không có người trả lời ban đêm |
| 3. Chỉ số và ngưỡng | AI tự xử lý ≥ 50% tin đặt vé; nhân viên phải sửa < 15%; 0 lỗi nghiêm trọng trên ≥ 500 tin thật | AI tự xử lý ≥ 70% tin; trả lời còn hay hết chỗ đúng ≥ 98% trên ≥ 500 tin; khiếu nại < 1% | Tin ngoài giờ thành yêu cầu giữ chỗ ≥ 30%; giữ chỗ sai = 0 trên ≥ 3.000 tin |
| 4. Mức tự động | Mức 0 → Mức 1 | Mức 1 → Mức 2 | Mức 2 → Mức 3 |
| 5. Cổng đánh giá | Lên Mức 1: nhân viên sửa < 15% trên ≥ 500 tin thật ở Mức 0, 0 lỗi nghiêm trọng trên 500 tin đó (lỗi thật < 0,6%), bộ đề 200 ca đạt case_pass ≥ 85% (ngưỡng ngày 21, v2 đã đạt 26/26 trên 26 ca); trưởng nhóm sản phẩm xác nhận | Lên Mức 2: đúng đủ trường ≥ 97% trên ≥ 500 ca bộ đề; 0 lỗi nghiêm trọng trên ≥ 1.000 tin thật ở Mức 1 (lỗi thật < 0,3%); khiếu nại < 1%; trưởng nhóm sản phẩm và đại diện nhà xe ký | Lên Mức 3: 0 lỗi nghiêm trọng và 0 giữ chỗ sai trên ≥ 3.000 tin (lỗi thật < 0,1%); khiếu nại < 0,5%; giám đốc sản phẩm và chủ nhà xe ký |
| 6. Điều kiện cần | Dữ liệu: thỏa thuận cho dùng tin nhắn đã ẩn danh của nhà xe thử, bộ đề 200 ca trước ngày 30. Hạ tầng: nhật ký từng lượt, hàng chờ duyệt, nút lùi mức trước ngày 45. Tuân thủ: câu báo đang nhắn với AI từ tin đầu, đồng ý xử lý tên và số điện thoại, phân loại rủi ro ký trước ngày 45. Con người: 2 nhân viên duyệt, cài 5% ca sai đã biết | Dữ liệu: kết nối chỗ trống tự cập nhật, bộ đề 500 ca. Hạ tầng: bảng giám sát theo ngày, cảnh báo vượt ngưỡng. Tuân thủ: hồ sơ phân loại rủi ro đã ký. Con người: trực ca chuyển lên trong 5 phút | Kết nối giữ chỗ hai chiều với hệ thống nhà xe; đánh giá lại rủi ro vì AI tác động lên giao dịch; người có quyền dừng hệ thống trực cả ngày đêm |
| 7. Căn cứ kinh tế | Ước lượng ở NV3 (không có CS9): Mức 0 lỗ 16%, Mức 1 biên 54%, chưa đạt 60%, nên chỉ chạy 1 nhà xe thử và giữ Mức 0 ngắn. Bằng chứng chất lượng từ ngày 21: v1 đạt 16/24 ca, v2 đạt 26/26 ca và 0/26 lỗi nghiêm trọng sau một vòng sửa prompt, nên chi phí làm cho đạt cổng thấp | Mức 2 biên 74% (chi phí 260 đ mỗi hội thoại so với giá 1.000 đ): đây là mức có lãi đủ để ký thêm nhà xe | Mức 3 biên 81%, chỉ thêm 7 điểm so với Mức 2; chỉ làm nếu giữ chỗ tự động mang thêm khách mới chứ không chỉ cắt chi phí duyệt |
| 8. Điều kiện dừng | NẾU vào ngày 90 (14/03/2027), trên ≥ 500 tin thật, nhân viên phải sửa > 25% hoặc có ≥ 1 lỗi nghiêm trọng THÌ lùi về Mức 0 và dừng ký thêm nhà xe cho tới khi sửa xong; NẾU vào ngày 90 AI tự xử lý dưới 30% tin THÌ đổi hướng sang bán công cụ gợi ý cho nhân viên nhà xe tự dùng (giữ Mức 0) | NẾU khiếu nại > 2% trên 1.000 tin hoặc có ≥ 1 lỗi nghiêm trọng ở Mức 2 THÌ lùi về Mức 1 | NẾU nền tảng bán vé lớn ra giữ chỗ tự động miễn phí cho nhà xe THÌ bỏ việc này và chuyển sang Mua |

- Ngày giao của tầng Bây giờ: ngày 75 (27/02/2027), bật Mức 1 cho nhà xe thử nếu đã qua cổng; bộ đề 200 ca giao ngày 30 (13/01/2027), hồ sơ tuân thủ và nhật ký giao ngày 45 (28/01/2027). Không đổi mức trong tuần cao điểm Tết (quanh 06/02/2027).
- Ngày ra quyết định của tầng Tiếp theo: ngày 150 (13/05/2027), quyết định có lên Mức 2 và ký thêm nhà xe hay không.
