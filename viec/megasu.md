# Dùng Megasu từ khung chat
> Dùng khi: gọi lệnh Megasu, hoặc sửa tường, cửa, mái, phào do Megasu tạo. Đọc trước các việc megasu khác

Megasu là bộ công cụ chạy trên thanh ribbon của SketchUp 2023 tới 2027. Tên lệnh ở đây theo bản 1.9.5 (25/12/2026), mã lệnh theo bản đang chạy ngày 21/12/2026. Chỗ ghi "đã chạy thử" là đã làm thật; còn lại lấy từ tài liệu, làm xong phải đo lại.

## Luật
1. Chỉ gọi lệnh có sẵn như bấm nút. Không mở, không giải mã, không sửa mã của Megasu.
2. Chỉ gọi các mã có trong những việc megasu_*. Mở, lưu, trả về bản lưu, nhập, xuất, chia sẻ, đưa lên mạng, cập nhật, đổi cài đặt Megasu: để người dùng tự bấm nút.
3. Đối tượng có thông số (tường, cửa, thang, mái, cột, dầm, phào, dập hình, assembly, hoàn thiện, sàn) chỉ sửa trong Entity Info hoặc bằng lệnh sửa của Megasu. Push Pull, dời đỉnh, Scale, Intersect, Solid Tools, Explode hay sửa hình bằng Ruby đều làm mất thông số. Lệnh nào làm mất thì nói trước.
4. Dời đối tượng Megasu bằng cách tạo bản sao mới thì bản sao mất thông số. Để nguyên chỗ mà dời.
5. Vật làm một lần thì để nguyên group. Cần đặt nhiều chỗ: bọc đúng một cấp group trước rồi mới tạo component; tạo component thẳng từ đối tượng Megasu thì mất tuỳ chỉnh.
6. Ctrl+Z có thể không xoá được đối tượng Megasu. Làm hỏng thì đếm lại, còn sót gì thì báo và xoá đúng vật vừa tạo.

## Gọi bằng Ruby (đã chạy thử)
Mỗi lệnh Megasu một lượt `run_ruby` riêng, không bọc `start_operation`, không gộp với phần vẽ khác. Dòng thoát nhóm phải có, vì Megasu vẽ vào nhóm đang mở.

```ruby
m = Sketchup.active_model
raise 'Máy chưa có Megasu' unless defined?(Megasu::Commands)
m.active_path = nil if m.active_path
m.selection.clear
m.selection.add(cac_canh_hoac_mat)
truoc = m.entities.to_a
Megasu::Commands.run(:ma_lenh)
moi = m.entities.to_a - truoc
cho = Megasu::Tool.current rescue nil
{ moi: moi.map { |e| [e.persistent_id, e.typename, (e.name if e.respond_to?(:name))] }, con_cho_bam: !cho.nil? }
```

1. `con_cho_bam` là true: lệnh đang chờ người dùng rê, bấm, gõ số hoặc Enter. Để lệnh mở, nói người dùng làm gì tiếp theo, đừng gọi `select_tool(nil)`.
2. Là false và có vật mới: xong. Đo kích thước, cao độ của vật mới.
3. Là false mà không có vật mới: lệnh không ra kết quả. Từ bản 1.8.3 Megasu im lặng khi không làm được, nên phải đếm, đừng coi im là xong.
4. Làm xong hẳn mới thoát lệnh: `Sketchup.active_model.select_tool(nil)`.
5. Báo không có lệnh: tên mã có thể đã đổi theo bản. Tra lại trên máy: `Megasu::Commands::ENTRIES.to_a.select { |e| e.inspect =~ /chữ cần tìm/i }.first(8).map { |e| e.inspect[0, 200] }`. Vẫn không thấy thì chỉ người dùng gõ tên lệnh vào ô Search trên ribbon.
6. Luôn chọn đầu vào trước khi chạy. Nhiều lệnh dọn, xoá, tô, hiện lại mà không chọn gì thì áp cho cả model.
7. Stretch xong vùng chọn vẫn còn: bỏ chọn trước khi chạy lệnh kế.

## Phím và cách gõ số, để chỉ người dùng
- Enter chốt, Esc huỷ. Đổi sang công cụ khác giữa chừng thì kết quả vẫn giữ.
- Roof, Build Finish, Loft: chọn trước, Enter xem trước, Enter lần nữa để chốt.
- Tab đổi kiểu hoặc chế độ. Alt đổi chế độ phụ. Ctrl thường là tạo bản sao. Shift khoá trục hoặc chọn thêm. Chuột phải sửa điểm trước khi dựng.
- Ô Measurements: `45` là góc; `4x3` là số cột x số hàng; `1000mm, 1, 1` là kích thước xen hệ số theo trục; `1200x1400` là ô cửa; `*5`, `/5` sau khi đối xứng có giữ bản gốc; `0.8,1.2` là khoảng ngẫu nhiên.
- Thông số khác nằm ở thanh trượt dưới đáy khung nhìn. Rê chuột lên nút có dòng Hint chỉ cách bấm.
- Nút xám là lệnh không có ở bản SketchUp đang dùng.

## Cách làm đã chạy thử
**Dầm, thanh theo đường** (`beam_along_path`), chỉ dùng cho kết cấu nhà. Mặt cắt cân giữa theo chiều ngang và treo DƯỚI đường, nên vẽ đường ở cao độ mặt trên của thanh.
1. Không chọn gì, chạy lệnh, lấy `t = Megasu::Tool.current`, đặt `t.adopt(type: 0, width: ..., depth: ...)`, thoát bằng `select_tool(nil)`.
2. Chọn các cạnh, chạy lại. Ra một group "Dầm" liền mạch, góc tự vát.

**Mỗi cạnh một thanh** (`bars_from_edges`): chọn cạnh, chạy, lấy công cụ, đặt chế độ 0, `rect_w`, `rect_h`, rồi `rebuild` và `apply`.

**Assembly theo đường** (`assembly_along_path`), dùng khi nhiều tiết diện chạy cùng nhau.
1. Lấy một assembly có sẵn trong model làm mẫu: group có từ điển `PBFence`, chọn bằng `Megasu::PB::Assemblies.choose("model:#{group.persistent_id}")`. Dùng `persistent_id`, không dùng `entityID`. Group không phải assembly thì tụt về mẫu "Railing".
2. Chọn cạnh, chạy lệnh. Tiết diện nằm bên TRÁI chiều đi; thứ tự tạo cạnh quyết định chiều.
3. Kiểm tên group ra có đúng mẫu không. Assembly chạy liền qua góc, chỉ ngắt ở chỗ ghép tấm.

**Ốp gạch** (`build_finish`): chọn vật liệu gạch làm vật liệu hiện hành, chọn một mặt, chạy lệnh, rồi nhờ người dùng nhấn Enter. Muốn bớt viên cắt thì dời điểm bắt đầu và xem số viên; xoay góc thường làm nhiều viên cắt hơn. Ra nhóm "Hoàn thiện sàn"; mảng ngạch cửa để riêng.

**Làm mềm cạnh** (`smooth`) cho group: chọn group, chạy lệnh, người dùng nhấn Enter, gõ 30, Enter. Chạy mà không gõ thì không thấy đổi.

**Chữ nét đơn** (`stroke_text`): chữ chỉ có cạnh, dạng group, sửa được chữ và chiều cao sau. Chữ nằm trong nhóm nào thì mở nhóm đó trước. Mở lệnh rồi để người dùng gõ chữ và bấm chỗ đặt. Trong nhóm lồng nhau chữ có thể lệch, đo lại rồi dời.

`Tool.current`, `adopt`, `rebuild`, `apply`, `PB::Assemblies` là phần nội bộ của Megasu, bản mới có thể đổi. Lỗi thì quay về để người dùng bấm nút.

## Tìm nút cho người dùng
Các tab: File, Edit, View, Camera, Select, Draw, Tools, Geometry, Component, Material, Architecture, Annotate, Settings. Nhanh nhất là gõ tên tiếng Anh vào ô Search trên ribbon. Tìm không thấy thì đọc megasu_ten_moi.
