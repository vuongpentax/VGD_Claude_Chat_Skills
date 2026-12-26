# Megasu: khung nhìn, mặt cắt, camera, nắng
> Dùng khi: cần mã lệnh hoặc cách bấm lệnh Section Box, camera, đi trong model, nắng, sương của Megasu

Đọc megasu trước để biết cách gọi. Ngoặc vuông là thứ phải chọn trước. Tạo cả bộ scene thì gọi `make_scenes`. Không đổi scene, kiểu hiển thị của người dùng khi chưa được nhờ.

## Cách bấm đáng nhớ
- Edit Sun: bấm đặt la bàn; phím mũi tên đặt nắng bên trái, phải, sau, trước camera.
- Create Camera: có điểm nhìn riêng; xoay, kéo, phóng hay đổi scene thì thoát khỏi camera. Convert to Scene để thành scene.
- Frame Ratio có khoá tỉ lệ khung.
- First-Person View đi bằng W A S D hoặc mũi tên; Alt đi xuyên tường.
- Section Box cắt sáu mặt; Section Slice là lát mỏng.

## Mã lệnh tab View
- `split_view` Chia đôi khung nhìn: Chia khung nhìn thành hai nửa, mỗi nửa một camera riêng.
- `floating_viewport` Khung nhìn nổi: Mở khung nhìn thứ hai trong một cửa sổ riêng, kéo sang màn hình khác và đổi cỡ được.
- `toolbars` Thanh công cụ: Bật tắt mọi toolbar SketchUp trên màn hình, bật lại thì hiện đúng các toolbar cũ.
- `view_cube` View Cube: Bật tắt khối lập phương ở góc trên bên phải khung nhìn, xoay theo camera.
- `dimensions` Kích thước: Hiện hay ẩn mọi kích thước trong model.
- `hidden_tags` Tag ẩn: Bật tắt nét đứt bao mọi vật nằm trên tag ẩn, không cần bật lại tag.
- `sections` Mặt cắt: Hiện hay ẩn mặt cắt, hộp cắt và cặp mặt cắt, vết cắt giữ nguyên.
- `model_axes` Trục model: Hiện hay ẩn trục model.
- `group_axes` Trục group: Hiện hay ẩn trục của mọi group và component.
- `text_labels` Nhãn chữ: Hiện hay ẩn mọi chữ và nhãn trong model.
- `hide_fade` Bỏ làm mờ: Thôi làm mờ phần còn lại của model khi đang mở group hay component để sửa, phần đó giữ đủ màu.
- `section_box` Hộp cắt: Tạo hộp cắt quanh vùng chọn hay cả model, có 6 mặt để kéo hay gõ số.
- `section_pair` Cặp mặt cắt: Tạo cặp mặt cắt gồm hai mặt cắt ngược chiều, chỉ giữ phần model nằm giữa hai mặt.
- `edit_section` Sửa mặt cắt: Sửa mặt cắt, hộp cắt hay cặp mặt cắt: kéo hay gõ khoảng cách để dời mặt cắt.
- `align_section` Căn mặt cắt: Xoay mặt cắt hay cặp mặt cắt sang hướng mới, giữ tên và trạng thái trong các scene.
- `saved_shadows` Bóng đổ đã lưu: Lưu thiết lập bóng đổ hiện tại như giờ, ngày, độ sáng, độ tối, đặt tên lần lượt Bóng 1, Bóng 2.
- `saved_fog` Sương mù đã lưu: Lưu thiết lập sương mù hiện tại như khoảng cách, màu, đặt tên lần lượt Sương 1, Sương 2.
- `edit_sun` Sửa nắng: Bấm một điểm để đặt la bàn, rồi bấm hoặc kéo quanh nó, gõ góc hay kéo thanh trượt Góc hướng bắc.
- `edit_fog` Sửa sương mù: Đặt chỗ sương mù bắt đầu và chỗ sương mù dày hẳn: bấm một điểm nơi sương bắt đầu.
- `color_by_slope` Màu theo độ dốc: Tô màu mặt trong vùng chọn, hay trong ngữ cảnh đang mở khi chưa chọn gì.
- `color_by_height` Màu theo cao độ: Tô màu mặt trong vùng chọn, hay trong ngữ cảnh đang mở khi chưa chọn gì.
- `attractor_color` [group] Màu theo điểm hút: Tô màu group, component đang chọn bằng dải màu chuyển theo khoảng cách tới điểm bấm.

## Mã lệnh tab Camera
- `first_person_view` Góc nhìn thứ nhất: Di chuyển trong model như game góc nhìn thứ nhất với trường nhìn kiểu game.
- `walk_along_path` Đi theo đường: Đưa camera đi dọc một đường đã chọn ở cao mắt, đi hết thì trở về góc nhìn ban đầu.
- `look_at_axis` Nhìn theo trục: Nhìn theo hướng gần nhất trong 6 hướng trục, giữ nguyên tâm nhìn.
- `look_at_face` Nhìn vào mặt: Nhìn thẳng vào một mặt, vuông góc với mặt phẳng của nó.
- `look_at_edge` Nhìn theo cạnh: Nhìn vuông góc vào mặt chứa cạnh và nghiêng góc nhìn để cạnh nằm ngang.
- `roll_view` Nghiêng góc nhìn: Nghiêng camera quanh hướng nhìn: kéo vòng xoay, bắt vào các vạch 15° của vòng, hoặc gõ góc.
- `level_view` Cân ngang góc nhìn: Cân ngang hướng nhìn, giữ nguyên vị trí mắt.
- `place_on_plan` Đặt trên mặt bằng: Đặt camera phối cảnh bằng cách bấm và kéo trên mặt bằng cắt tạm ở chiều cao mắt.
- `zoom_selected` Phóng tới vùng chọn: Phóng khung nhìn vừa vùng chọn, giữ nguyên hướng nhìn.
- `enter_room` Vào phòng: Vào không gian sau tường đã bấm, dời camera xuyên qua tường ở chiều cao mắt.
- `add_camera` Thêm camera: Lưu góc nhìn hiện tại thành camera mới, tên lần lượt Camera 1, Camera 2.
- `create_camera` Tạo camera: Tạo camera kèm điểm nhìn: bấm chỗ camera đứng, rồi bấm chỗ cần nhìn; bấm một đỉnh hay cạnh.
- `create_from_scene` Tạo từ scene: Tạo camera mang tên của mỗi scene có lưu camera; camera đã có tên đó thì lấy góc nhìn của scene.
- `camera_manager` Quản lý camera: Mở bảng liệt kê mọi camera trong model: bấm đúp dòng để nhìn qua camera, bấm tên để đổi tên.
- `update_camera` Cập nhật camera: Đặt camera đang chọn, hay camera vừa nhìn qua, theo góc nhìn hiện tại, giữ cỡ ảnh.
- `update_from_scene` Cập nhật từ scene: Đặt camera đang chọn, hay mọi camera khi không chọn camera nào.
- `convert_to_scene` Chuyển thành scene: Chuyển camera đang chọn, hay mọi camera khi không chọn camera nào, thành scene cùng tên.
- `show_frame` Hiện khung hình: Hiện hoặc ẩn lớp che xám bên ngoài khung hình theo tỉ lệ đã chọn, để bố cục ảnh trước khi xuất.
- `frame_ratio` Tỉ lệ khung hình: Đặt tỉ lệ và bật khung hình.
- `show_grid` Hiện lưới: Hiện hoặc ẩn lưới bố cục chính chọn trong danh sách bên cạnh, trên khung hình.
- `rule_of_thirds` Quy tắc một phần ba: Hiện lưới 3 x 3 trên khung hình.
- `golden_ratio` Tỉ lệ vàng: Hiện lưới tỉ lệ vàng trên khung hình, đường chia ở 38,2% và 61,8%.
- `show_sub_grid` Hiện lưới phụ: Hiện hoặc ẩn lưới phụ nét đứt chọn trong danh sách bên cạnh, trên khung hình.
- `diagonals` Đường chéo: Dùng hai đường chéo của khung hình làm lưới phụ, vẽ nét đứt chồng lên lưới chính.
- `center` Đường tâm: Dùng đường tâm của khung hình làm lưới phụ, vẽ nét đứt chồng lên lưới chính.
- `scene_manager` Quản lý scene: Cập nhật thuộc tính đã chọn của nhiều scene cùng lúc.
