# Dựng và sửa hình
> Dùng khi: dựng món nhiều tấm, khoét, cắt, sweep, sửa hình có sẵn

## Trước khi dựng
1. Xem hết ghi chú, ảnh, comment, tệp gửi kèm và phần đang có trong model rồi mới hỏi. Chữ có mũi tên trong model chỉ vào đâu thì sửa đúng món đó. Còn thiếu thì hỏi gọn một lần.
2. Việc lớn thì viết phương án ngắn, có số, chờ người dùng đồng ý.
3. Đo lại bằng mặt thật trong model. Cột nhô ra làm đo nhầm mặt tường.
4. Đang mở sửa nhóm thì thoát ra trước khi đo hoặc dựng món ở ngoài: `Sketchup.active_model.active_path = nil`.

## Dựng
1. Tấm ván, tường, sàn, khối hộp: dùng `build`, gom cả món vào một lần, đặt `nhom` là tên món. Tính hết toạ độ trước, theo mép ngoài, rồi mới gọi.
2. Món giống nhau (đợt, chân, cánh): một `ten`, nhiều điểm `o`.
3. Khoan lỗ, dãy lỗ, vát, bo cạnh thẳng, cộng trừ khối, dời, xoay, đổi tên, tag, vật liệu trên món có sẵn: có công cụ `modify` thì dùng, gom cả danh sách vào một lần. Nó tự kiểm khối kín và thể tích. Cạnh cong, cạnh lõm, món có nhóm con thì nó không làm.
   - Báo có nhiều bản: hỏi người dùng đổi hết hay chỉ món này, đừng tự chọn.
4. Hình khác hộp, hoặc chưa có `modify`, thì dùng `run_ruby`:
   - Vẽ mặt, kiểm chiều (`face.reverse! if face.normal.z < 0`) rồi mới `pushpull`. Đọc cao độ trước và sau để không đùn ngược.
   - Khoét hốc: vẽ mặt đúng trên mặt tấm rồi đùn vào. Xong phải thấy lỗ, hốc thật trong ảnh cận cảnh; khối kín không có nghĩa là đã khoét.
   - Người dùng đặt sẵn khối làm dao: cắt đúng vị trí, đúng cỡ, cho mọi khối cùng tên.
   - Sau khi hợp, trừ khối: xoá cạnh thừa giữa hai mặt đồng phẳng, kiểm khối còn kín.
   - "Bán kính R, 1 segment" là vát cạnh R, không phải bo cong.
   - Kích thước AxB, lỗ khoét: xác định chiều nào chạy dọc mép. Không chắc thì nói cách hiểu đã chọn.
   - Quét tiết diện theo đường: người dùng đã chọn tiết diện thì dùng luôn, không chép tay toạ độ vì dễ thiếu điểm.
5. Mã cộng dồn (dời thêm vài mm) phải có chốt để chạy lần hai không dời tiếp. Lọc không ra món nào thì `raise`, đừng im lặng.
6. Tìm món bằng `respond_to?(:definition)` để lấy cả group lẫn component.
7. Phụ kiện liên kết nằm âm trong vật liệu, không lộ ra mặt ngoài; phần chuyển động không quẹt món chung quanh.
8. Móc, khoá, thanh cài: vẽ đúng trạng thái đã ăn vào nhau, kiểm bằng mặt cắt. Sửa một chỗ thì rà mọi chỗ dùng kiểu liên kết đó.
9. Vật ăn vào tường một chút làm mất nét phía sau thì cho tường lùi sau vật 1 mm. Giữa các tấm với nhau vẫn phải chạm mặt.

## Sửa
1. Không xoá rồi vẽ lại, không explode. Việc bắt buộc làm mất thông tin của món thì nói trước.
2. Component có nhiều bản: sửa bên trong là đổi mọi bản. Chỉ đổi một bản thì `make_unique` trước.
3. Model có nhiều bản thể hiện cùng một món: sửa một bản thì đồng bộ các bản kia, rồi so lại số lượng, vị trí.
4. Xoá phần tử cuối cùng trong nhóm thì nhóm cũng mất theo.
5. Đối tượng của plugin khác (Megasu có từ điển `PBFence`, ván ZSU): không push pull, scale, explode hay sửa hình bằng Ruby, `modify` vì mất thông số. Đọc megasu hoặc zsu để biết cách sửa đúng.

6. Vừa làm sai: có công cụ `undo_last` thì lùi đúng lần đó rồi làm lại, đừng vẽ chồng lên. Nó từ chối là đã có việc của người dùng xen vào, khi đó sửa tiếp cho đúng.

## Kiểm trước khi báo xong
1. `measure` với `chong`: các tấm chạm mặt nhau, không hở, không lấn.
2. `measure` đúng số đo đã hứa, đúng cao độ, khối kín.
3. Một ảnh `screenshot` là đủ, trừ khi có khoét, cắt. Công cụ có `mon`, `goc`, `scene` thì chụp thẳng món hay góc cần xem, đừng tự đổi góc nhìn của người dùng.
4. Nhiều món giống nhau: làm xong và kiểm một món rồi mới làm tiếp.
5. Nói rõ số nào là tự chọn, phần nào chưa kiểm. Đếm thấy thiếu thì kiểm lại cách lọc trước khi kết luận.
