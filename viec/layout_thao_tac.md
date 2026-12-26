# Chỉ người dùng thao tác trong LayOut
> Dùng khi: người dùng hỏi cách bấm trong cửa sổ LayOut, phím tắt, viewport, kích thước, layer, xuất, in

Em không bấm được trong cửa sổ LayOut và không thấy trang đang mở. Dựng, sửa, xuất hàng loạt thì đọc layout để làm bằng Ruby; còn lại chỉ người dùng từng bước ngắn. Theo LayOut 2027, tên nút để tiếng Anh.

## Phím mặc định
Select Space, Erase E, Move M, Rotate Q, Scale S, Style B, Line L, 2 Point Arc A, Rectangle R, Circle C, Offset F, Text T, Linear Dimension D, Fillet Shift+F, Chamfer Shift+C, Trim Shift+T, Extend Shift+E, Pan H, Zoom Window Z, Zoom to Page P, Zoom Selection Alt+Z, Draft Mode V, Duplicate Ctrl+D, Find and Replace Ctrl+F, đưa lên trước +, đưa ra sau -.
Label, Angular Dimension, Split, Join, Add Page không có phím: bấm ở menu Tools hoặc Pages.

## Viewport
1. Chèn: đúng trang, File > Insert, chọn .skp. Hoặc File > Send to LayOut trong SketchUp.
2. Chọn viewport, mở bảng SketchUp Model: chọn Scene, tỉ lệ, kiểu render. Vector nét sắc nhưng có thể mất texture; Raster giống màn hình; Hybrid là cả hai.
3. Model nặng thì tắt Auto, chỉnh xong mới bấm Render.
4. Đừng bấm đúp vào viewport nếu không định đổi góc nhìn: nó làm lệch camera khỏi scene. Lỡ rồi thì chọn lại scene.
5. Sửa model: lưu trong SketchUp, rồi Document Setup > References > Update. Chữ đỏ là file nguồn đã cũ hoặc mất, bấm Relink.

## Kích thước, nhãn
1. Linear Dimension: bấm điểm đầu, điểm cuối, kéo ra rồi bấm. Bấm đúp đầu mút kích thước kề bên để đo nối tiếp. Bấm đúng điểm trên hình, mép khung viewport không bắt được.
2. Bảng Dimension Style: Decimal, mm, 0 số lẻ; Auto Scale hoặc chọn tay. Sửa chữ thì giữ phần `< >` để số còn tự cập nhật.
3. Angular Dimension: bấm cạnh thứ nhất rồi về phía đỉnh, cạnh thứ hai rồi về phía đỉnh, rê ra và bấm đặt.
4. Label gắn vào model đọc được tên, diện tích.

## Vẽ, dời bằng số
- Gõ số rồi Enter, luôn ghi `mm`. Rectangle: `100mm,50mm`. Vị trí tuyệt đối `[x,y]` tính từ góc trên trái trang.
- Move: Ctrl để chép. Style (B): giữ Alt hút mẫu rồi đổ sang vật khác.
- Quét trái sang phải chọn vật nằm trọn, phải sang trái chọn vật chạm khung.

## Layer, trang
- Bút chì đỏ là layer đang vẽ. Ổ khoá áp cho mọi trang; con mắt chỉ áp cho trang đang mở. Biểu tượng nhiều trang là layer dùng chung, để khung tên, logo.
- Đưa vật sang layer khác: chuột phải > Move to Layer.
- Khung tên: layer dùng chung, khoá. Viewport: layer riêng, khoá khi viết ghi chú.
- Bảng Pages: thêm, nhân đôi, đổi tên, dời; chọn nhiều trang, chuột phải > Export hoặc Print.

## Vẽ theo tỉ lệ (2027)
Bảng Scaled Drawing > Enter Draw Mode, vẽ 1:1, Exit Draw Mode là thành nhóm có tỉ lệ. Chọn viewport trước thì lấy tỉ lệ của viewport.

## Xuất
1. Tắt Draft Mode khi soát nét. Document Setup: Rendering đặt Output Resolution là High, Paper kiểm lề và nền.
2. File > Export ra PDF, ảnh, DWG, DXF. Trang có hatch mặt cắt của SketchUp 2027 phải xuất ở đây, xuất bằng Ruby thì mất hatch.
3. Hộp Export nhớ thư mục lần trước, có thể là công trình khác: xem lại đường dẫn, đừng ghi đè. PDF hiện 0 byte trong lúc xuất, chờ xong mới mở.

## Mới theo bản
- **2027:** nhiều file bằng tab; Draw Mode; bảng Image Adjustments chỉnh độ mờ, sáng, màu của viewport.
- **2026:** Trim, Extend, Fillet, Chamfer.
- **2025:** Z, P; Move, Rotate, Scale kiểu SketchUp; Export một dãy trang; Ambient Occlusion, Environment trong viewport.
- **2024:** Draft Mode; kích thước không bắt vào mép viewport; file không gắn năm.

Đường mở Document Setup có máy ở File, có máy ở Window.
