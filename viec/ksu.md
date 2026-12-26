# KSU: gắn nhãn, xếp ván, xuất file CNC
> Dùng khi: nesting, sơ đồ cắt, thống kê ván, in tem, xuất DXF hoặc NC, hỏi nút KSU

Theo KSU 2.9.9 (12/12/2026). Thứ tự bấm là suy ra từ nhật ký của hãng, chưa chạy thử. Khác trên máy thì theo máy.

## Em làm được gì
Em không bấm được nút KSU. Em soát model trước (đếm tấm, độ dày, vật liệu, ván chồng), chỉ người dùng từng bước, rồi đối chiếu số tấm.
**Bắt buộc:** không gửi file sang máy CNC, không chạy máy. File NC sai có thể hỏng ván, dao, máy: người dùng tự xem mô phỏng và duyệt. Khổ ván, khe cắt, dao, post processor phải hỏi xưởng, không đoán.

## Từ tủ tới sơ đồ cắt
1. **Gắn nhãn** cả model, bấm Kiểm nhãn tới khi hết tấm thiếu. Hay sót tấm chữ U, chữ L, tam giác nhỏ.
2. **Đổi tên** theo quy ước xưởng: Tiền tố, Tên mới, Hậu tố, Ghi chú; Enter áp dụng. Tấm đã gắn nhãn chỉ đổi tên ở đây, không đổi bằng Outliner hay Ruby.
3. **Nesting:** khổ ván, Tấm cách nhau, Tấm cách lề, lề hai mặt, cột Xoay tấm theo vân. Hậu kỳ sâu dồn ván thêm, mặc định 5 phút. Đọc hết cảnh báo: tấm vượt khổ, tấm ẩn bị bỏ, lỗ lòi viền.
4. Sửa tay: **Xếp tấm** kéo tấm, tự hút đúng khe, Tab xoay 90 độ (Shift+Tab 45), bấm mặt sau để lật; **Chọn tấm** tìm theo ID, thay tấm; **Thêm tấm**; **Xếp hàng**; **Tối ưu ván** dồn góc, bỏ ván thừa. Enter xếp lại ván, Shift+Enter chỉ hậu kỳ.
5. **Nét cắt cuối** (Thủ công hoặc Tự động), **Chống bay** cho tấm nhỏ khỏi văng, **Đánh số ván**.
6. **Thống kê:** ván, mét dán cạnh, cam, chốt, bản lề; Ctrl+C dán qua Excel.
7. **In tem:** chọn mẫu, tích ván cần in, xem trước rồi người dùng in.

## Xuất file máy
1. **Gia công:** kiểm Cấu hình layer, bảng dao, post processor đúng máy, đơn vị mm, gốc cao độ Mặt bàn.
2. Xem Mô phỏng 2D, 3D. Sửa hết cảnh báo: dao quá lớn, đường dao lấn tấm, sâu quá độ dày, đường hở.
3. Xuất DXF, bật Bản vẽ tổng hợp để soát; hoặc Xuất NC vào thư mục riêng.

## Soát trước khi xuất
1. Số tấm 3D bằng số tấm trên sơ đồ. Có Dynamic Component thì đếm kỹ, có thể sinh tấm chồng khít.
2. Vật liệu, độ dày đúng từng tấm; không tấm nào tô màu lấn, vượt khổ, lấn vùng cắt cuối.
3. Đếm bản lề ở model 3D: Thống kê có thể sót bản lề của cánh không đưa vào nesting.
4. Góc trong đã khử dao. Mặt trước, mặt sau của ván hai mặt khớp nhau.

## Phím trên sơ đồ
Tab 90 độ, Shift+Tab 45, Ctrl+Tab 15, Ctrl+Shift+Tab 5; Alt kèm lăn chuột xoay 15; mũi tên dời ván; Shift khi kéo trượt theo trục; bấm đúp ô tên để đổi tên. F1 tới F4 chuyển giữa Nesting, In tem, Thống kê, Gia công. Phím Del chưa xoá được tấm ở bản 2.9.9. Đang tối ưu thì đừng chuyển sang model khác, lượt chạy sẽ bị huỷ.

## Tên cũ
Xuất bản vẽ là Xuất DXF; File tổng là Bản vẽ tổng hợp; gốc cao độ Đáy ván là Mặt bàn; hoàn tác ở Đổi tên dùng Ctrl+Z.
