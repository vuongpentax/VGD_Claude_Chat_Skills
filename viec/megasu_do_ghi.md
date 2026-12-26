# Megasu: đo, đường gióng, kích thước, chữ
> Dùng khi: cần mã lệnh hoặc cách bấm lệnh đo, đường dựng, ghi kích thước, chữ của Megasu

Đọc megasu trước để biết cách gọi. Ngoặc vuông là thứ phải chọn trước. Đo để kiểm thì dùng `measure`. Kích thước, chữ là việc lập hồ sơ, không làm lúc dựng hình khi chưa được nhờ.

## Cách bấm đáng nhớ
- Guide Line (mã cũ `guide_2_point`) vẽ đường gióng qua hai điểm, dùng làm lưới trục. Guide Rectangle, Guide Box chưa biết mã. Cần số chắc thì `entities.add_cline` bằng `run_ruby`.
- Cross Point (mã cũ `intersection_point`) đặt điểm ở chỗ các cạnh cắt nhau, kể cả khi kéo dài.
- Center Point gộp tâm khung bao, tâm cung, tâm mặt.
- Live Measure đo vật dưới con trỏ. Measure Clearance đo thông thuỷ, giữ Ctrl ghim nhiều ô cửa.
- Automatic Dimension có chế độ ghi khe hở giữa các vật.
- Stroke Text là chữ chỉ có cạnh, xem cách làm ở việc megasu.
- Xoá mọi kích thước, mọi chữ, mọi đường gióng: chỉ khi người dùng nhờ, để họ bấm.

## Mã lệnh tab Annotate
- `guide_2_point` Đường dựng 2 điểm (nay là Guide Line): Vẽ đường dựng hữu hạn giữa 2 điểm bấm với kiểu nét đứt đã chọn.
- `intersection_point` Điểm giao (nay là Cross Point): Đặt điểm dựng tại chỗ cạnh đã chọn cắt nhau hay gặp nhau khi kéo dài, và tại chỗ cạnh xuyên mặt.
- `vertex_points` Điểm tại đỉnh: Đặt điểm dựng tại mọi đỉnh của cạnh, mặt và vật lồng đã chọn, đỉnh trùng chỉ đặt một điểm.
- `origin_point` Điểm gốc tọa độ: Đặt một điểm dựng tại gốc tọa độ của từng group hoặc component đã chọn.
- `offset_point` Điểm lệch: Đặt điểm dựng cách điểm tham chiếu theo khoảng dọc và khoảng vuông góc đã gõ.
- `divide_with_points` Chia bằng điểm: Chia cạnh bằng điểm dựng mà không tách cạnh, theo số đoạn hoặc theo bước.
- `edges_to_guides` Cạnh thành đường dựng (nay là Convert): Đổi cạnh đã chọn thành đường dựng, có thể giữ cạnh và thêm điểm dựng tại đỉnh.
- `guides_to_edges` Đường dựng thành cạnh (nay là Convert): Đổi đường dựng đã chọn thành cạnh và nối điểm dựng đã chọn thành polyline.
- `face_normal_guide` Đường pháp tuyến mặt: Đặt một điểm dựng và một đường dựng pháp tuyến tại trọng tâm thật của từng mặt đã chọn.
- `box_center_point` Điểm tâm khung bao (nay là Center Point): Đặt một điểm dựng tại tâm khung bao của từng vật đã chọn.
- `arc_center_point` Điểm tâm cung (nay là Center Point): Đặt điểm dựng tại tâm cung và đường tròn đã chọn, kể cả cung đã phá, và báo bán kính.
- `face_center_point` Điểm tâm mặt (nay là Center Point): Đặt điểm dựng tại trọng tâm diện tích của từng mặt đã chọn.
- `quick_measure` Đo nhanh (nay là Live Measure): Đo kích thước, cung, khe hở, bước mảng và ô cửa của vật dưới con trỏ mà không cần chọn.
- `measure_length` Đo chiều dài: Đo tổng chiều dài qua các điểm bấm, kèm chiều dài 3D, chiều dài trên mặt bằng.
- `live_measure` Đo trực tiếp: Đo thứ dưới con trỏ: kích thước, chiều dài cạnh, bán kính cung, diện tích.
- `angle_3_point` Góc 3 điểm: Đo góc bằng ba cú bấm: một điểm trên cạnh thứ nhất, đỉnh góc, rồi một điểm trên cạnh thứ hai.
- `area_by_points` Diện tích theo điểm: Đo diện tích đa giác bấm từng điểm, hiện trực tiếp trên khung nhìn.
- `automatic_dimension` [vật] Kích thước tự động: Ghi kích thước cho vùng chọn về phía con trỏ, kiểu chuỗi, theo chuẩn hoặc so le, kèm hàng tổng.
- `overall_dimension` [group] Kích thước tổng: Ghi kích thước rộng, sâu, cao cho từng group hay component đã chọn.
- `measure_clearance` Đo thông thủy: Đo thông thủy từ mặt dưới con trỏ tới mặt đối diện gần nhất, bấm để ghim thành kích thước.
- `continuous_dimension` Kích thước chuỗi: Ghi chuỗi kích thước liên tiếp qua các điểm bấm.
- `baseline_dimension` Kích thước theo chuẩn: Ghi kích thước xếp chồng cùng bắt đầu từ một điểm chuẩn, bước hàng đều.
- `angular_dimension` Kích thước góc: Ghi kích thước góc có cung, đường gióng và chữ số độ từ một đỉnh và 2 điểm hoặc 2 cạnh.
- `orient_dimensions` Xoay kích thước: Lật kích thước thẳng sang phía kia đường đo, hay xoay 90 độ quanh đường đo.
- `distribute_dimensions` [2 vật] Dàn đều: Dàn đều hàng kích thước song song đã chọn theo bước đã gõ.
- `stroke_text` Chữ nét đơn: Tạo chữ nét đơn dạng group, có khung, căn lề và chữ tự động lấy từ tên.
- `match_text` Khớp chữ: Chép kiểu của một chữ sang chữ khác, nội dung giữ nguyên.
- `readable_text` Chữ dễ đọc: Xoay chữ nét đơn và chữ 3D đang đọc ngược hoặc lộn đầu so với góc nhìn hiện tại.
- `delete_guide` [vật] Xóa đường dựng: Xóa đường dựng và điểm dựng trong vùng chọn.
- `delete_dimension` [vật] Xóa kích thước: Xóa kích thước và kích thước góc trong vùng chọn.
- `delete_text` [vật] Xóa chữ: Xóa chữ và chữ nét đơn trong vùng chọn, kể cả ở mọi cấp bên trong group và component đang chọn.
