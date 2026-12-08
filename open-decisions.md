# Quyết định mở và điều kiện chốt baseline

Phạm vi 3 lượt/7 thẻ đã chốt. Những quyết định dưới đây chưa có xác nhận riêng; không xem giá trị đề xuất là dữ kiện chính thức. Có thể mô phỏng theo baseline mà không cần hoàn thành toàn bộ quyết định trước, nhưng phải ghi rõ giả định.

| ID | Vấn đề | Baseline để mô phỏng / đề xuất | Cần xác nhận trước |
|---|---|---|---|
| D01 | Bản đồ vật lý và số | START, 02 Cảm xúc, 05 Vận động, 06 Trạm; 2–3–1 | In thử/triển khai |
| D02 | Danh tính và thiết kế thẻ Vận động | Sẻ/Bướm/Cây; không giả định mã Lxx | In thẻ và chuẩn bị nội dung |
| D03 | Bông Mây khi bỏ qua | Tham gia/xem mẫu được ghi nhận; bỏ qua hoàn toàn chưa tự cấp | Chốt luật vật phẩm; xem lại có gây áp lực không |
| D04 | Mảnh Tự Tin nếu bỏ qua Trạm | Không chấm đúng sai; hoàn thành theo nhịp riêng, chưa chốt bỏ qua hoàn toàn | Chốt luật cùng chuyên gia |
| D05 | Đổi thẻ và thẻ đã dùng | Đổi trong chồng hiện tại, không tăng lượt/vật phẩm; cách trả/xáo/chọn lại chưa chốt | Mô phỏng thao tác thật |
| D06 | Dừng và tiếp tục phiên | Dừng ngay; giữ ghi nhận đã có; chưa quyết định lưu phiên, bắt đầu lại hay resume | Trước thiết kế state |
| D07 | Tín hiệu giọng nói | Lời nói tự nhiên + nút lớn; chờ chủ động; chưa chọn wake word, push-to-talk, thời điểm thu âm | Thiết kế voice/riêng tư |
| D08 | Giải quyết lệch bàn cờ | Hướng dẫn đối chiếu ô đích; bà giúp sửa; không giả nhận biết vị trí thật | Kiểm chứng với bàn in |
| D09 | Xử lý ý tưởng ngoài nhánh | Ghi nhận an toàn, không tự chế media; xem mẫu hoặc chơi tiếp | Duyệt phạm vi lời thoại và phản hồi |
| D10 | Media chi tiết | Storyboard và danh mục cần sản xuất; màu thuyền, độ dài clip, biểu tượng, âm thanh chưa khóa | Sản xuất asset |
| D11 | Thời lượng demo | Mục tiêu đề xuất 3–5 phút với người trình diễn trưởng thành; không đặt giới hạn cho trẻ | Rehearsal và đo thời gian |
| D12 | Nội dung giáo dục và an toàn | Review mọi thẻ, nhánh, lời thoại; hoạt động vận động phù hợp; consent và chính sách mic | Trước thử nghiệm với trẻ |
| D13 | Câu lệnh chuyển tiếp gộp | “Tung xúc xắc” sau hoạt động có thể gộp ý tiếp tục; phải giữ bước vật phẩm, không double-roll | Mô phỏng giao tiếp |

## Gate trước khi chuyển sang thiết kế AI

- Người dùng review bản tổng hợp, chốt D01–D05 và các thay đổi luật ảnh hưởng gameplay; chốt hoặc ghi giới hạn cho D06–D13.
- Chuyên gia review nội dung giáo dục, an toàn và quyền dừng; xác định phần nào cần sửa.
- Mô phỏng ít nhất một lượt chơi hoàn chỉnh theo kịch bản tham chiếu và các nhánh ngoại lệ trong validation; chưa coi mô phỏng văn bản là kiểm thử thực tế.
- Xác nhận media cần có, nguồn dữ liệu thực tế, khả năng sử dụng của trẻ và mức hỗ trợ của bà.
- Sau đó mới suy ngược từ các gameplay đã review: năng lực ứng dụng → dữ liệu/tri thức/context → các bài toán xử lý → contract và phương pháp (code, AI, tương tác con người) → kiến trúc. Không yêu cầu một kiến trúc chung xử lý cả 84 thẻ ở giai đoạn tutorial.
