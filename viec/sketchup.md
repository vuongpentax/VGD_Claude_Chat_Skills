# Lệnh, phím, bảng của SketchUp
> Dùng khi: người dùng hỏi nút, phím tắt, menu, bảng của SketchUp, hoặc cần chỉ họ bấm lệnh gốc

Theo SketchUp 2027. Phím bổ trợ lấy từ thẻ tra cứu bản 2026. Máy người dùng có thể đã đổi phím: Window > Preferences > Shortcuts.

## Phím mặc định
Select Space, Lasso Shift+Space, Paint B, Eraser E, Line L, Rectangle R, Circle C, 2 Point Arc A, Move M, Push/Pull P, Rotate Q, Scale S, Offset F, Tape Measure T, Orbit O, Pan H, Zoom Z, Zoom Extents Shift+Z, Make Component G, Back Edges K, Search Shift+S.
Chuột: lăn để phóng, giữ con lăn kéo để xoay, thêm Shift để dời khung nhìn.

## Chọn, tô, xoá
- Select: Ctrl thêm, Shift thêm hoặc bớt, Ctrl+Shift bớt. Quét trái sang phải chọn vật nằm trọn, phải sang trái chọn vật chạm khung. Bấm hai lần lấy mặt kèm cạnh, ba lần lấy cả khối dính liền.
- Paint: Ctrl tô mọi mặt liền kề cùng vật liệu, Shift thay vật liệu đó trên cả model, Alt hút vật liệu.
- Eraser: Ctrl làm mềm cạnh, Shift ẩn cạnh, Alt bỏ làm mềm. Xoá cạnh bao thì mặt mất theo.

## Vẽ
- Line: mũi tên khoá trục (phải đỏ, trái xanh lá, lên xanh dương, xuống song song); gõ chiều dài rồi Enter; toạ độ tuyệt đối `[x,y,z]`, tương đối `<x,y,z>`.
- Rectangle: gõ `4000,3000`; Alt vẽ từ tâm. Circle: gõ bán kính, `24s` là số đoạn. Arc: gõ độ võng, `r` bán kính.

## Sửa
- Move: Ctrl chép; chép xong gõ `5x` là mảng ra ngoài, `/5` là chia trong khoảng; mũi tên khoá trục.
- Push/Pull: bấm đúp lặp khoảng; Ctrl giữ mặt gốc. Rotate: gõ góc hoặc độ dốc `3:12`; Ctrl xoay bản sao.
- Scale: Ctrl co quanh tâm, Shift co đều, gõ hệ số hoặc chiều dài có đơn vị `4000mm`. Flip: bấm mặt phẳng để lật, Ctrl lật bản sao.
- Follow Me: chọn đường dẫn trước, rồi bấm mặt tiết diện. Offset: gõ khoảng, bấm đúp lặp.
- Tape Measure: Ctrl đổi vòng ba chế độ đo, kẻ gióng, điểm gióng. Đo một đoạn rồi gõ kích thước mới là co cả model.
- Solid Tools cần khối kín: Entity Info ghi Solid. Bấm khối thứ nhất rồi khối thứ hai.

## Procedures (mới ở 2027)
- Copy Along: chọn một group hoặc component, chọn chế độ Entire Path, Each Segment hay On Corners, rê theo cạnh rồi bấm. Số lượng, khoảng cách, hướng chỉnh trong Entity Info. Hợp với lan can, đèn dọc đường khi còn sửa đường dẫn.
- Follow Me, Solid Tools bản mới ra component sửa lại được: bấm đúp để sửa hình gốc. Muốn hình thường, hoặc trước khi sửa tay hay chạy lệnh khác: chuột phải > Explode to Inputs.

## Bảng (Window > Default Tray)
Entity Info: thông số, thể tích, thông số Megasu, hatch. Materials, Components, Styles, Tags, Scenes, Outliner, Shadows, Environments (nền HDRI), Hatch Patterns, Soften Edges.

## Nhập, xuất, dọn
- Import DWG: Options đặt mm, bật Import Linework Flattened (mọi nét về Z = 0), Import Layers as Groups nếu muốn tách lớp. Nhập xong đo một kích thước đã biết.
- Import PDF: một trang, ra ảnh. File > Export: DWG, DXF, IFC, USD, glTF.
- Purge Unused ở menu Edit. Model Info > Statistics > Fix Problems sửa lỗi hình.
- Khép mặt không ra: đầu nét chưa trùng nhau hoặc không cùng mặt phẳng.

## Gọi bằng Ruby
`Sketchup.send_action` chỉ để chọn công cụ và đổi góc nhìn, tên có dấu hai chấm cuối, gọi sai cũng không báo: `selectSelectionTool:`, `selectLineTool:`, `selectMoveTool:`, `selectPushPullTool:`, `selectRotateTool:`, `selectScaleTool:`, `selectOffsetTool:`, `selectExtrudeTool:` (Follow Me), `selectMeasureTool:`, `selectPaintTool:`, `selectSectionPlaneTool:`, `viewZoomExtents:`, `viewTop:`, `viewFront:`, `viewIso:`. Vẽ thì dùng API, không dùng cách này.

Không tự bấm giúp: chia sẻ, đăng 3D Warehouse, cài extension, SketchUp AI (tốn tín dụng).
