# Hồ sơ đồ gỗ
> Dùng khi: làm bản vẽ từng món đồ gỗ (HSDG, shop drawing) từ model sang LayOut

Đọc thêm do_go cho cấu tạo, vat_lieu_scene cho hatch, layout cho cách chạy.

## Thứ tự, để khỏi làm lại
1. Soát cấu tạo và chốt với người dùng trước khi ghi kích thước lên trang.
2. Làm xong hết scene rồi mới nhờ người dùng lưu model một lần.
3. Dựng trang, gửi xem, sửa theo góp ý. Góp ý ở một chỗ thì rà lỗi cùng loại ở mọi trang.
4. Xem lại mặt bằng tổng: ảnh, chấm, mã món.
5. PDF làm sau cùng, khi đã duyệt.

## Bảy hình của một món
Mặt đứng, ba mặt cắt A-A, B-B, C-C, mặt bằng, hai phối cảnh.
1. Mặt đứng, mặt bằng, mặt cắt chiếu song song.
2. Phối cảnh bỏ cánh nhìn từ phía ngược với phối cảnh chính, để thấy bên kia.
3. Đồ rời (nệm, gối) ẩn ở mặt cắt A-A, C-C và phối cảnh bỏ cánh; hiện ở các hình còn lại.
4. Chọn chỗ cắt sao cho ký hiệu cắt không đè chữ kích thước.
5. Mặt cắt một màu xám bằng hatch gán cho từng group. Bản xuất bằng Ruby không có hatch: trang có hatch thì nhờ người dùng xuất từ cửa sổ LayOut.
6. Mối ghép giữa các tấm hiện thành nét thừa trên mặt đứng thì đưa các cạnh đó vào tag ẩn nét có sẵn.

## Trên trang
1. Lấy kiểu chữ, kích thước, ký hiệu cắt từ trang đã duyệt (`style`), chỉ rõ nhãn mẫu, đừng lấy nhãn đầu tiên trong file.
2. Kích thước: tắt `auto_scale`, đặt `scale` theo tỉ lệ hình. Điểm đo lấy bằng `model_to_paper_point`.
3. Tổng chuỗi kích thước bằng kích thước tổng và khớp model.
4. Thay ảnh mặt bằng: cùng scene, cùng camera, cùng khung cũ. Lệch thì sửa ảnh, không dời nhãn.

## Soát trước khi báo xong
Đúng file, đúng món; đợt đều, hậu kín, tấm không chồng; đủ bảy hình; chữ không đè; các trang khác y nguyên; mặt bằng tổng đúng mã món; nói rõ hình nào có hatch cần xuất tay.
