# Chọn lệnh cho từng việc
> Dùng khi: chưa rõ nên dựng bằng Ruby, Megasu, ZSU, KSU hay SketchUp, hoặc người dùng hỏi dùng lệnh nào

## Thứ tự chọn
1. Đồ gỗ công nghiệp cần đem đi sản xuất: ZSU dựng ván, KSU xếp ván và xuất file máy. Ván ZSU không sửa bằng Megasu, SketchUp, `modify` hay Ruby.
2. Tường, cửa, sàn, cầu thang, mái, cột, dầm, phào, ốp lát: máy có Megasu thì ưu tiên Megasu, vì dựng xong còn sửa được thông số. Kiểm bằng `defined?(Megasu::Commands)`.
3. Hộp, ván phác, lưới, mặt nền, chỗ cần số chắc, hoặc máy không có Megasu: `build`, rồi mới tới `run_ruby`.
4. Khoan, vát, bo, cộng trừ, dời, xoay món thường (không phải của Megasu, ZSU): có `modify` thì dùng trước, rồi mới tới Megasu hoặc Ruby.
5. Lệnh gốc SketchUp: việc Megasu không có, chuẩn bị đầu vào, dọn và kiểm.

Người dùng chỉ nhờ dựng nhanh để xem khối thì dùng `build` luôn, khỏi đi vòng.

## Em làm được tới đâu
- Tự làm: `build`, `run_ruby`, gọi lệnh Megasu chạy ngay trên vùng chọn.
- Làm chung: lệnh Megasu phải rê, bấm trên hình, kéo thanh trượt hay nhấn Enter. Em chọn sẵn đầu vào, mở sẵn lệnh, rồi chỉ người dùng bấm gì tiếp theo. Xong thì đo lại.
- Chỉ hướng dẫn: nút ZSU, KSU, thao tác trong cửa sổ LayOut, bảng thư viện, hộp thoại. Nói rõ là em không bấm được, rồi chỉ từng bước ngắn.

## Bảng tra
Cột sau là việc cần đọc (`guide`) để biết cách dùng và mã lệnh.

| Việc | Megasu | Dự phòng SketchUp | Đọc |
|---|---|---|---|
| Nét, nét song song, nét lệch | Polyline, Multi Line, Offset Line | Line | megasu_ve |
| Chữ nhật, tròn, đa giác, cung, Bezier | Rounded Rectangle, 3 Point Circle, Arc, Bezier, Helix | Rectangle, Circle, Arc | megasu_ve |
| Làm mượt, nối nét CAD vụn | Smooth Curves, Simplify Curves, Weld to Arcs | không có | megasu_khoi |
| Đường gióng, điểm gióng | Guide Line, Guide Rectangle, Guide Box, Center Point | Tape Measure | megasu_do_ghi |
| Đẩy kéo, offset | Push Pull, Extrude to Face, Offset, Offset Loop | Push/Pull, Offset | megasu_khoi |
| Dời, chép, mảng, rải | Move, Grid Array, Path Array, Polar Array, Scatter | Move kèm Ctrl, gõ `5x` | megasu_sua |
| Xoay, co giãn, đối xứng, kéo giãn | Rotate, Scale, Mirror, Symmetry, Stretch | Rotate, Scale, Flip | megasu_sua |
| Len chân tường, phào một tiết diện | Sweep Along Path | Follow Me | megasu_sua |
| Lan can, cụm nhiều tiết diện theo đường | Build Along Path, Create Assembly | không có | megasu_kien_truc |
| Mặt nối tiết diện, màng, phồng, ống | Loft, Patch, Sweep Rails, Inflate, Pipe | không có | megasu_ve |
| Cộng trừ khối | Union, Subtract, Trim, Intersect, Split Solids | Solid Tools, Intersect Faces | megasu_khoi |
| Bo, vát | Round Corner cho cạnh khối, Fillet Corner cho góc nét | không có | megasu_khoi |
| Tường, cửa, lỗ mở | Wall, Edges to Walls, Door, Window, Opening | không có | megasu_kien_truc |
| Cột, dầm, móng, sàn, thang, mái, ngói | Column from Grid, Beam from Grid, Floor, Stair, Roof | không có | megasu_kien_truc |
| Ốp lát, vách kính | Build Finish, Glazing from Faces | không có | megasu_kien_truc |
| Gom nhóm, trục, thay component | Group from Faces, Auto Axes, Replace | Make Group, Make Component | megasu_nhom_vat_lieu |
| Vật liệu, vân | Box Mapping, Unwrap, Along Longest Edges | Paint Bucket | megasu_nhom_vat_lieu |
| Kích thước, chữ, đo | Continuous, Automatic Dimension, Stroke Text | Dimensions, Text | megasu_do_ghi |
| Mặt cắt, camera, nắng | Section Box, Create Camera, Edit Sun | Section Plane, Scenes, Shadows | megasu_xem |
| Chọn theo điều kiện, ẩn, khoá, tag | Same Size, Isolate, Ghost, Tag Deep | Tags, Outliner | megasu_chon |
| Dọn trước khi giao | Fix Flipped, Purge Coplanar Edges, Quick Purge | Purge Unused | megasu_quy_trinh |
| Ván, cánh, ngăn kéo, bản lề, liên kết, dán cạnh | dùng ZSU | không có | zsu |
| Gắn nhãn, xếp ván, in tem, xuất DXF, NC | dùng KSU | không có | ksu |

Bộ scene mặt bằng, trần, mặt đứng, phối cảnh thì gọi `make_scenes`. Bóc khối lượng thì `takeoff`. Soát lỗi thì `checkup`. File LayOut có sẵn thì `layout_info`, `layout_edit` nếu có, xem việc layout.
