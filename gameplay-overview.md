# Tổng quan trải nghiệm

## Mục tiêu và giới hạn

Trẻ mục tiêu 5–6 tuổi chưa cần biết đọc; trẻ 7–8 tuổi có thể tham gia theo khả năng. Một trẻ điều khiển một quân Mây. Điện thoại đặt ở trung tâm bàn cờ và hiển thị cùng nhân vật Mây. Bà (hoặc người lớn đồng hành) không có lượt, điểm hay mục tiêu riêng. Bà quan sát an toàn, hỗ trợ khi cần hoặc nhập vai khi trẻ muốn. Mây dẫn dắt, kể chuyện, thể hiện biểu cảm, hướng dẫn, nhường quyền tương tác và phản hồi trong giới hạn nội dung đã thiết kế.

Mục tiêu giáo dục dự kiến: nhận diện cảm xúc, khám phá vận động phù hợp khả năng, thử các cách làm quen môi trường mới và biết có thể nhờ người lớn. Không chấm điểm cảm xúc, không yêu cầu tiết lộ đời tư, không đánh giá tâm lý. Tutorial không chứng minh hiệu quả giáo dục chỉ bằng việc hoàn thành.

Phạm vi: một Vùng Trời (Mặt Trời), 3 lượt; 7 thẻ vật lý có thể xuất hiện, mỗi lượt rút một thẻ từ chồng tương ứng; không triển khai toàn bộ 84 thẻ hoặc 5 vùng. Không yêu cầu quét QR. Không cần camera quan sát trẻ, không đo nét mặt, hơi thở hay động tác. Giọng nói là tương tác chính, hình/nút lớn là đường thay thế. Đường đi 2–3–1 là đề xuất baseline, không được giới thiệu là kết quả ngẫu nhiên trong tutorial; pitching cần nói rõ đường đi được dàn dựng.

## Chuẩn bị vật lý và số

| Thành phần | Chuẩn bị |
|---|---|
| Bàn cờ | 6 ô Vùng Mặt Trời + vị trí bắt đầu; ô giữa đặt điện thoại, không che đường đi; bản đồ số phải khớp bản in |
| Quân cờ | Một Mây bé xíu tại START, ba lô để gắn mảnh |
| Chồng hồng | E01 Vui, E05 Buồn, E13 Giận; úp, xáo trong chồng |
| Chồng xanh lá | Sẻ nhảy lò cò, Bướm vỗ cánh, Cây đung đưa; úp, xáo trong chồng; mã in chưa xác nhận |
| Thẻ Trạm | S01 Mây vào lớp mới; duy nhất, úp hoặc đặt riêng |
| Vật phẩm | Bông Mây để ghi nhận tham gia, một Mảnh Tự Tin màu vùng Mặt Trời; không đổi Bông Mây lấy mảnh |
| Người lớn | Đặt bàn, chọn nơi vận động an toàn, hỗ trợ thao tác và quyền dừng; không cần vận hành ứng dụng thường xuyên |
| Điện thoại | Nhân vật Mây ngủ; âm thanh vừa phải; biểu tượng gọi/chạm, dừng luôn sẵn có; media sẵn sàng hoặc có bản thay thế |

Chỉ dẫn chuẩn bị trên là thiết kế đề xuất cho tutorial. Cần kiểm tra điện thoại có ổn định, không cản đường quân cờ, trẻ với tới nút dừng, người lớn có thể tắt âm/mic. Không cần xúc xắc vật lý trong tutorial mới.

## Đường đi và phạm vi thẻ

| Vị trí | Loại ô (bố cục đề xuất) | Lượt ghé |
|---|---|---|
| START | Nhà Mây | Mở đầu |
| 01 | Bất ngờ | Đi qua |
| 02 | Cảm xúc | Lượt 1, xúc xắc 2 |
| 03 | Nến | Đi qua |
| 04 | Cảm xúc | Đi qua |
| 05 | Vận động | Lượt 2, xúc xắc 3 |
| 06 | Trạm | Lượt 3, xúc xắc 1 |

Không thực hiện hoạt động ở ô chỉ đi ngang. Gặp Trạm phải dừng dù còn bước (luật gốc); đường đi demo không vượt Trạm. Bản đồ trên không phải bản sao chính xác bàn cờ in gốc, cần xác nhận bản in mới trước triển khai.

```mermaid
flowchart LR
    S[START] --> A[01 Bất ngờ] --> B[02 Cảm xúc] --> C[03 Nến] --> D[04 Cảm xúc] --> E[05 Vận động] --> F[06 Trạm]
```

```mermaid
flowchart TD
    A[G00 Làm quen] --> B[G01 Xúc xắc 2, ô 02]
    B --> C{Bốc thẻ hồng}
    C --> G2[G02 Vui]
    C --> G3[G03 Buồn]
    C --> G4[G04 Giận]
    G2 --> R1[Ghi nhận lượt 1]
    G3 --> R1
    G4 --> R1
    R1 --> D[G01 Xúc xắc 3, ô 05]
    D --> E{Bốc thẻ xanh lá}
    E --> G5[G05 Sẻ]
    E --> G6[G06 Bướm]
    E --> G7[G07 Cây]
    G5 --> R2[Ghi nhận lượt 2]
    G6 --> R2
    G7 --> R2
    R2 --> F[G01 Xúc xắc 1, Trạm 06]
    F --> G8[G08 S01]
    G8 --> G9[G09 Tổng kết và kết thúc]
```

Sơ đồ chính không biểu diễn mọi nhánh bỏ qua/dừng/đổi. Các quyền đó luôn áp dụng theo quy tắc chung. Có 9 cặp thẻ Cảm xúc–Vận động, nhân 3 nhánh chính của S01 thành 27 tổ hợp đường đi cơ bản về nội dung, chưa tính nhánh phụ, dừng và đổi thẻ.

## Nguyên tắc thiết kế

1. Học luật đúng lúc cần (Just-in-time Instruction), không đọc luật dài.
2. Tận dụng trạng thái đã biết (Context-driven Gameplay); không hỏi lại thông tin hệ thống đã có.
3. Biến cung cấp thông tin thành hành động trong câu chuyện (Diegetic Interaction): trẻ dạy Mây biểu cảm, gọi tên bạn trong thẻ.
4. Trẻ chủ động tiến trình (Player-driven Progression), không tự chuyển hoạt động vì im lặng.
5. Thế giới phản hồi lại trẻ (Responsive World) bằng biểu cảm, lời nói, animation hoặc nhánh đã chuẩn bị.
6. Kết hợp thế giới vật lý và số (Physical-Digital Integration); màn hình không chiếm hết buổi chơi.
7. Thiết kế riêng mỗi thẻ; chuẩn hóa cách mô tả và các năng lực nhỏ có thể dùng lại, không ép mọi thẻ cùng workflow.
8. Người lớn hỗ trợ, không trở thành người vận hành. An toàn và quyền dừng ưu tiên hơn trình diễn.

## Giá trị cần chứng minh khi pitching

Người xem nhìn thấy trẻ biết gọi Mây và tự chơi; AI nhận đúng thẻ từ tập hữu hạn, có phản hồi phù hợp; thế giới số thay đổi theo lựa chọn; hoạt động đưa trẻ ra ngoài màn hình; người lớn chỉ hỗ trợ đúng lúc; kết thúc có vật phẩm thật. Mục tiêu demo đề xuất 3–5 phút với người trình diễn trưởng thành, không phải giới hạn thời gian cho trẻ. Không quảng bá khả năng chưa có, không nói hệ thống đã quan sát/đánh giá trẻ khi chỉ có phản hồi tự báo.
