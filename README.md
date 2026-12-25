# Quy chuẩn cho VGD Claude Chat

Bot trong khung chat SketchUp đọc các tệp ở đây để dựng hình cho đúng. Sửa ở nhánh `main` là lần mở SketchUp sau bot theo bản mới, không phải cài lại plugin. Muốn lấy ngay thì bấm **Kiểm tra bản mới** trong khung chat, mục Quy chuẩn.

## Sửa cho đúng

1. `chung.md`: điều áp dụng cho mọi việc. Gửi kèm mọi tin nhắn nên giữ thật ngắn, tối đa 4.000 ký tự.
2. `viec/`: mỗi việc một tệp. Bot chỉ thấy tên và dòng "Dùng khi", cần mới mở ra đọc, nên viết dài hơn được.
3. `phien_ban.txt`: dòng đầu là số phiên bản, các dòng sau là vừa đổi cái chi. Người dùng thấy đúng mấy dòng này khi có bản mới.

Thêm việc mới thì tạo tệp trong `viec/`, tên chữ thường không dấu, nối bằng gạch dưới, ví dụ `tu_bep.md`. Đầu tệp viết như ri:

```
# Tủ bếp
> Dùng khi: dựng tủ bếp trên, tủ bếp dưới

Nội dung...
```

Dán được cả tệp SKILL.md có sẵn (có `description` ở đầu), nhưng chỉ lấy phần chữ.

## Giới hạn

1. Plugin chỉ tải `phien_ban.txt`, `chung.md` và các tệp `viec/*.md`. Tệp khác, thư mục con, ảnh, mã chạy đều bỏ qua.
2. Mỗi tệp tối đa 40.000 ký tự, tối đa 30 việc. Bản lỗi (thiếu `chung.md`, tệp hỏng chữ) thì plugin giữ bản cũ và báo.
3. Không nới được cấp độ quyền và luật về xoá, ghi đè, lưu model: phần đó nằm trong mã của plugin.
4. Quy tắc người dùng tự viết trong khung chat được ưu tiên hơn các tệp ở đây.

## Khi viết

- Số nào bắt buộc thì ghi "Bắt buộc", số nào chỉ gợi ý thì ghi "Gợi ý". Bot sẽ nói lại với người dùng khi dùng số gợi ý.
- Không ghi mật khẩu, khoá, tên khách, đường dẫn riêng.
- Mỗi ý một chỗ, đừng chép cùng một điều vào hai tệp.
