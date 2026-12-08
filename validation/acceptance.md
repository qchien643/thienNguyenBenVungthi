# Kế hoạch kiểm chứng và tiêu chí chấp nhận

**Trạng thái:** chưa thực hiện kiểm thử thực tế. Các tiêu chí dưới đây là đề xuất để review, không phải kết quả đã đạt.

## 1. Review thiết kế trước mô phỏng

| ID | Hạng mục | Tiêu chí |
|---|---|---|
| V01 | Scope | 3 lượt, đúng 7 thẻ, một trẻ chơi; không kéo thêm tính năng toàn bộ game |
| V02 | Bản đồ | 0 + 2 = 2, 2 + 3 = 5, 5 + 1 = 6; bản in và số tương ứng; Trạm bắt buộc dừng |
| V03 | Gameplay | Mỗi thẻ có mục đích, cơ chế riêng, vai trò và điều kiện kết thúc |
| V04 | Context | Chỉ 3 ứng viên ở lượt 1/2; 1 ở Trạm; không truy vấn thừa |
| V05 | Quyền chủ động | Dừng được mọi lúc; im lặng không tự chuyển lượt; có chạm thay lời |
| V06 | Vật phẩm | Không đổi Bông Mây; không thưởng lặp; luật skip còn mở không được coi đã chốt |
| V07 | An toàn | Nội dung, lời thoại, hoạt động, quyền dừng và xử lý chia sẻ nhạy cảm được duyệt |
| V08 | Trung thực | Không khẳng định AI nhận diện mặt/động tác hoặc trẻ đạt kỹ năng khi chưa có bằng chứng |

## 2. Wizard of Oz — mô phỏng trước khi xây AI

Một người điều khiển media/lời thoại sau màn hình theo đúng đặc tả, không tự sửa kịch bản để che lỗi thiết kế; một người chơi, người lớn hỗ trợ và người quan sát. Trước tiên diễn tập với người trưởng thành; chỉ mời trẻ sau khi có review chuyên môn, consent phù hợp và quyền dừng. Người giám hộ biết đây là prototype có người hỗ trợ vận hành. Không tự động thu/lưu âm thanh hoặc thông tin định danh.

| Quan sát | Cách ghi nhận |
|---|---|
| Trẻ hiểu cách bắt đầu? | Tín hiệu gọi/chạm tự phát hay cần nhắc; không dùng như bài thi |
| Hiểu di chuyển? | Số lần cần hỗ trợ, có nhầm icon/ô không |
| Nhận diện thẻ tự nhiên? | Mô tả tự nhiên, số lượt hỏi lại, có dùng hình thay lời không |
| Trẻ thực sự chủ động? | Có thể thay đổi lựa chọn và dừng/chơi tiếp theo ý mình |
| Bà có bị biến thành người vận hành? | Ghi số lần phải thao tác hộ, phân biệt hỗ trợ mong muốn với hỗ trợ vì UI/AI thất bại |
| Mây có nói quá nhiều? | Số câu thừa, thời gian chờ và tình huống chen lời |
| Gameplay có khác biệt? | Người chơi có nhận ra sự khác nhau giữa các hoạt động |
| Demo dễ hiểu? | Người xem mô tả lại sản phẩm sau khi xem, đo thời gian thực tế |

Không đưa ra ngưỡng số liệu cứng khi chưa có baseline. Ghi lại điều quan sát được, chỗ vướng và đề xuất cải tiến; không diễn giải thành kết luận tâm lý. Bảo vệ riêng tư của trẻ khi ghi nhận.

## 3. Kiểm tra các nhánh

| ID | Tình huống | Kết quả mong muốn |
|---|---|---|
| T01 | Gọi/chạm, từ chối bắt đầu | Phản hồi đúng; không ép chơi |
| T02 | Tung 2–3–1 và di chuyển | 02 → 05 → 06; không lặp xúc xắc |
| T03 | 3 thẻ Cảm xúc | Đúng G02/G03/G04; có xác nhận/sửa khi mơ hồ |
| T04 | 3 thẻ Vận động | Đúng G05/G06/G07; không cần đọc mã |
| T05 | S01 duy nhất | Không nhận diện thừa; 3 nhánh có nội dung riêng |
| T06 | Im lặng giữa hoạt động | Không tự tiến, không hỏi dồn |
| T07 | Chọn lại/đổi nhánh | Phản hồi đúng; không tăng lượt/vật phẩm |
| T08 | Xem lại | Media phù hợp; không cấp vật phẩm lần nữa |
| T09 | Giọng nói mơ hồ/sai thẻ | Hỏi lại hoặc đưa hình; không tự đoán ngoài tập |
| T10 | Dừng trong lúc media đang phát | Dừng an toàn, không yêu cầu hoàn thành |
| T11 | Bỏ qua | Tôn trọng, ghi trạng thái đúng, xử lý vật phẩm theo quyết định mở |
| T12 | Bà không hỗ trợ được | Phương án xem mẫu hoặc bỏ qua |
| T13 | Gió dừng vs dừng game | Phân biệt theo context; nếu mơ hồ ưu tiên dừng hiệu ứng và an toàn |
| T14 | Media lỗi | Hình/lời mẫu hoặc bỏ qua, không giả phát thành công |
| T15 | Kết thúc sớm | Không tự cấp mảnh, không nói đã hoàn thành |
| T16 | Tổng kết bình thường | Nhắc đúng thẻ/nhánh, không bịa hoạt động vật lý |
| T17 | Trẻ nói điều không an toàn | Dừng, nhường cho người lớn hỗ trợ, không điều tra |
| T18 | Trẻ chưa biết đọc / không nói | Có hình, chạm, xem mẫu hoặc bỏ qua |

Khi triển khai prototype thật, cần kiểm thử đủ 9 cặp thẻ lượt 1/2 và 3 nhánh chính của S01 (27 tổ hợp đường đi cơ bản), cộng các nhánh riêng trong từng thẻ và ngoại lệ. Điều này không thay thế thử nghiệm trải nghiệm với người chơi thật.

## 4. Mẫu biên bản

- Phiên / phiên bản đặc tả / người review:
- Đường chơi và các lựa chọn đã diễn ra:
- Bằng chứng quan sát được (không suy đoán):
- Điểm vướng và mức ảnh hưởng:
- Gameplay/luật liên quan:
- Đề xuất thay đổi và người xác nhận:
- Quyết định còn mở / nội dung cần chuyên gia review:
- Kết luận: đạt / cần sửa / chưa kiểm chứng (theo từng tiêu chí).
