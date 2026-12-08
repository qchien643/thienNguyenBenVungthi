# G01 — Cơ chế chơi chung

**Trạng thái:** đề xuất chi tiết, dựa trên quyết định cố định đường đi và trẻ chủ động tiến trình. **Đầu vào:** lượt hiện tại, vị trí logic trên bản đồ tutorial, chồng thẻ hợp lệ, tín hiệu yêu cầu tung. **Đầu ra:** chọn đúng gameplay hoặc bỏ qua/dừng theo ý trẻ, kết quả lượt và hướng dẫn nhận vật phẩm nếu đủ điều kiện.

## Đường đi

Lượt 1: 2 chấm, START → 02 Cảm xúc, G02/G03/G04. Lượt 2: 3 chấm, 02 → 05 Vận động, G05/G06/G07. Lượt 3: 1 chấm, 05 → 06 Trạm, G08. Không yêu cầu trẻ thông báo số chấm; ứng dụng biết kết quả. Không thực hiện ô đi ngang; Trạm bắt buộc dừng. Xem bố cục đề xuất tại tổng quan.

## Một lượt bình thường

1. Chờ trẻ yêu cầu tung. Lượt đầu Mây gợi ý “Bạn thử bảo Mây tung xúc xắc đi!”. Lượt sau không giải thích lại nếu trẻ đã hiểu.
2. Animation xúc xắc, hiện số chấm rõ, đọc kết quả. Lượt 1: “Hai chấm! Một, hai! Bạn giúp Mây đi đến ô có khuôn mặt màu hồng nhé!”. Hiện đường đi và ô đích với biểu tượng, màu và số bước.
3. Trẻ di chuyển quân vật lý. Bà giúp đếm nếu cần. Mây không có bằng chứng đã di chuyển đúng. Mời rút thẻ đúng màu ngay sau hướng dẫn; không bắt buộc xác nhận riêng việc di chuyển. Trẻ có thể báo chưa xong.
4. Lượt Cảm xúc: “Bạn nhìn khuôn mặt trên thẻ rồi dạy Mây làm giống vậy nhé!”; lượt Vận động: “Trên thẻ có người bạn nào của Mây thế?”. Xác định trong đúng ba ứng viên, ưu tiên mô tả tự nhiên, dùng hình khi mơ hồ, cho sửa. Lượt Trạm chỉ S01: mời mở, không nhận diện thừa.
5. Chuyển vào gameplay riêng. Mây dẫn dắt và chờ đúng ngữ cảnh theo file tương ứng. Trẻ chọn tiếp tục, thử lại, giúp đỡ, đổi, bỏ qua hoặc dừng.
6. Khi trẻ muốn kết thúc lượt, ghi nhận điều đã biết, hướng dẫn nhận Bông Mây nếu theo luật được duyệt. Không cấp thêm khi phát lại hoặc đổi trong cùng lượt. Đến G09 sau G08 để tổng kết và nhận Mảnh Tự Tin theo điều kiện.
7. Lượt 1/2: Mây chờ yêu cầu tung tiếp. Nếu trẻ nói rõ “tung xúc xắc” lúc đang kết thúc lượt, có thể gộp ý muốn kết thúc và yêu cầu lượt mới, nhưng chỉ sau khi hiển thị hướng dẫn vật phẩm và cho trẻ đủ cơ hội thực hiện; nếu chưa rõ thì chờ. Không tự tung vì hết media hoặc im lặng.

```mermaid
flowchart TD
    A[Chờ yêu cầu tung] --> B[Hiện xúc xắc và chỉ đường]
    B --> C[Mời rút thẻ đúng chồng]
    C --> D{Có cần nhận diện?}
    D -->|Có| E[Trẻ mô tả hoặc chỉ hình]
    D -->|Không, S01| F[Gameplay riêng]
    E --> F
    F --> G[Chờ quyết định của trẻ]
    G -->|Thử lại hoặc cần giúp| F
    G -->|Tiếp tục hoặc bỏ qua| H[Ghi nhận và hướng dẫn vật phẩm]
    H --> I{Đã ở Trạm?}
    I -->|Chưa| A
    I -->|Rồi| J[G09 Tổng kết]
    G -->|Dừng| K[Dừng an toàn]
```

Sơ đồ rút gọn; quyền dừng/đổi áp dụng cả ngoài nút G. Quy tắc cấp vật phẩm khi bỏ qua chưa chốt, xem quy tắc chung.

**Media:** animation xúc xắc 1–3; sơ đồ 6 ô khớp bản in; icon màu/loại ô; thẻ ứng viên; Bông Mây; giao diện chờ. **Kiểm chứng:** không nhảy ô; không hỏi lại số xúc xắc; không yêu cầu QR; không tự kết luận trẻ di chuyển đúng; không thực hiện sai thẻ hoặc cấp vật phẩm trùng khi nhận lệnh lặp.
