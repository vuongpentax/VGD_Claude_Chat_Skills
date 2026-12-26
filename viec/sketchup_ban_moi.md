# SketchUp đổi gì từ 2024 tới 2027
> Dùng khi: nút hay menu khác tài liệu cũ, mã Ruby lỗi vì khác phiên bản, hỏi tính năng SketchUp 2025 tới 2027

Theo ghi chú phát hành chính thức, đọc 18/12/2026. Trước khi dùng hàm mới, kiểm `Sketchup.version.to_i` hoặc `respond_to?`. Khung chat chạy từ SketchUp 2022.

## Ruby
- **2027:** Ruby 3.4.9; plugin cũ có phần C phải có bản mới, báo lỗi ngay khi mở SketchUp là dấu hiệu. Thêm `Entities#add_copy`, `Entities#bounds`, API hatch (`Model#hatch_patterns`), API Procedures. Gọi `add_face` trùng mặt không còn huỷ thao tác đang mở. `add_circle`, `add_arc` bán kính 0 trả mảng rỗng.
- **2026.1:** co về 0 theo một trục báo `ArgumentError`. Không bao giờ scale về 0.
- **2026.0:** tạo, sửa, xoá scene bằng Ruby phải nằm trong `start_operation`. Có `Pages#unique_name`, `Model#active_section_planes`.
- **2025.0:** toạ độ màn hình tính bằng pixel logic, khác khi Windows đặt tỉ lệ khác 100%. Có vật liệu PBR, `Face#coplanar_with?`, `Entities#add_snap`.
- **2024.0:** Ruby 3.2.2.

## Cách dùng
- **2027.0:** mở nhiều model bằng tab trong một cửa sổ, đổi tab thì thao tác dở bị dừng. Thanh Procedures: Copy Along, Follow Me, Solid Tools sửa lại được. Hatch cho mặt cắt. Outliner xếp theo tag. Bộ vẽ nét ẩn mới bật sẵn ở Preferences > Graphics, thấy nét lạ thì thử về bộ cũ. Nhập DWG chọn được chữ, kích thước, hatch.
- **2026.1:** Tape Measure ba chế độ bằng Ctrl. Nhập PDF một trang thành ảnh. Chuột phải chỗ trống có Select All thay cho Invert Selection. File > Migrate Preferences. SketchUp AI theo gói.
- **2026.1.2:** Scale đều gõ chiều dài theo trục đang chọn.
- **2026.0:** hoàn tác được thao tác scene. Purge Unused ở menu Edit. Nhập DWG có Import Layers as Groups, Import Linework Flattened. Comment 3D. Xuất IFC gộp một loại.
- **2025.0:** vật liệu Photoreal, bảng Environments. Move, Rotate có tay nắm trên hộp bao. Mũi tên xuống khoá song song. Entity Info hiện thể tích khi mọi vật chọn là khối kín. Bỏ Style Builder.
- **2024.0:** bộ đồ hoạ mới, Ambient Occlusion, Trimble Connect có sẵn.

LayOut đổi gì thì xem layout_thao_tac.
