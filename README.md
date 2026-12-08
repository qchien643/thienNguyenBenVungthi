# ENDUCA — Tutorial Gameplay Specification v1.0

**Hành trình của Mây · Thiết kế trải nghiệm màn hướng dẫn**  
Phiên bản 1.0 | Bản tổng hợp thiết kế để review và mô phỏng | 07/12/2026

## 1. Mục đích

Tutorial là một màn chơi ngắn có chủ đích: trẻ học luật thông qua chơi, nhóm phát triển kiểm chứng trải nghiệm vật lý–kỹ thuật số, người xem pitching hiểu được sản phẩm qua một hành trình thực sự. Không phải video demo giả lập toàn bộ phản hồi của trẻ; đường đi được cố định nhưng lựa chọn, thẻ được rút và thời điểm tiếp tục vẫn do trẻ quyết định.

Đặc tả này là đầu vào cho thiết kế năng lực sản phẩm, dữ liệu/context và hệ thống AI sau khi review. Không phải tài liệu triển khai kỹ thuật, không yêu cầu FSM, LLM, multi-agent, camera hoặc framework gameplay tổng quát.

## 2. Cách đọc và trạng thái quyết định

- **Đã chốt:** người dùng đã đồng ý phạm vi 3 lượt/7 thẻ; trẻ là người chơi duy nhất, Mây quản trò, bà hỗ trợ; xúc xắc do ứng dụng thực hiện với kết quả định trước, có bản đồ ảo, thẻ vật lý; trẻ chủ động tiến trình; đầu tư gameplay riêng; hướng trẻ dạy Mây biểu cảm ở lượt 1 được đồng ý. Người dùng cũng phản hồi tích cực với phần mở đầu và cơ chế chung.
- **Thiết kế v1.0 đề xuất:** toàn bộ phân cảnh, lời thoại, nhánh, media, đường đi 2–3–1, cách nhận diện, cơ chế điều khiển và các mặc định chi tiết dưới đây. Đây là baseline để mô phỏng, không đồng nghĩa mọi lựa chọn đã được phê duyệt riêng.
- **Chờ chốt / chờ kiểm chứng:** xem `open-decisions.md`. Không lấy giá trị minh họa hay giả định làm luật chính thức. Nội dung giáo dục chưa được chuyên gia duyệt; chưa có thử nghiệm trẻ, chưa đo thời gian hoặc chất lượng nhận diện giọng nói.

## 3. Nguồn và phạm vi thay đổi

Nguồn board game: **ENDUCA - Mô tả chi tiết(1).docx**, 17 trang, tên trong tài liệu *Hành trình của Mây — Bản in và buổi 1*. Trang 2–3: luật, vật phẩm, quyền dừng, Nghe–Chọn–Thử; trang 4: trẻ chưa biết đọc; trang 6–8: 5 Vùng Trời, 30 ô, 84 thẻ; trang 9–11: nội dung thẻ ở trạng thái nháp; trang 14–17: buổi 1, S01, hỗ trợ người lớn và xử lý tình huống bất thường. Nguồn thiết kế mới: các quyết định và bản đề xuất G00–G09 trong cuộc thảo luận thiết kế tutorial.

Giữ mục tiêu giáo dục, vật phẩm và quyền chủ động của trẻ từ bản gốc. Thay đổi so với bản gốc: xúc xắc chuyển vào ứng dụng; người lớn không còn phải đọc mọi thẻ; QR không còn là thao tác bắt buộc; luật/co-play được điều chỉnh thành một người chơi, có người lớn hỗ trợ. Ba thẻ Vận động được chọn theo tên/ý tưởng gameplay trong thảo luận, chưa xác nhận mã hoặc hình in trùng bản gốc. Không tái sử dụng mã L03 như một định danh đã xác thực. S01 giữ chủ đề gốc; các phân cảnh và nhánh số là thiết kế mới. Thời lượng 20 phút trong tài liệu gốc là hướng dẫn buổi 1, không phải thời lượng tutorial mới.

## 4. Bản đồ tài liệu

| Tài liệu | Dùng khi |
|---|---|
| [gameplay-overview.md](gameplay-overview.md) | Hiểu mục tiêu, chuẩn bị, luật chơi và hành trình |
| [interaction-rules.md](interaction-rules.md) | Thiết kế/mô phỏng điều phối, quyền chủ động, hỗ trợ và an toàn |
| [gameplay/G00-opening.md](gameplay/G00-opening.md) | Mở đầu, đánh thức Mây |
| [gameplay/G01-core-loop.md](gameplay/G01-core-loop.md) | Tung xúc xắc, di chuyển, rút thẻ, chuyển lượt |
| [gameplay/G02-happy.md](gameplay/G02-happy.md) | E01 Vui |
| [gameplay/G03-sad.md](gameplay/G03-sad.md) | E05 Buồn |
| [gameplay/G04-angry.md](gameplay/G04-angry.md) | E13 Giận |
| [gameplay/G05-sparrow.md](gameplay/G05-sparrow.md) | Sẻ nhảy lò cò |
| [gameplay/G06-butterfly.md](gameplay/G06-butterfly.md) | Bướm vỗ cánh |
| [gameplay/G07-tree.md](gameplay/G07-tree.md) | Cây đung đưa |
| [gameplay/G08-new-class.md](gameplay/G08-new-class.md) | S01 Mây vào lớp mới |
| [gameplay/G09-ending.md](gameplay/G09-ending.md) | Tổng kết, vật phẩm, lời chào |
| [validation/playthroughs.md](validation/playthroughs.md) | Mô phỏng hành trình và tình huống ngoài dự kiến |
| [validation/acceptance.md](validation/acceptance.md) | Review, thử nghiệm Wizard of Oz, tiêu chí chấp nhận |
| [open-decisions.md](open-decisions.md) | Quyết định chưa chốt và điều kiện chuyển sang thiết kế hệ thống |

## 5. Nạp context theo công việc

Mỗi file gameplay là một đơn vị thiết kế riêng, không phải một pipeline runtime bắt buộc. Khi review một thẻ, đọc phần tổng quan, quy tắc tương tác chung, file thẻ và các quyết định mở có liên quan. Chỉ đọc G01/G09 nếu thay đổi ảnh hưởng tiến trình hoặc ghi nhận kết quả. Không cần nạp nội dung sáu thẻ khác. Khi mô phỏng xuyên suốt, đọc các thẻ thuộc đường đi đã chọn và phần validation. Nếu phát hiện mâu thuẫn, quay lại quyết định có liên quan; không tự sửa luật chung trong một file con.
# thienNguyenBenVung
