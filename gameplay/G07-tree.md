# G07 — Cây đung đưa: Người điều khiển gió

**Mục tiêu:** khám phá quan hệ lời nói–thay đổi môi trường–chuyển động; trẻ chủ động điều khiển. **Đầu vào:** thẻ Cây xác định ở lượt 2. **Đầu ra:** trạng thái gió đã chọn/thay đổi, tín hiệu kết thúc; không suy ra vận động thực tế. Mã thẻ in chưa xác nhận.

1. **Khu vườn không gió:** cây đứng yên, Mây bay bên cạnh. “Bạn có muốn thử gọi gió đến không?” Trẻ có thể gọi gió bằng lời hoặc chọn biểu tượng.
2. **Trao quyền điều khiển:** “Bạn muốn gió nhẹ hay gió mạnh?” Hiện ba trạng thái, trẻ có thể thay đổi thứ tự và nhịp. “Gió nhẹ” → lá lay nhẹ; “mạnh hơn” → tăng trong các trạng thái hợp lệ; “gió dừng” → cây đứng yên. Không giả hiệu ứng đã xảy ra nếu media lỗi.
3. **Hóa thành cây:** “Bạn thử biến thành cái cây nhé! Khi gió thổi, mình cùng đung đưa nào!” Trẻ đứng hoặc ngồi, đung đưa nhẹ theo khả năng; gió mạnh chỉ thay đổi hiệu ứng số, không vận động mạnh. Có thể mời bà làm cùng.
4. **Trẻ làm người điều khiển:** Mây làm theo các lựa chọn gió. Trẻ có thể thử bất kỳ số lần nào trong nhịp chơi tự chọn. Khi trẻ nói chơi tiếp, tắt hiệu ứng gió và kết thúc hoạt động, G01 ghi nhận.

| Trạng thái gió | Media | Ví dụ câu nói |
|---|---|---|
| Dừng | Cây đứng yên, âm thanh dịu | “Gió dừng lại”, “Không có gió” |
| Nhẹ | Lá cây lay nhẹ, xào xạc | “Gió thổi nhẹ thôi” |
| Mạnh | Tán cây nghiêng, lá bay, âm lượng an toàn | “Gió mạnh”, “Mạnh hơn đi” |

“Mạnh hơn” phụ thuộc trạng thái hiện tại; khi đã mạnh thì giữ mức cao nhất, không tạo mức vô hạn. “Nhẹ hơn” có thể giảm một mức theo baseline đề xuất. Nếu câu nói “dừng lại” chưa rõ là dừng gió hay dừng game, ưu tiên ngừng hiệu ứng ngay, xác nhận nhẹ nhàng hoặc để trẻ chọn biểu tượng. Nút dừng trò chơi luôn phân biệt với điều khiển gió.

**Điểm đặc biệt:** trẻ không chỉ phản hồi, mà điều khiển môi trường số và Mây phản ứng. **Media:** ba trạng thái animation/âm thanh gió, cây, Mây, điều khiển hình. **Kiểm chứng:** phản hồi đúng mức gió, thay đổi được nhiều lần, không tự chuyển lượt, không ghi nhận sai hoạt động ngoài đời. Giọng nói chưa được thử nghiệm; khi không nhận rõ có đường chạm thay thế.
