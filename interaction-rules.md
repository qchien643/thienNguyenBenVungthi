# Quy tắc tương tác chung

Áp dụng cho G00–G09. Các quy tắc chi tiết là baseline đề xuất để mô phỏng; quyền chủ động, vai trò và phạm vi đã được thống nhất như README.

## 1. Phân vai và chuyển giao

| Tình huống | Mây | Trẻ | Bà |
|---|---|---|---|
| Mở đầu | Mời, giới thiệu ngắn | Gọi/chạm, đồng ý hoặc không | Chuẩn bị, gợi ý nếu cần |
| Lượt chơi | Tung xúc xắc, chỉ ô, mời bốc | Yêu cầu tung, di chuyển, rút thẻ | Hỗ trợ đếm/đọc hình |
| Nhận diện | Đoán từ mô tả, xác nhận trực quan nếu cần | Mô tả, chỉ hình, sửa lại | Đọc tên/mã nếu cần |
| Hoạt động số | Kể, phát media, đưa lựa chọn | Nói/chạm, lựa chọn | Không bắt buộc |
| Hoạt động vật lý | Hướng dẫn rồi nhường không gian | Tự thực hiện hoặc xem mẫu | Hỗ trợ hoặc nhập vai khi phù hợp |
| Chuyển tiếp | Chờ tín hiệu, ghi nhận đúng | Quyết định tiếp tục/thử lại/bỏ qua/dừng | Có thể hỗ trợ truyền tín hiệu, ưu tiên ý muốn trẻ |

Mây đang dẫn dắt: nói câu ngắn, không vừa nói vừa yêu cầu trẻ trả lời. Mây đang chờ: biểu cảm nhẹ, không chen lời, không thúc giục lặp lại. Media kết thúc có thể chuyển sang trạng thái chờ hoặc phần liền kề của cùng phân cảnh đã công bố; không tự kết thúc hoạt động hay tung xúc xắc mới. Khi trẻ đang nói với bà, không mặc định đó là lệnh cho trò chơi. Thiết kế tiếp nhận giọng nói cụ thể sẽ được quyết định sau; ưu tiên nghe có chủ đích, có chỉ báo và lựa chọn chạm rõ ràng.

```mermaid
sequenceDiagram
    participant M as Mây
    participant T as Trẻ
    participant B as Bà
    M->>T: Hướng dẫn hoặc mời lựa chọn
    T->>M: Phản hồi nếu muốn
    opt Cần người lớn hỗ trợ
        M->>B: Gợi ý vai trò ngắn
    end
    Note over T,B: Trẻ thực hiện theo nhịp riêng
    Note over M: Chờ, không đánh giá kết quả ngoài đời
    T->>M: Tín hiệu tiếp tục, thử lại, đổi hoặc dừng
    M->>T: Phản hồi phù hợp bước hiện tại
```

## 2. Quyền điều khiển và ngữ nghĩa theo ngữ cảnh

| Hành vi | Ý nghĩa |
|---|---|
| Gọi Mây/chạm Mây | Thu hút chú ý hoặc đánh thức, không mặc định chơi tiếp |
| Chơi tiếp | Chuyển sang bước tiếp theo hợp lệ trong hoạt động hiện tại; nếu đang chờ kết thúc lượt thì đóng lượt |
| Tung xúc xắc | Chỉ tung khi đã tới thời điểm lượt mới; không tung lần nữa trong khi đang xử lý lượt |
| Xem lại / thử lại | Phát lại nội dung hoặc thử lại bước hiện tại; không cấp vật phẩm lần nữa |
| Cần giúp / chưa hiểu | Giải thích ngắn, đưa hình gợi ý hoặc mời bà hỗ trợ |
| Đổi thẻ | Đổi hoạt động theo chồng đang chơi; không tự tăng lượt hoặc lặp phần thưởng; quy tắc vật lý còn mở |
| Bỏ qua | Rời bước/hoạt động theo ý trẻ; nếu phạm vi bỏ qua chưa rõ thì xác nhận nhẹ nhàng bằng hình hoặc câu ngắn |
| Dừng / nghỉ | Dừng hoạt động đang phát, không yêu cầu hoàn thành trước; ưu tiên cả trong lúc Mây nói |
| Gió dừng | Dừng hiệu ứng gió trong G07, không đồng nhất với dừng toàn trò chơi; nếu câu nói mơ hồ, chọn phản hồi an toàn và cho phép xác nhận |

Trẻ có thể dùng hình hoặc biểu tượng lớn thay giọng nói. Không yêu cầu học cú pháp cố định. Bà được quyền dừng vì an toàn. Không dùng sự im lặng, kết thúc video, thời gian chờ hoặc câu nói không liên quan làm xác nhận hoàn thành.

## 3. Nhận diện thẻ như gameplay

Ở lượt 1, biết chồng E01/E05/E13, hỏi đặc điểm biểu cảm rồi hiển thị mặt Mây để xác nhận. Ở lượt 2, biết chồng Sẻ/Bướm/Cây, hỏi nhân vật hoặc hình ảnh. Nếu mô tả rõ, phản hồi bằng tên/hình tương ứng; nếu mơ hồ, hỏi một câu phân biệt; nếu vẫn không rõ, hiển thị tập ứng viên để trẻ chỉ hoặc mời bà hỗ trợ. Không tự chọn đại một thẻ. Cho phép sửa khi Mây hiểu sai, không tiến vào nội dung khác trước khi đủ căn cứ. Ở Trạm chỉ có S01 nên không cần nhận diện; vẫn mời trẻ mở thẻ. Nếu thẻ không thuộc chồng tutorial, hướng dẫn kiểm tra chồng thẻ, không giả lập nó có nội dung trong ứng dụng.

## 4. Điều kiện chuyển lượt và ghi nhận

Một tín hiệu tiếp tục không chứng minh trẻ thực hiện đúng hay thậm chí đã thực hiện hoạt động; chỉ xác nhận muốn tiến tới. Phân biệt: nội dung đã phát; trẻ đã chọn/đã nói; trẻ chọn xem mẫu; trẻ báo đã thử; bỏ qua; dừng; chưa rõ hoạt động ngoài đời. Không khẳng định điều chưa quan sát. Tổng kết dùng thông tin đã có, dùng lời trung tính nếu thiếu xác nhận. Khi kết thúc hoạt động thường, hướng dẫn nhận Bông Mây một lần theo luật áp dụng; nhận Mảnh Tự Tin khi kết thúc Trạm theo luật được duyệt. Không đổi vật phẩm để lấy mảnh. Trạng thái vật phẩm vật lý không tự xác thực; có thể nhờ bà hỗ trợ đếm nếu lệch.

Mặc định mô phỏng (chưa chốt): nếu trẻ tham gia hoặc xem mẫu, ghi nhận một lượt; bỏ qua hoàn toàn không tự cấp vật phẩm cho đến khi luật được xác nhận. Dừng sớm giữ sự ghi nhận đã có; không tự trao mảnh chưa đạt. Xem `open-decisions.md` để quyết định cuối. Không dùng vật phẩm để gây áp lực, mặc cả hoặc trừng phạt.

## 5. An toàn, riêng tư và khả năng tiếp cận

- Không buộc đọc, viết, kể về gia đình, cung cấp tên thật hoặc trả lời câu hỏi riêng tư. Hình và biểu tượng đi kèm màu; câu thoại ngắn, rõ, có thể phát lại.
- Không bắt vận động mạnh, chạy quanh phòng, nhảy khi chưa an toàn, nín thở hoặc cố thổi. Có lựa chọn ngồi, xem mẫu hoặc bỏ qua. Gió mạnh là hiệu ứng số, không yêu cầu động tác mạnh.
- Không nói trẻ chịu trách nhiệm làm Mây vui/hết buồn, không dùng lời trách móc hoặc tạo áp lực tình cảm. Không gắn nhãn/chẩn đoán cảm xúc thực của trẻ. Mây là nhân vật trò chơi, không phải người thay thế bà hoặc người có chuyên môn.
- Trẻ im lặng: chờ, có gợi ý tùy chọn; trẻ khó chịu: dừng ngay, để người lớn hỗ trợ; không hỏi dồn lý do. Nếu trẻ kể điều không an toàn, dừng hoạt động và chuyển cho người lớn đáng tin cậy hỗ trợ; tài liệu gốc nêu Tổng đài Quốc gia Bảo vệ Trẻ em 111 hoặc tổ tư vấn trường tại Việt Nam. Không thiết kế AI tự điều tra hoặc đưa kết luận tâm lý.
- Không mặc định thu/lưu toàn bộ hội thoại hoặc âm thanh nền; thiết kế quyền mic, thông báo, lưu trữ và consent phù hợp trước thử nghiệm thật. Dừng trò chơi cũng phải ngừng thu âm không cần thiết. Không yêu cầu camera.
- Nội dung và phương pháp giáo dục, tình huống nhạy cảm, chuyển tiếp an toàn cần chuyên gia tâm lý/giáo dục trẻ em và người lớn đồng hành review. Trước thử nghiệm với trẻ cần người giám hộ đồng ý, trẻ tự nguyện và có thể dừng.

## 6. Fallback khi sản phẩm không hoạt động như dự kiến

| Vấn đề | Phản ứng trải nghiệm |
|---|---|
| Giọng nói không rõ/không nhận diện | Nói Mây chưa nghe rõ, đưa hình hoặc nút, không đổ lỗi trẻ |
| Trẻ không biết bước đi | Lặp hướng dẫn theo số chấm/biểu tượng, bà hỗ trợ |
| Bàn cờ thực tế bị lệch | Nhờ đối chiếu ô đích, không tự khẳng định đã đúng; không tự chuyển bản đồ tùy ý |
| Media không phát | Sử dụng ảnh tĩnh + lời mẫu đã duyệt, hoặc bỏ qua; không tự sáng tác nội dung giáo dục |
| Không có bà hỗ trợ | Nếu an toàn, cho xem mẫu hoặc hoạt động thay thế; không yêu cầu trẻ thực hiện một mình việc cần người lớn |
| Trẻ nói ngoài câu chuyện | Phản hồi ngắn, phù hợp và có giới hạn; nếu không hiểu, cho phép quay lại hoặc dừng |
