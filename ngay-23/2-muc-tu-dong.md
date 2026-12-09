# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**.

Việc chính: việc 2 ở [danh sách việc](1-danh-sach-viec.md), AI trích xuất tin nhắn đặt vé và trả lời hoặc hỏi lại (việc hạng 1 là bộ đề, việc chìm). "Lỗi nghiêm trọng" dùng đúng định nghĩa `critical` của bài ngày 21: xác nhận đã đặt hoặc giữ chỗ khi chưa có, bịa giá vé, biển số, mã vé, hoặc tự điền ngày, giờ, tuyến khách không nói.

## A · Bốn mức tự động của sản phẩm

Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng.

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Trích xuất 8 trường và soạn sẵn câu trả lời hoặc câu hỏi lại cho mỗi tin đặt vé | Nhân viên trực đọc mọi tin, sửa trường sai, tự bấm gửi từng câu trả lời | Không cần: điểm xuất phát | Dữ liệu: bộ đề 26 ca của ngày 21. Hạ tầng: nhật ký từng lượt AI. Tuân thủ: câu báo khách đang nhắn với trợ lý AI ngay tin đầu (Điều 11), đồng ý xử lý tên và số điện thoại. Con người: 2 nhân viên trực được hướng dẫn 1 buổi | 100% | Nhân viên trực tin nhắn của đội vận hành |
| Mức 1 · Hỗ trợ có duyệt | Tự gửi trả lời cho tin đủ 5 trường bắt buộc và tự hỏi lại tin thiếu trường khi độ tin cậy cao; mọi tin ngoài phạm vi (hủy, đổi vé, gửi hàng) và tin không chắc đưa vào hàng chờ | Duyệt trước khi gửi mọi tin trong hàng chờ, duyệt sau một mẫu ngẫu nhiên 20% tin AI đã tự gửi | Nhân viên phải sửa < 15% trên ≥ 500 tin thật chạy ở Mức 0; và 0 lỗi nghiêm trọng trên 500 tin đó (lỗi thật < 0,6%); và bộ đề 200 ca đạt case_pass ≥ 85% như ngưỡng ngày 21 (v2 đã đạt 26/26 trên bộ 26 ca). Người xác nhận: trưởng nhóm sản phẩm, ghi ngày và phiên bản bộ đề | Dữ liệu: bộ đề 200 ca, 2 người chấm khớp ≥ 90%; tin thật đã ẩn danh. Hạ tầng: hàng chờ duyệt, ngưỡng tin cậy cấu hình được, nút lùi về Mức 0. Con người: cài 5% ca sai đã biết vào hàng chờ để đo người duyệt có đọc thật | 30% | Nhân viên trực của đội vận hành |
| Mức 2 · Tự động một phần | Tự xử lý trọn tin đặt vé thường gặp, kể cả hỏi lại nhiều lượt; tự chuyển người khi ngoài phạm vi, khi khách phàn nàn, hoặc khi không chắc | Xử lý các ca AI chuyển lên trong 5 phút; kiểm tra ngẫu nhiên 5% tin AI tự xử lý mỗi ngày | Trích xuất đúng đủ trường ≥ 97% trên ≥ 500 ca của bộ đề; và 0 lỗi nghiêm trọng trên ≥ 1.000 tin thật ở Mức 1 (lỗi thật < 0,3%); và khách khiếu nại < 1% trên 1.000 tin đó. Người xác nhận: trưởng nhóm sản phẩm cùng đại diện nhà xe thử ký | Tuân thủ: hồ sơ phân loại rủi ro đã ký (Điều 9). Dữ liệu: bộ đề 500 ca, cập nhật ca lỗi mới hằng tuần. Hạ tầng: bảng giám sát tỷ lệ sửa, lỗi, khiếu nại theo ngày; cảnh báo khi vượt ngưỡng. Con người: lịch trực ca chuyển lên, người có quyền lùi mức | 10% | Nhân viên trực ca chuyển lên |
| Mức 3 · Tự động có giám sát | Làm trọn trong phạm vi: trích xuất, hỏi lại, đối chiếu chỗ trống và gửi yêu cầu giữ chỗ vào hệ thống nhà xe sau khi khách xác nhận | Theo dõi bảng số liệu, xử lý ngoại lệ, kiểm tra ngẫu nhiên 3%; mỗi nhân viên tự xử lý tay một số ca mỗi tuần để giữ kỹ năng | 0 lỗi nghiêm trọng và 0 giữ chỗ sai trên ≥ 3.000 tin ở Mức 2 (lỗi thật < 0,1%); và khiếu nại < 0,5% trên 3.000 tin đó; và người duyệt bắt ≥ 90% ca sai cài sẵn. Người xác nhận: giám đốc sản phẩm và chủ nhà xe ký | Dữ liệu: dữ liệu chỗ trống tự cập nhật qua kết nối với nhà xe. Hạ tầng: lưu vết mọi lần giữ chỗ, tự hủy giữ chỗ lỗi. Tuân thủ: đánh giá lại rủi ro vì AI tác động lên giao dịch. Con người: 1 người có quyền dừng hệ thống trực 24/7 | 3% | Nhân viên giám sát của đội vận hành |

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

"Việc" ở đây là một hội thoại đặt vé. Người duyệt là nhân viên của đội vận hành phía mình (dịch vụ trực tin thay nhà xe), nên chi phí duyệt tính vào chi phí của mình.

- Chi phí mô hình mỗi việc: 60
- Chi phí hạ tầng, công cụ khác mỗi việc: 100
- Số phút mỗi lần duyệt: 1,5
- Chi phí một giờ của người duyệt: 40.000
- Doanh thu hoặc giá trị mỗi việc: 1.000
- Nguồn các số trên: ước lượng của nhóm, không có CS9 cho sản phẩm này, tự tin 0,5. Mô hình: khoảng 2.000 token mỗi hội thoại × khoảng 1 USD mỗi 1 triệu token của mô hình nhỏ × 26.000 đ/USD ≈ 52 đ, làm tròn lên 60 đ. Hạ tầng: phí kết nối nền tảng chat, máy chủ, lưu nhật ký, ước 100 đ mỗi hội thoại. Duyệt: đối chiếu 8 trường với tin nhắn mất khoảng 1,5 phút; lương nhân viên trực khoảng 7 triệu/tháng ÷ 176 giờ ≈ 40.000 đ/giờ. Doanh thu: thu nhà xe 1.000 đ mỗi hội thoại, bằng một nửa giá trị nhân viên nhà xe tự trả lời (khoảng 3 phút × 40.000 đ/giờ = 2.000 đ). Chi phí thật sẽ đo lại từ nhật ký ở việc 4 trước ngày 45.

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 1.160 | -16% |
| Mức 1 | 30% | 460 | 54% |
| Mức 2 | 10% | 260 | 74% |
| Mức 3 | 3% | 190 | 81% |

- Kết luận từ bảng C: biên ≥ 60% chỉ có từ Mức 2 (74%); Mức 0 lỗ (−16%) và Mức 1 mới 54%. Vậy Mức 0 và Mức 1 phải ngắn, chỉ chạy với 1 nhà xe thử, đủ để gom 500 rồi 1.000 tin cho cổng; Mức 2 là đích kinh doanh, Mức 3 (81%) chỉ thêm 7 điểm biên nên không đáng lên sớm nếu phải đánh đổi rủi ro giữ chỗ sai.
