# Dựng nhà ở, nhà xưởng
> Dùng khi: dựng tầng, cột, dầm, tường, cửa, sàn, cầu thang, WC, phòng, mái

Số dưới đây có hai loại. **Bắt buộc**: làm đúng, trừ khi lần giao việc nói khác. **Gợi ý**: chỉ dùng khi chưa có yêu cầu, và nói ra để người dùng duyệt. Đơn vị mm.

## Luôn hỏi, không tự lấy số
1. Cao từng tầng của MỖI công trình.
2. Loại nhà, số tầng, kích thước lô.
3. Mái dốc (độ dốc, vươn mái), sân vườn, móng, trần, tường cũ và phần phá dỡ: chưa có quy chuẩn.

## Thứ tự
1. Viết phương án ngắn (lưới cột, tường bao, phòng, cửa, cao độ), chờ đồng ý.
2. Dựng từ tầng dưới lên. Mỗi tầng: lưới, cột, dầm, tường bao, tường ngăn, sàn và sàn hạ, cửa, cầu thang, thiết bị WC, nội thất. Mái sau cùng.
3. Kiểm sau mỗi nhóm việc, đừng dồn tới cuối.

## Tầng, sàn
1. Bắt buộc: ±0.000 là mặt sàn hoàn thiện FL1, rồi FL2, FL3. Sân là GROUND FLOOR, thấp hơn 450.
2. Bắt buộc: sàn dày 120. Mặt trên dầm trùng đáy sàn.
3. Bắt buộc: WC, ban công, lô gia, hiên, sân phơi hạ 50 so với sàn tầng. Dựng sàn riêng cho chỗ hạ và khoét sàn chính tương ứng.

## Cột, dầm
1. Bắt buộc: lưới đều, ít loại nhịp; cột thẳng hàng từ móng tới mái; cột nằm trong tường hoặc góc phòng, không giữa lối đi, chỗ đỗ xe hay giữa cửa.
2. Bắt buộc: dựng dầm luôn khi dựng mô hình, theo lưới cột.
3. Gợi ý: nhà ở nhịp 3300 tới 5000, cột 220 x 220, dầm 220 x 300.

## Tường
1. Gợi ý: tường bao 220, tường ngăn 110, tường WC 110, tường cạnh thang và chịu lực 220.
2. Bắt buộc: tường bao lấy theo mặt ngoài, dày vào trong; tường ngăn lấy theo tim.
3. Bắt buộc: tường, cột, dầm, sàn để trắng. Mặt người dùng đã tô thì giữ.

## Cửa
1. Bắt buộc: cửa phòng mở vào phòng, cửa WC mở vào WC; bản lề phía tường gần, mở 90 độ thì cánh áp sát tường. Gợi ý: cửa chính mở vào nhà.
2. Bắt buộc: cửa chính rộng từ 2400, 2 cánh; cửa phòng 900 x 2200; cửa WC 800 x 2200; cửa sổ rộng 1200 tới 1600; cửa đi 1 cánh rộng nhất 1200.
3. Gợi ý: bậu cửa sổ cao 900; cửa sổ WC 600 x 600, bậu cao 1600.
4. Bắt buộc: mép ô cửa cách tường vuông góc gần nhất 100, cách mép cột từ 100. Cửa nằm trong một tường, không trùm qua chỗ giao tường.

## Cầu thang
1. Bắt buộc: chiều cao bậc = cao tầng chia cho (số mặt bậc + 1), khoảng 170, nhận 150 tới 190. Số bậc lẻ, tốt nhất 4n + 1 (17, 21, 25).
2. Bắt buộc: thang bê tông có bản dày 150, dầm chiếu tới 220 x 450. Khoét sàn tầng trên chỗ thang.

## WC, phòng
1. Bắt buộc: WC dọc cơ bản 1400 x 2700, cửa ở đầu ngắn. Từ cửa vô dọc một tường dài: lavabo 800, bệ xí 900, khu tắm khoảng 1000. Vách kính chừa lối vô 600 (ít nhất 550). Thiết bị sát mặt trong tường, không ăn vào tường.
2. Bắt buộc: phòng ngủ cơ bản 3000 x 4000; giường 1600 x 2000 và hai tab 500 x 500; bàn phấn 800 x 500; tủ áo sâu 600, dài 2000 hoặc hết tường.
3. Gợi ý: mỗi phòng một group, có sàn bên trong, tên theo mẫu Loại_Tầng_Số (WC_FL2_01). Nhờ vậy `takeoff` và `make_scenes` chia được theo phòng.

## Mái
Bắt buộc: mái bằng dốc 2%.

## Nhà xưởng (gợi ý hết)
1. Bước cột 6000, nhịp 18000 tới 24000, cột tạm 400 x 600, đỉnh cột cao 7000 tới 9000.
2. Tường gạch 220 cao 1200 tới 2000, phía trên tôn. Mái tôn dốc 10 tới 15%. Nền bê tông dày 200.
3. Cửa xe 4000 x 4500. Cửa thoát hiểm 1200, mở ra ngoài, cách nhau không quá 50 m.

## Kiểm mỗi tầng
Cột thẳng hàng và đủ số; tường khép góc; cửa đúng chiều mở, không đụng cột; sàn đúng cao độ; mỗi cấu kiện đúng tag tầng. Dùng `checkup` để soát đụng nhau và cao độ.

Đây là quy chuẩn dựng mô hình, không thay cho tính toán kết cấu hay quy chuẩn phòng cháy.
