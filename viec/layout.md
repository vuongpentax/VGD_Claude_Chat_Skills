# Làm file LayOut bằng Ruby
> Dùng khi: dựng, sửa, xuất trang LayOut, xuất PDF

## Có công cụ thì dùng công cụ trước
Khung chat có `layout_info` và `layout_edit` thì dùng hai công cụ đó cho file có sẵn: đọc trang, đổi kiểu kích thước, sửa hoặc dời nhãn, đổi scene và tỉ lệ khung, cập nhật hình theo model, xuất PDF. Chúng tự ghi ra bản mới _V2, _V3, file gốc giữ nguyên.
- Đọc trang bằng `layout_info` để lấy mã đối tượng rồi mới sửa. File vừa đổi thì đọc lại.
- Gom mọi chỗ sửa của một lần duyệt vào một lần gọi, để khỏi ra nhiều bản.
- Xuất PDF bằng `pdf` của `layout_edit`: nét viền đã được lo sẵn, khỏi viết mã.
Dàn trang mới, thêm trang, bảng, đường nét, hoặc bản khung chat cũ chưa có hai công cụ này: viết Ruby theo phần dưới.

## Trước khi làm
1. Khung hình trong LayOut đọc file .skp đang nằm trên đĩa, không thấy phần chưa lưu. Model có thay đổi chưa lưu thì nhờ người dùng nhắn "lưu lại", đừng tự lưu.
2. Người dùng phải đóng file .layout đó trong LayOut trước, không thì LayOut lưu đè mất phần vừa sửa. Nhắc trước khi sửa.
3. Không sửa thẳng file có sẵn: mở ra rồi save sang tên mới cạnh bên (tên_v2.layout). Kiểm xong mới báo tên file mới. Chỉ ghi đè khi người dùng nhắn rõ tên file.

## Quy tắc của API
- Toạ độ giấy là inch, gốc góc trên trái, Y đi xuống. 1 mm = 1 / 25.4.
- Tài liệu luôn còn ít nhất một trang, một layer. Đối tượng hoặc layer khoá: mở khoá, sửa, khoá lại.
- Chọn scene bằng viewport.scenes.index(tên), không tự đếm. FormattedText không nhận chữ rỗng.
- Đặt nhãn, kích thước đúng chỗ bằng viewport.model_to_paper_point(điểm 3D), không ước lượng.
- Thay chữ làm mất cỡ chữ và font: giữ style trước, gán lại sau.
- Tỉ lệ chỉ đặt được khi perspective = false; 1:50 là 1.0 / 50.
- Hướng nhìn: `view.view = Layout::SketchUpModel::TOP_VIEW` (FRONT_VIEW, ISO_VIEW). Khung bị người dùng chỉnh tay thì `camera_modified?`, `layers_modified?`, `style_modified?` là true; `reset_camera` đưa về đúng scene.
- Kích thước: `Layout::LinearDimension.new(điểm đầu, điểm cuối, khoảng cách)`. Bảng: `Layout::Table.new(Bounds2d, số hàng, số cột)`, `table[hàng, cột].data = FormattedText`; `size_to_fit` có từ 2027.
- Mẫu có sẵn: `Layout::Document.new(đường dẫn mẫu)`. Mở file cho người dùng xem: `Sketchup.send_to_layout(đường dẫn)`.
- Ruby làm trên tệp, không thấy cửa sổ LayOut đang mở. Căn bằng mắt, kéo nhãn, Draw Mode: chỉ người dùng theo layout_thao_tac.

## Dựng trang
```ruby
mm = 1 / 25.4
doc = Layout::Document.new
doc.page_info.width, doc.page_info.height = 420 * mm, 297 * mm
layer = doc.layers.first
page = doc.pages.first            # trang sau: doc.pages.add(tên)
view = Layout::SketchUpModel.new(Sketchup.active_model.path, Geom::Bounds2d.new(20 * mm, 20 * mm, 380 * mm, 230 * mm))
doc.add_entity(view, layer, page)
view.current_scene = view.scenes.index('TÊN SCENE') or raise 'Không có scene'
doc.add_entity(Layout::FormattedText.new('TÊN BẢN VẼ', Geom::Point2d.new(20 * mm, 270 * mm), Layout::FormattedText::ANCHOR_TYPE_TOP_LEFT), layer, page)
doc.save(đường dẫn mới)
```

## Xuất PDF nét
- Đặt page_info.output_resolution và image_output_resolution = Layout::PageInfo::RESOLUTION_HIGH.
- Mỗi khung hình (cả khung nằm trong group): render_mode = Layout::SketchUpModel::HYBRID_RENDER rồi gọi render. Thiếu render thì PDF mất nét viền.
- doc.export(tên mới .pdf, compress_images: false). start_page đếm từ 0; `page_range: "1,3-5"` có từ 2024. Xem nhanh thì xuất .png, dpi: 50. PNG có nền trong suốt, xem trên nền tối sẽ thấy đen.
- Hình trong PDF bị rỗ là đang ở Medium hoặc có nén ảnh.
- Hatch mặt cắt (SketchUp 2027) không ra khi xuất bằng Ruby: nhờ người dùng xuất từ cửa sổ LayOut.
- File vẫn hiện hình cũ: file .layout giữ bản model nhúng cũ, nhờ người dùng mở Document Setup > References > Update.

## Sửa tiếp file người dùng đã chỉnh tay
- Lấy file mới nhất trên đĩa làm gốc, không chạy lại từ đầu vì mất nhãn, mũi tên họ đã dời.
- Lưu thành phiên bản kế tiếp, xong so từng trang: chỉ chỗ định sửa mới được khác.
- Nhiều trang giống nhau: nhân đôi trang người dùng đã sửa rồi thay nội dung. Thay khung nhìn thì giữ khung cũ, vì nó giữ tag đã bật tắt riêng.
- Ẩn hoặc dời một chi tiết thì rà mọi nhãn chỉ vào nó. Chèn trang thì đánh lại số trang và các câu "xem hình n".
- Ghi chú người dùng để trên layer riêng: đọc hết, sửa xong thì ẩn layer, không xoá.

## Trình bày
- Ghi chú dùng Label, không dùng chữ rời. Mũi tên chỉ vào đối tượng, đường dẫn không cắt nhau, chữ không đè lên hình.
- Line scale mọi khung bằng nhau trong cả bộ.
- Người dùng duyệt trang rồi mới xuất PDF.

Làm xong: mở lại file bằng Layout::Document.open, đếm trang, kiểm scene từng khung, rồi báo tên file và nhắc người dùng mở xem. Các trang không được giao thì phải y nguyên.
