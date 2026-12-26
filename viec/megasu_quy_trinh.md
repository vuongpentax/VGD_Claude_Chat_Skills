# Các bước dựng công trình bằng Megasu
> Dùng khi: dựng tường từ bản CAD, lưới cột, thang, mái, ốp lát, phào, dọn file bằng Megasu theo thứ tự

Kích thước lấy ở việc cong_trinh. Cách gọi lệnh lấy ở việc megasu. Thứ tự dưới đây phần lớn chưa chạy thử: xong mỗi bước phải đo lại, và thử trên chỗ nháp trước với công trình thật. Dấu (tay) là người dùng bấm.

## 1. Lưới trục, cột, dầm, móng
1. Vẽ lưới: `run_ruby` thêm đường gióng (`entities.add_cline`) đúng số, hoặc Guide Line (tay). Lưới lệch vài mm thì thiếu cột ở giao điểm đó.
2. Chọn lưới, Column from Grid: mỗi giao điểm một cột. Đếm cột bằng số giao điểm.
3. Chọn lưới, Beam from Grid. Móng: Footing dò chân cột, Strip Footing theo cạnh trục móng.
4. Cỡ cột, dầm chỉnh trong Entity Info (tay). Gán tag kết cấu, gom đường gióng vào tag Lưới để tắt.

## 2. Tường từ bản vẽ CAD, cửa
1. Nhập DWG: đơn vị mm, bật Import Linework Flattened để mọi nét về Z = 0. Gom vào một group, tag riêng, khoá lại. Đo một kích thước đã biết để chắc không sai 10 hay 1000 lần.
2. Tắt lớp CAD không cần, xoá nét rác, nối nét vụn bằng Weld to Arcs hoặc Simplify Curves. Nét chồng làm tường đứt.
3. Chọn cạnh trục tường, Edges to Walls. Chiều dày, chiều cao chỉnh trong Entity Info (tay), không Push Pull.
4. Cửa: Door, Window, Opening (tay): chọn mẫu, rê lên tường, bắt trung điểm cạnh đáy, gõ khoảng cách tới đầu tường hoặc `1200x1400`. Tường nằm trong component dùng nhiều lần thì mở component đó trước.
5. Đã có ô khoét sẵn đúng cỡ: Door from Face, Window from Face, bấm vào ô là cửa vừa khít.
6. Dời cửa bằng Move Opening, chỗ cũ tự liền lại. Bậu cửa sổ chỉnh ở ô Sill trong Entity Info. Kiểm chiều mở trên mặt bằng.

## 3. Sàn, cầu thang
1. Floor: bấm trong lòng tường bao là ra sàn (tay), chiều dày chỉnh trong Entity Info. Sàn hạ là sàn riêng.
2. Vẽ mặt bằng thang: mỗi bậc, mỗi chiếu nghỉ là một mặt kín. Chọn các mặt, Stair From Faces, Tab chọn kiểu Slab (tay). Không đẩy khối từng bậc.
3. Hoặc Stair, Stair L/U rồi sửa số bậc trong Entity Info (tay). Phím mũi tên xuống tách bậc khỏi bản thang.
4. Khoét sàn tầng trên sau khi đã chốt thang.

## 4. Mái
1. Mặt nền mái là một mặt phẳng kín: offset đỉnh tường ra bằng độ vươn, xoá nét chia.
2. Chọn mặt, Roof chế độ Normal, Enter xem, Enter chốt (tay). Giữ lại mặt nền thì nhấn Ctrl. Dựng một lần trên cả mặt để khung và ngói thẳng hàng.
3. Roof Frame, Roof Tiles, máng xối (Assembly, thư mục Roof). Ngói rất nặng: tag riêng, tắt khi dựng tiếp.

## 5. Ốp lát, mặt dựng
1. Chọn mặt, Build Finish, chọn mẫu, Enter xem, Enter chốt (tay). Không có mặt thì Build Finish from Points, bấm các góc.
2. Vách kính: Glazing from Faces trên các mặt đã chia ô: mỗi cạnh một thanh đố, mỗi mặt một tấm kính. Mặt gốc bị thay.
3. Đổi kiểu hàng loạt: Replace All Finishes.

## 6. Phào, lan can
1. Một tiết diện (len, phào): Sweep Along Path theo cạnh có sẵn (mã `profile_along_path`, xem megasu_sua); góc tự vát. Sửa sau bằng Edit Profile, Edit Path.
2. Nhiều tiết diện hoặc cụm lặp: Build Along Path với một assembly.
3. Cụm theo mẫu riêng: chọn vật mẫu, Create Assembly, Import, chỉnh ba tab Profile, Component, Span, lưu mẫu (tay).

## 7. Mặt cong, vải
1. Các tiết diện cùng số đoạn (Rebuild Curves) rồi Loft; hai ray thì Sweep Rails; bốn cạnh thì Patch.
2. Megasu trước 1.9.2 mà chạy Pipe theo đường lò xo hay đường tự cắt có thể làm văng SketchUp.
3. Rèm, vải phủ: Cloth Gravity. Dáng phồng đơn giản thì Inflate dễ chỉnh hơn.

## 8. Rải, mảng
Vật mẫu làm component trước. Scatter xếp lưới hoặc rải ngẫu nhiên trên mặt, Grid Array gõ `4x3`, Path Array dàn dọc đường, Random Transform làm lệch tự nhiên.

## 9. Vật nhập vào quá nặng
1. Optimize Model giảm mặt, Retopology dựng lại lưới, Proxy thay hộp nhẹ, Create Cutout cho cây, người dạng ảnh.
2. Heal Faces, Heal Holes, Heal Corners lấp lỗ và bỏ góc bo. Chỉ dùng cho vật bối cảnh, trên bản sao. Không dùng cho ván có lỗ khoan, tường có ô cửa.

## 10. Dọn trước khi giao
1. Người dùng lưu file trước. Rồi Fix Flipped, Purge Coplanar Edges, Quick Purge.
2. Dọn cạnh trên đối tượng có thông số có thể làm mất thông số: chừa chúng ra.
3. Tắt tag Lưới, xoá đường gióng thừa, soát tên group và tag, chạy `checkup`.
