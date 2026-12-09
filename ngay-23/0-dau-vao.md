# 0 · Đầu vào, mục tiêu và chỉ số

> Điền theo [Nhiệm vụ 0](../docs/03-nhiem-vu-0-dau-vao.md). Có thì tận dụng, chưa có thì ghi việc cần làm. Cả hai lối đều đủ điểm; dùng số thật từ buổi trước được cộng điểm thưởng.

Sản phẩm: trợ lý đặt vé xe khách của bài ngày 21 (repo public: https://github.com/rawser246/K5-Track1-Day21-Evaluation-as-a-new-PRD-2A202603739-DoanCongHai). Mốc ngày 0 của lộ trình: 14/12/2026.

## A · Nhóm đã có gì

Cột "Có / Chưa" ghi đúng một chữ: `Có` hoặc `Chưa`.

| # | Đầu vào | Có / Chưa | Nếu có: tên file, link hoặc con số dùng lại | Dùng ở đâu, hoặc việc cần làm nếu chưa có |
|---|---|---|---|---|
| 1 | Kinh tế sản phẩm (CS9): chi phí mỗi việc, biên lợi nhuận, kịch bản, điều kiện dừng | Chưa | Không có file CS9 cho sản phẩm đặt vé (bài kinh tế ngày 13 là sản phẩm khác) | Ước lượng nhanh ở NV3 mục B (chi phí mô hình, hạ tầng, phút duyệt, giá thu nhà xe), ghi rõ là ước lượng, tự tin 0,5; đo chi phí thật từ nhật ký ở việc 4 trước ngày 45 |
| 2 | Tài liệu yêu cầu sản phẩm, ghi chép phỏng vấn khách | Có | Định nghĩa task, input/output 8 trường, 5 ràng buộc tuyệt đối: https://github.com/rawser246/K5-Track1-Day21-Evaluation-as-a-new-PRD-2A202603739-DoanCongHai/blob/main/ngay-21/1-task.md | Nguồn cho danh sách việc ở NV1 (việc 2, 5, 6) và cho định nghĩa lỗi nghiêm trọng ở cổng NV3 |
| 3 | Bộ bằng chứng: kết quả đánh giá, danh sách rủi ro, báo cáo chạy thử | Có | Phân tích lỗi v1 và quyết định Ship: v1 đạt 16/24 ca, 3/24 lỗi nghiêm trọng; v2 đạt 26/26 ca, 0/26 lỗi nghiêm trọng: https://github.com/rawser246/K5-Track1-Day21-Evaluation-as-a-new-PRD-2A202603739-DoanCongHai/blob/main/ngay-21/5-decision.md | Cổng Mức 1 ở NV3, dòng 5 và 7 tầng Bây giờ; nhóm lỗi adversarial (xác nhận đặt vé giả, bịa giá) thành lỗi nghiêm trọng phải bằng 0 ở mọi cổng |
| 4 | Bộ đề chuẩn, báo cáo đánh giá, cổng phát hành | Có | Bộ đề v1.1 gồm 26 ca và rubric (case_pass ≥ 85%, critical = 0, mỗi trường ≥ 90%): https://github.com/rawser246/K5-Track1-Day21-Evaluation-as-a-new-PRD-2A202603739-DoanCongHai/blob/main/ngay-21/3-rubric.md | Bộ đề mới 26 ca, dưới 200 ca nên Sẵn sàng đánh giá chỉ ở mức vừa; mở rộng lên 200 ca là việc 1 ở tầng Bây giờ |
| 5 | Kế hoạch tuân thủ: phân loại rủi ro, dữ liệu cá nhân | Chưa | Chưa có (bài ngày 22 phân tích case study của sản phẩm khác) | Việc 3 ở tầng Bây giờ: phân loại rủi ro theo Luật Trí tuệ nhân tạo, câu báo khách đang nhắn với AI, đồng ý xử lý tên và số điện thoại khách; xong trước ngày 45, bắt buộc trước khi lên Mức 2 |
| 6 | Bảng theo dõi chỉ số, luật xử lý ngày 30/60/90 | Chưa | Chưa có | Dùng lịch rà soát mẫu ở `4-ra-soat.md`; chỉ số lấy từ nhật ký của việc 4 |

## B · Mục tiêu và chỉ số

- Chỉ số Sao Bắc Đẩu: số yêu cầu đặt vé của khách được ghi nhận đúng và đủ 5 trường bắt buộc (điểm đi, điểm đến, ngày, giờ, số vé) và được trả lời trong 3 phút, đếm theo tuần (yêu cầu/tuần, mỗi nhà xe).
- Chỉ số đầu vào 1: tỷ lệ tin nhắn đặt vé AI trích xuất đúng đủ các trường bắt buộc (% trên bộ đề và trên mẫu tin thật đã chấm).
- Chỉ số đầu vào 2: tỷ lệ tin nhắn AI tự xử lý mà nhân viên không phải sửa (% mỗi tuần).
- Chỉ số đầu vào 3: thời gian phản hồi trung vị từ lúc khách nhắn đến lúc khách nhận trả lời (giây, theo tuần).
