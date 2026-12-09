# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn hoặc nhóm làm, và đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/08-nhiem-vu-5-va-nop-bai.md#ai-log).

Công cụ: Claude Code (Claude Opus), làm một mình.

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Gom đầu vào (NV0) | Đọc lại repo ngày 21 trên máy, đề xuất dùng sản phẩm trợ lý đặt vé xe khách và lấy số 16/24, 26/26, 0/26 lỗi nghiêm trọng từ file 4-analysis.md và 5-decision.md | Chọn giữ sản phẩm ngày 21 vì là sản phẩm có bộ đề và kết quả đánh giá thật | Mở link repo ngày 21 không đăng nhập, đối chiếu từng con số với file 5-decision.md; đánh `Chưa` cho CS9 vì bài kinh tế ngày 13 là sản phẩm khác, không mượn số |
| Rủi ro bị nuốt (NV1) | Trả lời câu "việc nào có thể bị mô hình miễn phí làm thay trong 12 tháng": trả lời câu hỏi chung bị nuốt cao (nền tảng chat đã có trả lời tự động); trích xuất tin đặt vé bị nuốt một phần; bộ đề và dữ liệu chỗ trống của nhà xe khó bị nuốt | Đồng ý; chấm việc 7 là 0,9 và chọn Mua, việc 2 là 0,3, việc 1 và 5 là 0,1 | Giữ đề xuất của AI; việc 2 chấm 0,3 chứ không cao hơn vì phần khó là quy tắc riêng của nhà xe (không xác nhận đặt vé, không bịa giá) chứ không phải trích xuất chung |
| Chấm điểm (NV2) | Đề xuất 7 yếu tố cho 7 việc và chạy `scripts/tinh_diem.py --ghi` | Kiểm hệ số theo luật: bộ đề mới 26 ca nên Sẵn sàng đánh giá ≤ 0,5; không việc nào tự tin 1 vì chưa có số đo trên tin thật | Tính tay việc 1: 5 × 3 × 0,8 ÷ 2 × 0,775 × 0,95 = 4,42, khớp script |
| Mức tự động và chi phí (NV3) | Soạn 4 mức, cổng theo quy tắc ba (500 ca ↔ 0,6%, 1.000 ↔ 0,3%, 3.000 ↔ 0,1%) và ước lượng 5 số chi phí | Ghi rõ cả 5 số là ước lượng, tự tin 0,5, kèm cách suy ra | Kiểm cỡ mẫu với bảng ở docs/06; bảng C do script điền: biên −16%, 54%, 74%, 81%; kết luận chỉ Mức 2 trở lên đạt 60% |
| Phản biện bảng ba tầng (NV4) | Chỉ ra lên Mức 1 trong tuần cao điểm Tết là rủi ro, và điều kiện dừng "tỷ lệ rời bỏ nhà xe" không đo được với 1 nhà xe trong 3 tháng | Đổi ngày giao sang ngày 75 (sau Tết); điều kiện dừng dùng tỷ lệ sửa, lỗi nghiêm trọng, tỷ lệ tự xử lý | Kiểm script không báo tầng Sau này có ngày (sửa chữ "24/7" bị hiểu nhầm là ngày) |
| Slide lãnh đạo (NV5) | Rút gọn 5 ô dưới 60 chữ, dựng slide HTML và in PDF | Đối chiếu từng số trên slide với bảng ba tầng: 50%, 500 tin, ngày 75, ngày 90, ngày 150, biên 74% | Chạy `scripts/kiem_nop_bai.py` để đếm chữ mỗi ô; mở PDF xem đủ 5 ô, ô 1 ở trên cùng |
