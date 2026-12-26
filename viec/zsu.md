# ZSU: dựng tủ, ván gỗ công nghiệp
> Dùng khi: dựng tủ bằng ZSU, hỏi nút ZSU, bản lề, ngăn kéo, liên kết, dán cạnh, khử dao

Theo ZSU 4.9.9 (30/10/2026), bản đầu tiên chạy được trên SketchUp 2026, 2027. Trang của hãng không có hướng dẫn từng nút: tính năng lấy từ nhật ký cập nhật, thứ tự bấm là suy ra, chưa chạy thử. Khác trên máy thì theo máy.

## Em làm được gì
Em không bấm được nút ZSU. Em đo, dựng khối phác đúng kích thước, soát ván, rồi chỉ người dùng bấm từng bước. Không sửa ván ZSU bằng Ruby, Push/Pull, Scale, Explode, Solid Tools, lệnh Megasu, không đổi tên group ván: dữ liệu khoan, dán cạnh sẽ mất và KSU đọc sai. Muốn kéo dài ván thì dùng Co kéo của ZSU.

Người dùng chỉ cần model để xem, chưa đem sản xuất: dựng bằng `build` theo việc do_go cho nhanh.

## Hỏi trước, gom một lần
Kích thước tổng, số khoang, cánh, ngăn kéo; vật liệu và độ dày ván thùng, hậu, cánh, loại chỉ; cánh trùm, lọt hay lùa; bản lề, ray, liên kết; xưởng có cài đặt mẫu ZSU nào không, có thì dùng đúng mẫu đó.

## Thứ tự dựng một tủ
1. Khối bao đúng rộng, sâu, cao (em dựng bằng `build`).
2. Tạo ván: hồi, nóc, đáy, hậu từ mặt khối; đợt, vách thì rê vào khoảng trống giữa các ván.
3. Độ dày, Co kéo, Bo góc cho khớp.
4. Tạo cánh, Đục khung nếu cánh kính, Ngăn kéo, Bản lề.
5. Liên kết, Mộng gỗ, rồi Bào rãnh, Âm dương, Khấu ván, Tiết diện. Có ván cong thì Uốn cong.
6. Khử dao, Dán cạnh. Ván lỗi thì Phục hồi. Lưu file.
7. Em soát: mỗi ván một group, đúng độ dày, `measure` với `chong` không có ván chồng ngoài chỗ ngàm. Người dùng duyệt rồi mới qua ksu.

## Phím chung
Tab đổi chế độ, Ctrl đối xứng hoặc chế độ phụ, Shift khoá hoặc ép kiểu, Alt chế độ phụ hoặc xoá, Enter làm trên vùng chọn sẵn, Esc thoát. Ô số chỉ gõ số, không gõ chữ, không để 0 hay số âm nếu nút không cho. Chọn cài đặt mẫu trước khi gõ số; đừng đổi cài đặt khi nút đang chạy dở.

## Nút dựng ván
- **Tạo ván:** rê vào mặt hoặc khoảng trống rồi bấm; chọn mặt sẵn thì Enter. Alt chọn mặt mở rộng. Tự xoay vân.
- **Độ dày:** bấm vào ván rồi gõ.
- **Co kéo:** kéo cạnh hay chùm điểm, giữ độ dày và lỗ khoan. Ctrl quét thêm điểm, mũi tên khoá trục. Co một tấm có thể làm các bản chép đổi theo: kiểm lại.
- **Bo góc:** Tab đổi kiểu bo, Shift bo mọi góc, Ctrl trả lại góc đã bo.
- **Nối ván:** chọn ván, Enter; Tab đổi chiều.
- **Phục hồi:** đưa ván về sạch: phục hồi hoàn toàn, xoá liên kết và tiết diện, hoặc xoá mặt và nét thừa.

## Cánh, ngăn kéo, bản lề
- **Tạo cánh:** cách vẽ Tự do, 2 điểm, 3 điểm. Tab đổi tổng thể hay nội bộ, Ctrl đổi hướng chia, Alt đổi vị trí chia. Đặt Hở giữa các cánh, Hở biên ngoài; cánh lùa thì khe là số âm. Esc để thoát.
- **Đục khung:** chọn nhiều ván làm một lần; đặt chiều rộng khung, hèm kính, khử dao.
- **Ngăn kéo:** nhìn thẳng mặt trước rồi mới bấm, nút lấy chiều theo góc nhìn. Tab đổi cách vẽ; chọn kiểu đáy, ray, chia ngang. Kiểm chiều dài ray ở hình xem trước.
- **Bản lề:** bấm lên mặt cánh. Tab đổi loại, Tự động để tự nhận trùm hay lọt. Số lượng 0 là chỉ đánh dấu hướng mở. Kiểm bản lề tránh đợt, khoan mồi đúng hồi.

## Gia công trên ván
- **Liên kết:** cam, chốt, ốc giữa hai ván chạm nhau. Ctrl đánh luôn cạnh đối diện, Alt đảo mặt. Ván phải chạm đúng, không hở, không chồng.
- **Mộng gỗ:** như Liên kết; Shift là mộng âm.
- **Bào rãnh:** rãnh hậu, LED, luồn dây. Shift ép thẳng, Alt xoá rãnh.
- **Âm dương:** ngàm giữa các ván, có hở cạnh thêm. **Khấu ván:** lấy một thanh cắt vào ván khác, Tab đổi vai. **Tiết diện:** gắn nét gia công lên mặt ván, Ctrl đánh xuyên.
- **Uốn cong:** xẻ rãnh hoặc bào nền, có tấm lót, xương dưỡng để làm thật.
- **Khử dao:** khoét tai ở góc trong cho dao tròn cắt lọt, kiểu tròn, vuông, giữa góc; làm hàng loạt được.
- **Dán cạnh:** chọn cả tủ, chọn loại chỉ rồi dán. Chế độ Chặn cạnh: chọn nhiều tấm rồi Enter. Alt để xoá.
- **Cài đặt:** Cô lập đối tượng, Chế độ scale đơn giản, chuẩn hoá vật liệu, rã Dynamic Component. Thoát cô lập trước khi lưu cài đặt.

Kích hoạt, gỡ kích hoạt, cập nhật, đồng bộ cài đặt: chỉ người dùng làm.

## Tên cũ
Khôi phục ván là Phục hồi, Đường xẻ rãnh là Uốn cong, Mộng liên kết là Mộng gỗ, Liên kết ngang là Liên kết, Ngàm âm dương là Âm dương. Từ 4.1.1: Tạo cánh đổi mặt trong ngoài bằng Tab, Bản lề đổi loại bằng Tab.
