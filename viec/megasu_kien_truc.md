# Megasu: tường, cửa, thang, mái, cột, ốp lát
> Dùng khi: cần mã lệnh hoặc cách bấm lệnh tường, cửa, sàn, thang, mái, dầm, assembly, ốp lát của Megasu

Đọc megasu trước để biết cách gọi, megasu_quy_trinh để biết thứ tự, cong_trinh để lấy kích thước. Ngoặc vuông là thứ phải chọn trước.

## Cách bấm đáng nhớ
- Wall: đặt Thickness, Height; bấm từng điểm như Line; sửa sau bằng Entity Info hoặc kéo đầu tường. Tường bao lấy theo mặt ngoài: không thấy ô chọn đường chuẩn thì vẽ đường lùi vào nửa chiều dày.
- Door, Window: chọn mẫu trong bảng thư viện rồi rê lên tường. Bắt được cả nét CAD trên sàn.
- Opening: Tab đổi hình chữ nhật, vòm, tròn; gõ khoảng cách hoặc `1200x1400`.
- Open Leaf mở cánh quanh cạnh bản lề gần con trỏ. Close Leaves đóng lại hết.
- Recut Opening khoét lại ô cửa và lấp lỗ do cửa đã xoá để lại.
- Stair: Tab đổi kiểu. Stair From Faces cần mỗi bậc là một mặt kín.
- Roof: chế độ Normal gộp mái dốc hai bên, bốn bên, một bên; Thickness 0 chỉ dựng mặt; Ctrl giữ mặt nền.
- Roof Tiles chỉnh cỡ bằng Tile Width, có nắp đỉnh kiểu Angular, Round, Thai.
- Floor, Ceiling: bấm trong lòng tường bao là dựng; chiều dày, lùi mép sửa trong Entity Info.
- Footing: chọn cột trước thì đặt móng dưới mọi cột cùng lúc. Build Finish có 15 mẫu vách trang trí kiểu CNC.
- Glazing xoay lưới ô theo góc bất kỳ từ bản 1.9.2.
- Assembly (lan can, hàng cột, máng xối): cụm tự đặt ở hai đầu và các góc. Thư mục Roof có 7 kiểu máng xối.

## Mã lệnh tab Architecture
- `wall` Tường: Vẽ tường có chiều dày theo các điểm bấm như công cụ Line, nối góc chữ L và chữ T.
- `walls_from_edges` [vật] Tường từ cạnh: Dựng tường solid từ các cạnh chọn sẵn hay dọc viền các mặt sàn chọn sẵn, nối góc chữ L, T và X.
- `door` Cửa đi: Đặt cửa đi tham số: rê chuột lên tường rồi bấm để khoét ô cửa.
- `door_from_face` Cửa đi từ mặt: Dựng cửa đi không thanh dưới, lấp kín mặt ô cửa chọn sẵn hay bấm vào.
- `window` Cửa sổ: Đặt cửa sổ tham số: rê chuột lên tường rồi bấm để khoét ô cửa.
- `window_from_face` Cửa sổ từ mặt: Dựng khung, cánh và kính cửa sổ lấp kín mặt ô cửa chọn sẵn hay bấm vào.
- `glazing_from_faces` [mặt] Vách kính từ mặt: Biến các mặt đang chọn thành vách kính: mỗi cạnh thành một thanh đố, mỗi mặt thành một tấm kính.
- `opening` Ô cửa: Khoét ô cửa trống hình chữ nhật, vòm, tròn hay tùy chỉnh trên tường: rê chuột lên tường rồi bấm.
- `opening_from_face` Ô cửa từ mặt: Khoét ô cửa xuyên tường đúng hình từng mặt chọn sẵn, không kèm cửa đi hay cửa sổ.
- `recut_opening` Khoét lại ô cửa: Khoét hay khoét lại ô cửa của cửa đi, cửa sổ hay tường chọn sẵn và lấp lỗ do cửa đã xóa để lại.
- `open_leaf` Mở cánh: Mở cánh cửa hay cánh tủ quanh cạnh bản lề gần con trỏ nhất và nhớ vị trí lúc đóng.
- `close_leaves` Đóng cánh: Đóng cánh chọn sẵn và cánh của cửa chọn sẵn về vị trí đóng đã nhớ.
- `place_in_wall` Đặt vào tường: Đặt component cửa đi hay cửa sổ lên mặt tường và khoét xuyên tường phía sau.
- `move_opening` Dời ô cửa: Dời cửa đi, cửa sổ hay ô cửa trống dọc tường, lấp lỗ cũ và khoét lỗ mới ở chỗ đặt.
- `delete_opening` Xóa ô cửa: Xóa cửa đi, cửa sổ hay ô cửa trống và lấp tường ở chỗ cũ.
- `roof` Mái: Dựng mái thường, Mansard hay châu Á trên một mặt nằm ngang.
- `roof_frame` [mặt] Khung mái: Dựng xà gồ, kèo chéo và sống nóc, cầu phong, li tô trên mặt mái chọn sẵn.
- `ceiling` Trần: Tạo trần phẳng, giật cấp hay trần thả ở chiều cao đặt sẵn, bên trong tường bao quanh điểm bấm.
- `floor` Sàn: Tạo sàn bên trong tường bao quanh điểm bấm.
- `stair` Cầu thang: Dựng cầu thang thẳng, chữ L, chữ U hay xoắn bằng cách bấm điểm đầu, hướng.
- `stair_from_faces` Cầu thang từ mặt: Dựng vế thang và chiếu nghỉ từ các mặt nằm ngang chọn sẵn hay bấm vào.
- `ramp` Ram dốc: Dựng ram dốc thẳng hay cong, dạng mặt hay khối nêm đặc, từ một mặt nằm ngang.
- `column` Cột: Vẽ cột như Hình lập phương, bằng cách bấm tâm đáy, chiều rộng đáy vuông và chiều cao.
- `column_from_grid` [vật] Cột từ lưới: Đặt cột vuông tại mỗi giao điểm của đường dựng hay cạnh trên cùng một mặt phẳng.
- `beam` Dầm: Vẽ dầm giữa 2 điểm bấm, treo dưới đường nối, tiết diện chữ nhật hay chữ I.
- `beam_along_path` Dầm theo đường: Dựng một dầm liền treo dưới các cạnh hay đường cong chọn sẵn.
- `beam_from_grid` Dầm từ lưới: Dựng lưới dầm từ các cạnh hay đường dựng cắt nhau rồi gộp thành một khối solid.
- `footing` Móng: Đặt móng dưới cột, xoay theo cột và lấy cỡ theo chân cột: rê chuột lên cột.
- `strip_footing` Móng băng: Dựng một móng băng liền, mặt trên nằm trên các cạnh hay đường cong chọn sẵn.
- `assembly` Assembly: Hiện assembly đang dùng.
- `pick_assembly` Lấy assembly: Lấy một assembly đã dựng trong model làm assembly đang dùng, kèm chiều cao, khoảng lệch và bước.
- `build_assembly` Dựng assembly: Dựng assembly đang dùng theo các điểm bấm, với chiều cao.
- `assembly_along_path` Assembly theo đường: Dựng assembly đang dùng dọc các cạnh hoặc đường cong chọn sẵn, mỗi đường liền một assembly.
- `create_assembly` Tạo assembly: Dựng assembly mới từ một khoang mẫu trong cửa sổ có ba tab Tiết diện, Component, Phần chèn.
- `edit_assembly` Sửa assembly: Sửa assembly ngay tại chỗ trong cùng cửa sổ với Tạo assembly: khoang đầu thành khoang mẫu.
- `replace_assembly` Thay assembly: Thay từng assembly bấm vào, kể cả trong group, bằng assembly đang dùng, dựng lại.
- `replace_all_assemblies` Thay assembly hàng loạt: Bấm một assembly: mọi assembly dựng giống hệt trong model, ở mọi cấp lồng.
- `finish` Hoàn thiện: Hiện lớp hoàn thiện đang dùng, bấm để mở thư viện mặt dựng, mẫu lát sàn, ngói và tôn.
- `pick_finish` Lấy hoàn thiện: Lấy mặt dựng đã dựng hay lớp đã lát làm lớp hoàn thiện đang dùng, kèm loại và thông số.
- `build_finish` Dựng hoàn thiện: Dựng lớp hoàn thiện đang dùng trên mặt chọn sẵn hay bấm vào: mặt dựng, mẫu lát sàn có mạch thật.
- `build_finish_from_points` Dựng hoàn thiện từ điểm: Dựng lớp hoàn thiện đang dùng trên đường bao bấm từng góc thay cho mặt.
- `create_finish` Tạo hoàn thiện: Lưu hình đang chọn thành lớp hoàn thiện mới cùng loại với lớp đang dùng.
- `edit_finish` Sửa hoàn thiện: Sửa mặt dựng đã dựng bằng chính công cụ của nó: bỏ hay trả đố vách kính, gộp ô, lật phía.
- `replace_finish` Thay hoàn thiện: Thay từng mặt dựng hay lớp lát bấm vào, kể cả trong group, bằng lớp hoàn thiện đang dùng.
- `replace_all_finishes` Thay hoàn thiện hàng loạt: Bấm một mặt dựng hay lớp lát: mọi mặt dựng, lớp lát cùng mẫu và cùng thông số trong model.
