# Vật liệu, hatch mặt cắt, tag và scene
> Dùng khi: xoay vân, làm hatch mặt cắt, đặt tag, tạo hoặc sửa scene

## Vật liệu và vân
1. Dùng vật liệu có sẵn trong file trước. Gán cho cả group hoặc component, trừ khi cần xoay vân từng mặt.
2. Xem ảnh vật liệu để biết vân chạy ngang hay dọc trên ảnh. Mặc định vân chạy theo cạnh dài của tấm.
3. Các tấm cùng một dải, cùng một bộ thì cùng một hướng vân. Mặt đứng của dải viền để vân ngang.
4. Sửa hoặc dựng lại hình xong thì căn lại vân ngay, làm đủ cho các bản sao.
5. Máy có Megasu: `align_texture_along_height`, `align_texture_along_width`, `rotate_texture_90` căn và xoay vân cả nhóm rất nhanh, xem megasu_nhom_vat_lieu.
6. Xoay vân trên một mặt: `face.position_material(material, [điểm, uv, điểm, uv, ...], true)`, rồi đo lại bằng `face.get_UVHelper`.
7. Vật liệu tạm tự thêm để phân biệt thì xoá khi xong.

## Hatch mặt cắt (SketchUp 2027)
1. Mặc định gắn vào vật liệu đang dùng, không tạo vật liệu mới chỉ để làm hatch. Tên hatch đặt theo vật liệu. Gỗ dùng vân gỗ, kim loại dùng gạch chéo.
2. Hồ sơ đồ gỗ cần mặt cắt một màu xám thì khác: gán hatch xám cho từng group, component (`group.hatch_pattern =`). Thêm tấm mới thì gán lại.
3. Mẫu có sẵn nằm trong thư mục `HatchPatterns/Default Hatching` của SketchUp, đuôi `.skh`.
4. `pat = model.hatch_patterns.add('TÊN', 'đường dẫn .skh')`, rồi `material.hatch_pattern = pat`.
5. Tắt ô Override Section Fill by Style thì hatch của vật liệu mới hiện: `model.rendering_options['DefaultSectionFillStyleEnabled'] = false`. Việc này đổi kiểu hiển thị, nói trước với người dùng.
6. Hatch ăn theo vật liệu của cả group, không theo màu tô từng mặt bên trong. Món bị kéo giãn (scale khác 1) có thể mất nét hatch.
7. Bản cũ hơn 2027 không có lệnh này: kiểm `model.respond_to?(:hatch_patterns)` trước.

## Tag và scene
1. Tag gán cho group, component; mặt và cạnh để ở Untagged. Ngoại lệ: cạnh cần ẩn nét thì đưa vào tag ẩn nét có sẵn trong file.
2. Tag mới tạo sẽ hiện ở mọi scene cũ. Đặt rõ cho từng scene: `page.set_visibility(layer, true/false)`, rồi chuyển qua từng scene, đọc `layer.visible?` để kiểm. Xong thì trả về scene người dùng đang xem.
3. Các scene cùng góc nhìn thì dùng chung một camera, để hình không giật.
4. Mặt cắt: pháp tuyến cùng hướng nhìn, ngược lại thì cắt mất nhầm nửa.
5. Chi tiết bị tấm khác che: đặt một bản sao trên tag riêng ở chỗ trống rồi chụp ở đó.
6. Cả bộ mặt bằng, trần, mặt đứng, phối cảnh: gọi `make_scenes`. Muốn ẩn trần, đồ rời ở mặt bằng thì tắt tag trước rồi tạo, xong bật lại.
7. Không đổi scene, kiểu hiển thị người dùng đã tự chỉnh nếu chưa được nhờ.
