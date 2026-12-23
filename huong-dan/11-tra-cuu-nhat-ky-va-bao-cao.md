# Chương 11. Tra cứu: nhật ký và báo cáo

Tab **Tra cứu** gom mọi thứ để xem lại: các nhật ký (ai làm gì, lúc nào) và các báo cáo (thu được bao nhiêu, bán được gì, kho còn gì). Chương này giải thích từng nhật ký, từng báo cáo, và cách dùng chúng để đối soát tiền cuối ca.

## 11.1 Trang Tra cứu

Cột bên trái của trang Tra cứu có hai khối:

<table>
<tr><th>Khối</th><th>Mục</th><th>Ai mở được</th></tr>
<tr><td><b>Nhật ký</b></td><td>Giao dịch · Hệ thống · Dòng thời gian · Website · Chặn · Máy chủ</td><td>Mọi người trực; riêng <b>Máy chủ</b> chỉ Người Quản Lý.</td></tr>
<tr><td><b>Báo cáo</b></td><td>Doanh thu · Sử dụng máy · Tặng · Hội viên · Công nợ · Kho</td><td>Theo quyền báo cáo của từng người (mục 11.5). Nhóm Công nợ luôn mở được.</td></tr>
</table>

Quầy nhớ mục bạn mở lần trước và mở lại mục đó. Nếu bạn rời một nhóm báo cáo rồi quay lại khi trang Tra cứu vẫn đang mở, bộ lọc và cách xem của nhóm đó vẫn giữ nguyên.

Các nhật ký có chung cách dùng:

- Ô **Từ**, **Đến** (ngày) mặc định hôm nay; đổi ngày là danh sách tự tải lại.
- Chọn trường cần tìm (vd Người dùng, Nhân viên) rồi gõ từ khóa; danh sách tự lọc theo chữ bạn gõ.
- **Làm mới**: tải lại để thấy dòng mới phát sinh (trang không tự cập nhật).
- Dòng mới nhất nằm trên cùng. Danh sách dài chia trang, chuyển trang ở chân bảng.
- Bấm tiêu đề cột để sắp theo cột đó; bấm lần hai để sắp giảm dần, lần ba để về thứ tự mặc định. Ở nhật ký chia trang, quầy sắp lại cả danh sách rồi đưa về trang 1.

## 11.2 Nhật ký giao dịch

Tra cứu › Nhật ký › **Giao dịch**. Đây là sổ tiền của quán: mỗi khoản tiền đi vào hay đi ra là một dòng — tính tiền giờ, phí dịch vụ, nạp tiền, nhập tiền âm, tặng tiền, khuyến mãi, cho mượn, trả nợ, chuyển tiền giữa hai hội viên (hai dòng: một dòng trừ, một dòng cộng), bán thẻ nạp tiền, bán Thẻ Combo… Số tiền có dấu: số âm là tiền trừ hay tiền quán trả lại khách. Mọi báo cáo tiền đều lấy số từ sổ này.

<p align="center"><img src="anh/h11-01.png" alt="Nhật ký giao dịch"><br><sub>Hình 11.1 Nhật ký giao dịch</sub></p>

### Các cột

<table>
<tr><th>Cột</th><th>Nghĩa</th></tr>
<tr><td>Người dùng</td><td>Tên đăng nhập của hội viên; khách vãng lai ghi tên máy. Dòng bán thẻ nạp tiền ghi tên nhân viên bán.</td></tr>
<tr><td>Ngày yêu cầu, Giờ yêu cầu</td><td>Lúc khoản tiền phát sinh (vd lúc khách đăng nhập, lúc gọi món).</td></tr>
<tr><td>Ngày thanh toán, Giờ thanh toán</td><td>Lúc thu tiền. Dòng chưa thu để trống.</td></tr>
<tr><td>Số tiền</td><td>Số tiền của dòng, có dấu.</td></tr>
<tr><td>Thời gian thanh toán</td><td>Thời lượng giờ:phút của dòng tiền giờ (vd 01:15); giờ bớt đi có dấu trừ (-00:30). Dòng nạp tiền, phí dịch vụ là 00:00.</td></tr>
<tr><td>Hình thức</td><td>Tiền mặt hay Chuyển khoản của lần thu. Dòng không đổi tiền tay (tặng, mượn, cấn trừ, chuyển tiền giữa hội viên, khách nạp thẻ cào) để trống.</td></tr>
<tr><td>Tài khoản nhận</td><td>Chỉ có ở dòng Chuyển khoản: tài khoản ngân hàng in trên mã QR đã hiện cho khách lúc thu, ghi tên ngân hàng và bốn số cuối (vd "Vietcombank …6789"). Ghi "Không rõ" khi lần thu không có mã QR: lần thu từ trước khi phần mềm lưu tài khoản, lúc quán đang đặt Không nhận chuyển khoản, hoặc khoản trả lại mà người thu chọn Không rõ.</td></tr>
<tr><td>Nhân viên</td><td>Người thu (dòng chưa thu: người tạo dòng). Người Quản Lý ghi "TÊN (Admin)", vd "ADMIN (Admin)".</td></tr>
<tr><td>Ghi chú</td><td>Câu do phần mềm ghi, kèm ghi chú của người nhập đặt trong ngoặc. Vd "Quản lý ADMIN tặng tiền: 5,000 đồng. (test mien phi)".</td></tr>
</table>

Dòng **tô đỏ** là khoản chưa thu: phí dịch vụ đã giao món nhưng chưa thu tiền (cả của hội viên), và phí chuyển từ máy khác ("…chuyển từ &lt;máy&gt;"). Thu xong thì dòng hết đỏ.

> [!NOTE]
> **Lọc theo ngày nào?**
>
> Từ, Đến lọc theo ngày thanh toán; dòng chưa thu lọc theo ngày tạo. Phiên khách vãng lai trả sau đang chạy chưa có dòng ở đây (xem ở tab Máy trạm); hội viên chơi máy cũng không sinh dòng (tiền giờ trừ dần vào tài khoản, xem ở báo cáo Sử dụng máy › Theo hội viên).

### Lọc và tìm

- **Từ**, **Đến**: khoảng ngày.
- **Hình thức**: Tất cả · Tiền mặt · Chuyển khoản (mọi tài khoản), dưới Chuyển khoản là từng tài khoản nhận và "Không rõ tài khoản". Chọn một tài khoản để đối chiếu với sao kê của đúng tài khoản đó. Chọn Tất cả thì có cả các dòng chưa thu; chọn mục khác thì chỉ còn các dòng đã thu bằng đúng hình thức hay tài khoản đó.
- Ô tìm theo **Người dùng** hoặc **Nhân viên**, rồi gõ từ khóa.

Danh sách tài khoản trong ô Hình thức gồm các tài khoản đang cài ở Cài đặt › Tính tiền › Chuyển khoản (mục [4.7](04-thiet-lap-ban-dau-lam-mot-lan.md#47-nhận-chuyển-khoản)) và mọi tài khoản đã từng nhận tiền, kể cả tài khoản đã gỡ khỏi Cài đặt. Hai tài khoản cùng ngân hàng, cùng bốn số cuối bị gộp chung một mục vì trên màn hình không phân biệt được. Nếu quán có hai tài khoản như vậy, nên đổi sang dùng một tài khoản có bốn số cuối khác.

### Ai thấy dòng nào

Người Quản Lý thấy hết. Nhân viên có quyền **Xem toàn bộ nhật ký giao dịch** cũng thấy hết. Nhân viên không có quyền này chỉ thấy các dòng do chính mình thu (cột Nhân viên là tên mình) và mọi dòng chưa thu (để thu hộ được). Dòng người khác tạo mà mình thu thì thấy; dòng mình tạo mà người khác thu thì không.

### Menu chuột phải trên một dòng

<table>
<tr><th>Mục</th><th>Việc</th></tr>
<tr><td>Chi tiết</td><td>Hộp <b>Chi tiết dịch vụ phí</b>: các món của dòng (Tên dịch vụ, Ngày gọi, Giờ gọi, Số lượng, Tổng tiền). Chỉ dùng được trên dòng có món.</td></tr>
<tr><td>Nhật ký chuyển phí</td><td>Dòng phí chuyển từ máy khác: các lần chuyển (Từ, Đến, Ngày, Giờ).</td></tr>
<tr><td>Nhật ký sử dụng</td><td>Dòng tiền giờ của một phiên: các đoạn của phiên (Tên máy, Bắt đầu, Kết thúc, Thời gian, Thời gian phí, Ghi chú), dưới cùng "Số tiền theo thời gian sử dụng" và "Số tiền thực thu". Phiên có đổi máy hay chuyển nhóm thì mỗi đoạn một dòng; số phút, số tiền các dòng cộng lại bằng của cả phiên.</td></tr>
<tr><td>Sửa hình thức</td><td>Chỉ Người Quản Lý thấy mục này. Xem dưới.</td></tr>
<tr><td>Sao chép</td><td>Chép dòng vào bộ nhớ tạm, các cột cách nhau bằng phím Tab (dán vào Excel thành từng ô).</td></tr>
<tr><td>In hóa đơn</td><td>In ngay một hóa đơn của dòng ra máy in đã chọn cho Hóa đơn tính tiền (chưa chọn thì máy in mặc định của Windows); quầy không hỏi lại, không cho xem trước.</td></tr>
<tr><td>Xem mẫu tin gần nhất</td><td>Quầy hỏi <b>Số mẫu tin cần xem</b> (mặc định 100, tối đa 500); bấm <b>Đồng ý</b> sẽ hiện các dòng mới nhất, bất kể ô Từ, Đến.</td></tr>
<tr><td>Làm mới</td><td>Tải lại danh sách.</td></tr>
</table>

### Sửa hình thức thu

Thu ngân chọn nhầm Tiền mặt thay vì Chuyển khoản (hay nhầm tài khoản nhận) thì số két và số chuyển khoản trên báo cáo sẽ lệch. Người Quản Lý sửa như sau:

1. Tìm dòng bị nhầm ở Nhật ký giao dịch, bấm chuột phải › **Sửa hình thức**.
2. Hộp **Sửa hình thức** ghi số tiền; nếu lần thu đó gồm nhiều dòng (vd Tính tiền một máy có cả tiền giờ và phí dịch vụ), hộp ghi "Lần thu: 2 dòng, 35.000 VNĐ" — khi đó bạn sửa cho cả lần thu.
3. Chọn **Hình thức**; nếu là Chuyển khoản thì chọn **Tài khoản** (tài khoản đang cài, tài khoản đã có trong kỳ đang xem, tài khoản đang ghi trên dòng, hay Không rõ). Có thể chỉ sửa tài khoản mà không đổi hình thức.
4. Bấm **Cập nhật**.

Sửa hình thức không đổi số tiền, số dư, thời điểm hay người thu; chỉ đổi Tiền mặt/Chuyển khoản và tài khoản nhận. Mỗi lần sửa ghi một dòng ở Nhật ký máy chủ (ai sửa, dòng nào, từ gì thành gì). Dòng không có hình thức (tặng, mượn, cấn trừ…) thì mục này mờ.

<p align="center"><img src="anh/h11-02.png" alt="Sửa hình thức thu"><br><sub>Hình 11.2 Sửa hình thức thu</sub></p>

> [!IMPORTANT]
> **Sửa hình thức làm đổi số của ca đã đếm**
>
> Sửa một lần thu thuộc ca đã đếm két xong thì số Tiền mặt, Chuyển khoản của ca đó trên báo cáo cũng đổi theo. Khi số xem lại khác số đã đếm, xem Nhật ký máy chủ (Tình trạng "Sửa hình thức thu") để biết ai đã sửa gì.

### Xem công nợ

Nút **Xem tất cả công nợ** ở góc phải mở thẳng Tra cứu › Báo cáo › Công nợ ở cách xem Khoản chưa thu (mục [11.10](#1110-công-nợ)); đây là nơi thu các khoản còn nợ.

## 11.3 Nhật ký hệ thống, dòng thời gian, website, chặn, máy chủ

### Nhật ký hệ thống

Tra cứu › Nhật ký › **Hệ thống**. Mỗi lần một máy đổi tình trạng, nhật ký ghi một dòng. Nhờ đó bạn biết máy nào có người dùng lúc nào, bao lâu, ai dùng và vì sao phiên kết thúc.

<table>
<tr><th>Cột</th><th>Nghĩa</th></tr>
<tr><td>Máy, Người dùng</td><td>Tên máy và người dùng của phiên, ghi giống cột Tên người dùng của lưới máy: hội viên, khách Thẻ Combo, nhân viên là tên đăng nhập; máy đăng nhập quyền ADMIN hay người quản lý máy trạm là tên tài khoản người quản lý máy trạm; khách vãng lai là tên máy. Dòng Cảnh báo, Mất kết nối xảy ra lúc máy đang có phiên cũng ghi người dùng của phiên đó. Dòng Sẵn sàng, dòng Cảnh báo và dòng Mất kết nối của máy trống thì để trống. Hội viên đổi tên đăng nhập thì các dòng cũ cũng hiện tên mới.</td></tr>
<tr><td>Ngày, Thời gian</td><td>Lúc máy vào tình trạng này.</td></tr>
<tr><td>Tình trạng</td><td>Đang sử dụng (một dòng cho cả phiên) · Sẵn sàng · Cảnh báo (máy có phiên mà mất liên lạc, hoặc máy Không phản hồi) · Mất kết nối. Chữ và màu như cột Tình trạng của lưới máy.</td></tr>
<tr><td>Đã dùng</td><td>Thời gian ở tình trạng đó; dòng phiên đang chạy cập nhật mỗi phút.</td></tr>
<tr><td>Ghi chú</td><td>Lý do chuyển sang tình trạng này: "Đăng nhập", "Tính tiền", "Thanh toán", "Đăng xuất", "Hết giờ!", "Khóa máy trạm", "Ngưng sử dụng", "Đổi máy", "Chuyển tiền", "Mất liên lạc", "Máy tắt", "Không phản hồi", "Máy trạm khởi động lại", "Kết nối lại", "Xóa hội viên".</td></tr>
</table>

Ô tìm nhận tên người dùng hoặc tên máy. Khi đổi máy, dòng ở máy cũ đóng lại và một dòng mới mở ở máy mới, đếm tiếp số phút của phiên. Máy chủ tắt rồi bật lại không làm mất hay cắt dòng đang mở.

Muốn nhìn cả ngày một lượt thay vì đọc từng dòng, hãy mở **Dòng thời gian** (mục dưới).

### Dòng thời gian

Tra cứu › Nhật ký › **Dòng thời gian**. Đây là Nhật ký hệ thống của một ngày, vẽ thành dải giờ theo từng máy: nhìn qua là biết máy nào trống, ai ngồi máy nào, từ mấy giờ tới mấy giờ. Trang chỉ để xem, không xóa nhật ký và không hiện số tiền; ai đăng nhập quầy cũng mở được.

<p align="center"><img src="anh/h11-03.png" alt="Dòng thời gian"><br><sub>Hình 11.3 Dòng thời gian</sub></p>

Thanh lọc ở trên cùng:

- **Ngày**: mặc định hôm nay. Nút ‹ › lùi, tiến một ngày; không chọn được ngày sau hôm nay. Xem hôm nay thì trang tự cập nhật mỗi phút; bấm **Làm mới** nếu muốn cập nhật ngay.
- Ô **Tìm máy, người dùng**: chỉ giữ lại các máy có tên, hoặc có người dùng trên thanh đang hiện, khớp với chữ đã gõ (không phân biệt chữ hoa, chữ thường).
- **Nhóm máy**: xem mọi nhóm máy hay chỉ một nhóm.

Cách đọc:

- Mỗi máy một hàng, gom theo nhóm máy; dòng nhóm ghi số máy và số phiên trong ngày của nhóm. Cột trái ghi tên máy và số phiên của máy trong ngày. Xem hôm nay thì biểu tượng máy mang màu tình trạng hiện tại như ở lưới máy.
- Trục giờ chạy từ 00:00 tới 24:00, vừa đúng bề ngang màn hình nên thấy cả ngày mà không phải cuộn (chỉ khi màn hình quá hẹp hay bật Chữ lớn mới phải cuộn ngang). Xem hôm nay thì có vạch giờ hiện tại, phần sau giờ hiện tại gạch chéo mờ.
- **Thanh xanh** là khoảng máy được tính giờ, cùng số với cột Đã dùng và báo cáo Sử dụng máy. Thanh của hội viên, khách Thẻ Combo, nhân viên và người quản lý máy trạm nền xanh nhạt, chữ đậm, ghi tên đăng nhập; thanh của khách vãng lai nền rất nhạt, chữ mờ, ghi "Khách". Thanh hẹp quá thì không ghi chữ.
- **Khối xám** là lúc máy tắt hoặc mất kết nối, kể cả khi phiên vẫn còn mở mà không tính giờ (máy tắt, khởi động lại, Ngưng sử dụng). Lúc máy Sẵn sàng thì để trống.
- Phiên chỉ dài vài giây, vài phút mà nằm kẹp giữa hai phiên khác có thể không đủ chỗ vẽ thanh riêng. Chân trang ghi số phiên quá ngắn không hiện; các phiên này vẫn có đủ trong Nhật ký hệ thống.

Rê chuột lên một thanh để xem chi tiết: người dùng và loại phiên, giờ vào, giờ ra, thời gian được tính giờ, lý do vào và ra (như cột Ghi chú của Nhật ký hệ thống), số lần mất liên lạc nếu có. Phiên còn mở và đang tính giờ ghi "đang dùng"; phiên còn mở mà máy đã tắt hay mất liên lạc ghi "dừng ở hh:mm", khoảng sau đó không tính giờ. Cùng lúc, một vạch dọc chạy theo chuột qua mọi hàng; đầu trục ghi giờ ở vạch và số máy đang được tính giờ lúc đó.

Chân trang tóm tắt các máy đang hiện (theo Nhóm máy và ô tìm): số máy, số phiên trong ngày, giờ **Đông nhất**, số máy chưa dùng trong ngày, kèm chú thích màu. Giờ đông nhất là khung 15 phút có nhiều máy được tính giờ cùng lúc nhất; ví dụ "Đông nhất 10:45, 3/4 máy" nghĩa là trong khoảng 10:45–11:00 có lúc 3 trên 4 máy đang dùng.

> [!NOTE]
> **Khi nào dùng Dòng thời gian**
>
> Khách thắc mắc giờ chơi: gõ tên hội viên vào ô tìm, rê chuột lên thanh để xem giờ vào, giờ ra và những lúc máy mất liên lạc. Muốn biết giờ cao điểm để xếp người trực: xem dòng Đông nhất qua vài ngày. Muốn biết máy nào ít người ngồi: xem cột số phiên và số máy chưa dùng trong ngày.

### Nhật ký website

Tra cứu › Nhật ký › **Website**: các trang web khách đã vào trong phiên. Cột: Tên đăng nhập (khách vãng lai: tên máy), Họ và tên, Số CCCD, Địa chỉ (lấy từ hồ sơ hội viên hay thông tin khách vãng lai), Máy sử dụng, Website truy cập, Thời điểm truy cập. Tìm theo **Tên**, **Tên đăng nhập** hoặc **WebSite**. Muốn xem riêng một máy thì dùng nhật ký web của máy đó ở tab Máy trạm.

Máy trạm gửi lượt truy cập theo đợt (khoảng 15 giây một lần), nên vài giây cuối trước khi phiên kết thúc có thể không có trong nhật ký. Phần mềm chấp nhận thiếu vài dòng còn hơn ghi nhầm sang người dùng của phiên sau.

### Nhật ký chặn

Tra cứu › Nhật ký › **Chặn**: mỗi lần máy trạm chặn một website cấm hoặc đóng một ứng dụng cấm ([chương 10](10-khong-che-ung-dung-website-thoi-gian.md)) trong lúc có phiên, quầy ghi một dòng, để bạn biết khách nào cố vào chỗ cấm. Cột: Thời điểm, Máy, Người dùng, Loại (Website hay Ứng dụng), Nội dung (địa chỉ web hay tên tập tin ứng dụng). Lọc **Loại** (Tất cả, Website, Ứng dụng); tìm theo **Tên máy**, **Người dùng** hoặc **Nội dung**. Nếu cùng một thứ bị chặn lặp lại trên cùng máy, trong cùng phiên, trong vòng 60 giây thì chỉ ghi một dòng; lúc máy không có phiên thì không ghi.

### Nhật ký máy chủ

Tra cứu › Nhật ký › **Máy chủ**, chỉ Người Quản Lý mở được. Nhật ký này ghi các thao tác quản trị và sự kiện quan trọng: đăng nhập, khóa, thoát quầy; thêm, sửa dịch vụ; sửa giá, cách làm tròn, giá tiền thấp nhất; sửa số tiền thực thu; hủy dịch vụ; đổi mật khẩu hội viên (không ghi mật khẩu); xóa nhật ký; sửa hình thức thu; sửa, đổi tài khoản nhận chuyển khoản; xem, điều khiển, gửi tệp tới máy trạm; thu tiền khi giờ hệ thống bị chỉnh lệch… Cột: Số thứ tự, Tình trạng, Ngày, Thời gian, Ghi chú.

Ô đầu thanh chọn cách xem: **Theo các mẫu tin gần nhất** (mặc định; ô **Số mẫu tin cần xem**, mặc định 1000) hoặc **Theo thời điểm** (ô Từ, Đến). Đăng nhập sai không được ghi.

> [!NOTE]
> **Khi nào nên xem Nhật ký máy chủ**
>
> Số trên báo cáo khác số đã đếm; số tiền thực thu của một máy thấp bất thường; giá bị đổi mà không ai nhận; tài khoản nhận chuyển khoản bị đổi. Mọi việc này đều để lại dòng ở đây kèm tên người làm.

## 11.4 Xóa nhật ký

Nút **Xóa nhật ký** có ở cả năm nhật ký. Mỗi nhật ký cần quyền riêng: Xóa nhật ký hệ thống, Xóa nhật ký giao dịch, Xóa nhật ký website (dùng cho cả Nhật ký chặn); riêng Nhật ký máy chủ chỉ Người Quản Lý xóa được.

1. Bấm **Xóa nhật ký**. Hộp "Xóa &lt;tên nhật ký&gt;" mở ra.
2. Chọn ngày ở ô **Xóa đến ngày**: các dòng từ ngày này trở về trước sẽ bị xóa. Ô này để trống cho tới khi bạn chọn, và nút Đồng ý mờ cho tới lúc đó.
3. Bấm **Đồng ý**, đọc câu hỏi xác nhận rồi bấm **Có**.

> [!IMPORTANT]
> **Xóa nhật ký giao dịch là mất số liệu báo cáo**
>
> Báo cáo lấy số từ nhật ký giao dịch, nên xóa đến ngày nào thì báo cáo doanh thu của các ngày đó không còn số liệu, và không khôi phục được. Trước khi xóa:  thu hết các khoản còn nợ ở Công nợ › Khoản chưa thu; lưu báo cáo của kỳ sắp xóa ra PDF hoặc Excel (mục [11.7](#117-in-lưu-pdf-lưu-excel)); nhớ rằng khuyến mãi nạp tiền tích lũy chỉ cộng các lần nạp còn trong nhật ký.

Những gì không bị ảnh hưởng: số dư và công nợ của hội viên (lưu ở tài khoản); các dòng chưa thu (không bao giờ bị xóa, để còn thu được); báo cáo kho xuất vẫn còn món của kỳ đã xóa.

Trước khi xóa nhật ký giao dịch, phần mềm tự kiểm số dư từng hội viên khớp với nhật ký. Nếu có chỗ không khớp, lần đó không xóa dòng nào và báo "Số dư của một số hội viên không khớp nhật ký giao dịch nên chưa xóa được. Xem dòng Kiểm số dư ở Nhật ký máy chủ." Gặp câu này, hãy liên hệ người hỗ trợ.

Ngoài xóa tay, nhật ký cũ còn được dọn tự động theo số ngày bạn đặt ở Làm gọn dữ liệu (mục [12.6](12-cai-dat-du-lieu-va-an-toan.md#126-làm-gọn-dữ-liệu)).

## 11.5 Báo cáo: sáu nhóm và quyền xem

Báo cáo chia sáu nhóm, mỗi nhóm trả lời một câu hỏi. Trong một nhóm, chọn **Cách xem** ở ô đầu thanh lọc.

<table>
<tr><th>Nhóm</th><th>Câu hỏi</th><th>Các cách xem</th></tr>
<tr><td>Doanh thu</td><td>Quán đã thu vào bao nhiêu?</td><td>Doanh thu hằng ngày · Doanh thu hằng tuần · Doanh thu hằng tháng · Theo nhân viên thu · Theo loại khoản và hình thức · Dịch vụ: chi tiết · Dịch vụ: theo món · Thẻ nạp tiền · Thẻ combo</td></tr>
<tr><td>Sử dụng máy</td><td>Máy nào, hội viên nào dùng bao lâu?</td><td>Theo máy · Theo hội viên</td></tr>
<tr><td>Tặng</td><td>Đã tặng bao nhiêu tiền, bao nhiêu giờ?</td><td>Tiền tặng · Thời gian miễn phí</td></tr>
<tr><td>Hội viên</td><td>Hội viên đã nạp bao nhiêu?</td><td>Nạp tiền hội viên</td></tr>
<tr><td>Công nợ</td><td>Ai còn nợ, khoản nào chưa thu?</td><td>Khoản chưa thu · Công nợ hội viên</td></tr>
<tr><td>Kho</td><td>Nhập, xuất, còn bao nhiêu hàng?</td><td>Nhập · Xuất · Điều chỉnh · Tồn kho · Tổng hợp tồn kho</td></tr>
</table>

### Quyền xem báo cáo

Người Quản Lý xem được mọi báo cáo. Nhân viên mới tạo không xem được báo cáo nào (trừ Khoản chưa thu); Người Quản Lý cấp quyền ở Quản lý › Người dùng › Phân quyền nhân viên (mục [4.8](04-thiet-lap-ban-dau-lam-mot-lan.md#48-nhân-viên-và-phân-quyền)), nhánh Báo cáo. Tên quyền có dạng "&lt;Nhóm&gt;: &lt;cách xem&gt;":

<table>
<tr><th>Quyền</th><th>Mở các cách xem</th><th>Có bản "(mọi nhân viên)"</th></tr>
<tr><td>Doanh thu: tổng hợp</td><td>Doanh thu hằng ngày, hằng tuần, hằng tháng; Theo nhân viên thu; Theo loại khoản và hình thức</td><td>Có</td></tr>
<tr><td>Doanh thu: dịch vụ</td><td>Dịch vụ: chi tiết; Dịch vụ: theo món</td><td>Có</td></tr>
<tr><td>Doanh thu: thẻ nạp tiền</td><td>Thẻ nạp tiền</td><td>Có</td></tr>
<tr><td>Doanh thu: thẻ combo</td><td>Thẻ combo</td><td>Có</td></tr>
<tr><td>Sử dụng máy: theo máy / theo hội viên</td><td>Theo máy / Theo hội viên</td><td>Không</td></tr>
<tr><td>Tặng: tiền tặng / thời gian miễn phí</td><td>Tiền tặng / Thời gian miễn phí</td><td>Không</td></tr>
<tr><td>Hội viên: nạp tiền hội viên</td><td>Nạp tiền hội viên</td><td>Có</td></tr>
<tr><td>Công nợ: công nợ hội viên</td><td>Công nợ hội viên</td><td>Không</td></tr>
<tr><td>Kho: nhập, xuất, điều chỉnh, tổng hợp tồn kho</td><td>Cách xem cùng tên</td><td>Có</td></tr>
<tr><td>Kho: tồn kho</td><td>Tồn kho</td><td>Không</td></tr>
</table>

- Có quyền gốc mà **không** có bản "(mọi nhân viên)": nhân viên chỉ xem được số liệu do chính mình thu (báo cáo kho: do mình nhập, xuất, điều chỉnh, chốt). Ô Nhân viên bị khóa ở tên của người đó.
- Có thêm bản "(mọi nhân viên)": xem được số của mọi người. Bản này chỉ mở rộng quyền gốc; có nó mà thiếu quyền gốc thì vẫn không xem được.
- Quyền không có bản "(mọi nhân viên)": ai được cấp là xem toàn bộ số liệu.
- Một nhóm chỉ hiện trên trang khi người trực được mở ít nhất một cách xem trong nhóm đó; ô Cách xem chỉ liệt kê các cách xem người đó được mở.

## 11.6 Thanh lọc, khoảng giờ và ca qua nửa đêm

Mọi báo cáo dùng chung một khuôn: thanh lọc hai hàng, rồi bảng số liệu.

<p align="center"><img src="anh/h11-04.png" alt="Thanh lọc và đầu báo cáo"><br><sub>Hình 11.4 Thanh lọc và đầu báo cáo</sub></p>

- **Hàng trên — xem gì, khoảng nào**: Cách xem, Từ (ngày, giờ), Đến (ngày, giờ); ở góc phải là **In** và **Lưu**.
- **Hàng dưới — lọc gì**: các ô lọc của cách xem đang chọn (Hình thức, Nhân viên, Nhóm dịch vụ, Dịch vụ…), rồi nút **Xem**. Ô không dùng được ở lựa chọn hiện tại thì mờ đi.
- Khi mở một nhóm, báo cáo tự lập ngay với bộ lọc mặc định. Đổi Cách xem thì báo cáo tự lập lại, giữ các lọc còn dùng được ở cách xem mới (khoảng giờ, Hình thức, Nhân viên…). Đổi các ô lọc khác thì bấm **Xem**.
- Nếu Từ lớn hơn Đến, quầy báo "Thời gian từ lớn hơn thời gian đến" và không lập báo cáo.
- Bấm tiêu đề cột để sắp các dòng trong từng nhóm; dòng tổng giữ nguyên chỗ. Bản in và tệp lưu giữ đúng thứ tự đang xem.

### Đầu báo cáo

- Tiêu đề (vd "DOANH THU HẰNG NGÀY") và khoảng thời gian.
- Dòng "NHÂN VIÊN:" kèm người đang lọc (bản in luôn có dòng này, kể cả khi chọn &lt;Tất cả&gt;).
- Dòng **"Lọc:"** liệt kê các lọc đang khác mặc định, vd "Lọc: Hình thức Chuyển khoản · Tài khoản nhận Vietcombank …6789". Không lọc gì thì không có dòng này.
- **"Số liệu tới"**: thời điểm số liệu được chốt, là lúc bấm Xem (hay giờ Đến nếu Đến sớm hơn). Giao dịch ghi sau thời điểm đó không vào bản này; muốn thấy số mới, bấm Xem lại.
- Các số tổng của cách xem.

### Khoảng thời gian mặc định

- Mặc định là **hôm nay, 00:00:00 đến 23:59:59** theo giờ máy quầy. Sửa được cả ngày và giờ (giờ dạng giờ:phút:giây).
- Nhóm Kho chỉ có ngày, mặc định từ cùng ngày tháng trước tới hôm nay; Tồn kho không có Từ, Đến vì luôn là số tồn lúc xem.
- Doanh thu hằng tuần, hằng tháng: chỉ cần chọn ngày ở ô Từ. Báo cáo lấy trọn tuần (Thứ Hai – Chủ nhật) hoặc trọn tháng chứa ngày đó; thanh lọc tự hiện đúng khoảng, ô giờ và ô Đến mờ.
- Từ, Đến tính cả hai đầu, tới từng giây: giao dịch thu đúng giây Đến vẫn được tính.

Báo cáo không có kiểu "theo ca" hay "theo ngày" riêng: **ca là khoảng ngày giờ bạn tự chọn**, không gắn với lúc nhân viên đăng nhập quầy.

### Ca qua nửa đêm

Nếu bạn **chưa tự sửa** ô Từ, Đến, quầy luôn tính hai ô này theo giờ máy quầy lúc bấm Xem:

- Đến chưa sửa thì Đến là cuối ngày hôm nay (23:59:59) tính tại lúc bấm Xem.
- Cả Từ và Đến chưa sửa thì Từ là đầu ngày hôm nay. Ví dụ trang Tra cứu mở từ tối hôm trước, không sửa ô nào, sáng hôm sau bấm Xem thì ra số của ngày mới, không phải ngày hôm qua.
- Đã sửa ô nào thì báo cáo theo đúng ô đang hiện.

**Ví dụ ca đêm 19:00 → 07:00.** Sáng 07:00 ngày 15, nhân viên ca đêm muốn xem số của ca:

1. Sửa ô Từ thành ngày 14, giờ 19:00:00.
2. Để nguyên ô Đến, bấm **Xem**. Báo cáo lấy từ 19:00:00 ngày 14 tới lúc bấm Xem ngày 15, ca đêm không bị cắt ở nửa đêm.

> [!NOTE]
> **Hai ca liền nhau**
>
> Vì Từ, Đến tính cả hai đầu, nếu hai ca cùng dùng mốc 07:00:00 thì giao dịch thu đúng giây 07:00:00 sẽ vào cả hai ca. Khi xem lại ca trước, đặt Đến sớm hơn mốc giao ca một giây (06:59:59) và ca sau bắt đầu từ 07:00:00: số ca trước cộng ca sau khi đó bằng đúng số cả ngày.

## 11.7 In, Lưu PDF, Lưu Excel

- **In**: in cả báo cáo (mọi trang, không chỉ trang đang xem). Bảng rộng (từ 10 cột, vd Doanh thu hằng ngày, Dịch vụ: chi tiết, bảng tách nhiều tài khoản) in khổ A4 ngang.
- **Lưu** › **Lưu PDF** hoặc **Lưu Excel**: chọn nơi lưu tệp.
- Bản in, PDF, Excel có cùng tiêu đề, cùng dòng "Lọc:", cùng "Số liệu tới" và cùng số với màn hình, kể cả khi có giao dịch mới sau lúc bạn bấm Xem.
- In, Lưu PDF chỉ làm được khi báo cáo không quá 50.000 dòng; quá thì quầy báo "Báo cáo quá dài để in (quá 50.000 dòng). Hãy dùng Lưu Excel hoặc chọn khoảng ngắn hơn." Lưu Excel không giới hạn số dòng.

Hai nút này mờ khi chưa có báo cáo (chưa bấm Xem hay lần Xem bị lỗi).

## 11.8 Nhóm Doanh thu

Doanh thu là **mọi tiền quán thu vào** trong kỳ: tiền giờ khách vãng lai, tiền dịch vụ, tiền hội viên nạp tại quầy, tiền trả nợ, bán thẻ nạp tiền, bán Thẻ Combo. Mọi khoản được tính theo **lúc thu** và **người thu**: phiên khách mở từ ca trước mà ca sau tính tiền thì tiền được tính vào ca sau, cho người đã tính tiền.

Những khoản **không** vào Doanh thu: hội viên chơi máy (tiền đã tính lúc nạp), khách nạp thẻ cào tại máy trạm (tiền đã tính lúc bán thẻ), dùng Thẻ Combo (đã tính lúc bán), tặng tiền, tặng giờ, khuyến mãi, cho mượn, và các khoản chưa thu.

### Ô Hình thức

Ô này có ở mọi cách xem của nhóm Doanh thu (và ở Nạp tiền hội viên). Các mục giống ở Nhật ký giao dịch: Tất cả · Tiền mặt · Chuyển khoản, dưới đó từng tài khoản nhận ("CK Vietcombank …6789") và "CK không rõ tài khoản". Hai cách xem Dịch vụ có thêm mục **Cấn trừ**: món hội viên trả bằng tiền trong tài khoản.

- Ở báo cáo dạng danh sách (Doanh thu hằng ngày, Dịch vụ, Thẻ nạp tiền, Thẻ combo): ô này lọc dòng.
- Ở báo cáo dạng tổng hợp (Theo loại khoản và hình thức, Theo nhân viên thu, hằng tuần, hằng tháng): ô này đổi cột. Chọn **Chuyển khoản** thì mỗi tài khoản nhận có một cột riêng, thêm cột "CK không rõ tài khoản" (khi có) và cột **Tổng chuyển khoản** — dùng để đối chiếu với sao kê từng tài khoản. Chọn một tài khoản cụ thể thì chỉ còn một cột của tài khoản đó.

### Các cách xem

<table>
<tr><th>Cách xem</th><th>Dùng để</th><th>Cột, số chính</th><th>Lọc</th></tr>
<tr><td>Doanh thu hằng ngày</td><td>Đếm két, xem từng khoản thu trong ca, trong ngày.</td><td>Mỗi khoản thu một dòng: Ngày, Thời điểm, Tên đăng nhập, Loại khoản, Thời gian mua, Số tiền, Tiền máy tính, Hình thức, Tài khoản nhận, Nhân viên. Đầu trang ba cặp số: <b>Số tiền thực thu</b> và <b>Số tiền máy tính</b>; <b>Phí thời gian</b> và <b>Phí dịch vụ</b>; <b>Tiền mặt</b> và <b>Chuyển khoản</b> (cặp cuối chỉ khi Hình thức là Tất cả).</td><td>Từ, Đến; Hình thức; Nhân viên</td></tr>
<tr><td>Doanh thu hằng tuần</td><td>So các ngày trong tuần.</td><td>Cột Thứ hai … Chủ nhật, Tổng. Hàng: tám loại khoản, hàng <b>Doanh thu</b>, rồi các hàng tách theo Hình thức.</td><td>Ngày Từ (chọn tuần); Hình thức; Nhân viên</td></tr>
<tr><td>Doanh thu hằng tháng</td><td>So các tuần trong tháng.</td><td>Cột Tuần 1 (ngày 1–7), Tuần 2 (8–14), Tuần 3 (15–21), Tuần 4 (22–28), Tuần 5 (29 tới cuối tháng), Tổng; hàng như hằng tuần.</td><td>Ngày Từ (chọn tháng); Hình thức; Nhân viên</td></tr>
<tr><td>Theo nhân viên thu</td><td>Mỗi nhân viên đã thu bao nhiêu, tiền mặt bao nhiêu, chuyển khoản bao nhiêu.</td><td>Mỗi người thu một dòng: Nhân viên, Tiền mặt, Chuyển khoản, Số tiền thực thu (cột đổi theo ô Hình thức). Người đã xóa ghi "(đã xóa)" sau tên.</td><td>Từ, Đến; Hình thức; Nhân viên</td></tr>
<tr><td>Theo loại khoản và hình thức</td><td>Bảng tổng của ca/ngày: tiền vào từ đâu, bằng hình thức nào.</td><td>Mỗi loại khoản một hàng; với Hình thức Tất cả có cột Tiền mặt, Chuyển khoản, Không hình thức, Tổng.</td><td>Từ, Đến; Hình thức; Nhân viên</td></tr>
<tr><td>Dịch vụ: chi tiết</td><td>Từng món đã thu tiền.</td><td>Ngày, Thời điểm, Tên dịch vụ, Số lượng, Đơn giá, Thành tiền, Hình thức (Tiền mặt, Chuyển khoản, Cấn trừ), Tài khoản nhận, Máy ("Tại quầy" với khách không dùng máy), Nhân viên; dòng tổng.</td><td>Từ, Đến; Hình thức (có Cấn trừ); Nhân viên; Nhóm dịch vụ; Dịch vụ</td></tr>
<tr><td>Dịch vụ: theo món</td><td>Món nào bán chạy, bán được bao nhiêu.</td><td>Gộp theo món và giá bán: Nhóm dịch vụ, Tên dịch vụ, Đơn vị gốc, Số lượng, Giá bán, Thành tiền; Tổng thành tiền.</td><td>Như Dịch vụ: chi tiết</td></tr>
<tr><td>Thẻ nạp tiền</td><td>Tiền bán thẻ nạp tiền (thẻ cào).</td><td>Nhóm theo Mệnh giá: Mệnh giá, Ngày, Thời điểm, Số lượng, Số tiền, Hình thức, Tài khoản nhận, Nhân viên; tổng từng mệnh giá, Tổng cộng.</td><td>Từ, Đến; Hình thức; Nhân viên</td></tr>
<tr><td>Thẻ combo</td><td>Tiền bán Thẻ Combo.</td><td>Tài khoản Combo, Tên Combo, Thời điểm thanh toán, Giá bán, Hình thức, Tài khoản nhận, Nhân viên; Tổng tiền.</td><td>Từ, Đến; Hình thức; Nhân viên; Tên combo</td></tr>
</table>

### Tám loại khoản

<table>
<tr><th>Loại khoản</th><th>Gồm</th></tr>
<tr><td>Tiền giờ máy</td><td>Tiền giờ khách vãng lai (trả sau, trả trước, ghi giờ tính phí, tiền trả lại khách trả trước là số âm, phí thời gian chuyển từ máy khác).</td></tr>
<tr><td>Dịch vụ</td><td>Tiền món đã thu, kể cả món hội viên cấn trừ bằng tiền tài khoản.</td></tr>
<tr><td>Nạp tiền hội viên</td><td>Nạp tại quầy, ghi giờ tính phí cho hội viên, tạo tài khoản tự động có giá trị, nhập tiền âm (trừ).</td></tr>
<tr><td>Trả nợ</td><td>Hội viên trả tiền đã mượn.</td></tr>
<tr><td>Bán thẻ nạp</td><td>Bán thẻ nạp tiền.</td></tr>
<tr><td>Bán thẻ combo</td><td>Bán Thẻ Combo.</td></tr>
<tr><td>Cấn trừ từ tiền nạp</td><td>Phần trừ vào tài khoản hội viên khi cấn trừ món (số âm, đi cặp với dòng Dịch vụ cùng số).</td></tr>
<tr><td>Chuyển tiền giữa hội viên</td><td>Hai dòng trừ/cộng, tổng bằng 0.</td></tr>
</table>

**Phí dịch vụ** ở đầu Doanh thu hằng ngày là loại Dịch vụ; **Phí thời gian** là bảy loại còn lại (rê chuột lên chữ Phí thời gian sẽ thấy "Tiền giờ máy, nạp tiền hội viên, bán thẻ, trả nợ"). Hai loại cuối không có hình thức và luôn cộng lại bằng 0, nên không làm đổi tiền két.

> [!NOTE]
> **Số tiền máy tính và Số tiền thực thu**
>
> Số tiền máy tính là số phần mềm tính ra; Số tiền thực thu là số quầy thu thật, sau khi làm tròn hoặc sau khi nhân viên sửa thực thu. Hai số chênh nhiều là dấu hiệu nên xem Nhật ký máy chủ (Tình trạng "Sửa số tiền thực thu"). Nếu thực thu bị sửa xuống thấp hơn tiền dịch vụ của lần thu đó thì dòng Tiền giờ máy mang số âm: tiền món vẫn ghi đủ ở Dịch vụ.

<p align="center"><img src="anh/h11-05.png" alt="Tách chuyển khoản theo tài khoản nhận"><br><sub>Hình 11.5 Tách chuyển khoản theo tài khoản nhận</sub></p>

## 11.9 Sử dụng máy, Tặng, Hội viên

### Sử dụng máy

<table>
<tr><th>Cách xem</th><th>Dùng để</th><th>Cột, số chính</th><th>Lọc</th></tr>
<tr><td>Theo máy</td><td>Máy nào chạy nhiều, máy nào ít; tiền thu gắn với từng máy.</td><td>Máy, Số phiên, Khách vãng lai, Hội viên, Thẻ Combo (số phiên từng loại), Thời gian (phút), Tiền giờ máy, Dịch vụ, Tổng. Đầu trang: Tổng thời gian, Tổng cộng. Máy không có hoạt động trong khoảng thì không có dòng.</td><td>Từ, Đến</td></tr>
<tr><td>Theo hội viên</td><td>Hội viên nào chơi nhiều, đã dùng bao nhiêu tiền tài khoản.</td><td>Tên đăng nhập, Tên, Họ, Điện thoại, Tổng thời gian (phút), Tổng tiền; tổng cộng.</td><td>Từ, Đến; Thời gian (phút) &gt;; Số tiền &gt;</td></tr>
</table>

- Số phút, số phiên được tính vào lúc phiên **kết thúc**: phiên kéo dài qua mốc giao ca được tính trọn cho ca mà phiên kết thúc; phiên đang chạy chưa được tính.
- Theo máy chỉ cộng tiền **đã thu và gắn với máy**. Phiên hội viên, Thẻ Combo có số phút nhưng Tiền giờ máy là 0 (tiền đã tính lúc nạp, lúc bán thẻ). Vì vậy Tổng cộng của Theo máy luôn nhỏ hơn Doanh thu khi có nạp tiền, trả nợ, bán thẻ, bán cho khách không dùng máy… (mục [11.12](#1112-đối-soát-tiền-cuối-ca)).
- Theo hội viên là tiền **trừ từ tài khoản** hội viên khi chơi, không phải tiền quầy thu vào; đừng cộng nó với Doanh thu.
- Hai ô "lớn hơn" của Theo hội viên mặc định là 0, nên chỉ liệt kê hội viên có dùng máy. Muốn tìm hội viên chơi nhiều, đặt vd Thời gian (phút) &gt; 600.
- Nhân viên không có quyền xem thông tin liên hệ thì cột Điện thoại để trống, ở cả báo cáo Công nợ hội viên.

### Tặng

<table>
<tr><th>Cách xem</th><th>Cột, số chính</th><th>Lọc</th></tr>
<tr><td>Tiền tặng</td><td>Tên đăng nhập, Ngày, Thời điểm, Số tiền tặng, Ghi chú, Nhân viên. Đầu trang: Tổng số tiền tặng, tách <b>Tặng theo khuyến mãi</b> (khuyến mãi nạp tiền) và <b>Tặng trực tiếp</b> (nhân viên tặng tiền). Lần thu hồi tiền tặng hiện số âm, ghi chú là lý do thu hồi.</td><td>Từ, Đến; Nhân viên (người tặng)</td></tr>
<tr><td>Thời gian miễn phí</td><td>Tên đăng nhập, Ngày, Thời điểm, Thời gian cho (phút), Ghi chú, Nhân viên; Tổng thời gian miễn phí.</td><td>Từ, Đến; Nhân viên (người tặng giờ)</td></tr>
</table>

Dùng nhóm Tặng để kiểm soát việc nhân viên tặng tiền, tặng giờ cho khách quen.

### Hội viên: Nạp tiền hội viên

Mọi lần nạp thật vào tài khoản hội viên: Tên đăng nhập, Ngày, Thời điểm, Số tiền, Loại, Hình thức, Tài khoản nhận, Nhân viên, Ghi chú; Tổng số tiền, tách **Nạp tại quầy** và **Nạp thẻ** (khách nạp thẻ cào tại máy trạm). Lọc: Từ, Đến; Hình thức; Nhân viên; **Loại** (Tất cả, Nạp tại quầy, Nạp thẻ).

- Nạp thẻ không có hình thức và không vào Doanh thu (tiền đã vào lúc bán thẻ). Chọn Hình thức khác Tất cả thì không còn dòng Nạp thẻ.
- Cấn trừ món bằng tiền tài khoản không phải lần nạp nên không có ở đây.

## 11.10 Công nợ

Tra cứu › Báo cáo › **Công nợ** gom mọi khoản nợ. Ô Cách xem có hai mục.

### Khoản chưa thu

Mọi người trực đều mở được, không cần quyền. Liệt kê từng dòng chưa thu: phí dịch vụ đã giao món mà chưa thu (của máy khách vãng lai và của hội viên), phí chuyển từ máy khác chưa thu. Cột như Nhật ký giao dịch (không có Hình thức, Tài khoản nhận), mọi dòng tô đỏ. **Không** gồm tiền hội viên mượn (xem ở Công nợ hội viên).

Thu một hay nhiều khoản:

1. Chọn dòng (giữ <kbd>Ctrl</kbd> để chọn nhiều dòng).
2. Bấm **Thanh toán** trên thanh lệnh (hoặc chuột phải › Thanh toán).
3. Hộp hỏi "Bạn có chắc không?" kèm Số tiền và ô **Hình thức**. Chọn Chuyển khoản thì mã QR hiện cho khách quét; kiểm tiền đã về tài khoản của quán rồi mới bấm.
4. Bấm **Đồng ý**.

Một lần Thanh toán là một lần thu với một hình thức. Nếu các khoản của hai khách trả theo hai cách khác nhau, thu riêng từng khách. Thu xong, dòng hết đỏ; ngày giờ thanh toán và cột Nhân viên đổi thành lúc thu và người thu; tiền được tính vào Doanh thu tại lúc thu. Menu chuột phải còn có Chi tiết, Nhật ký chuyển phí, Sao chép, Xem mẫu tin gần nhất. Bấm **Làm mới** để thấy khoản nợ mới phát sinh.

<p align="center"><img src="anh/h11-06.png" alt="Thu các khoản chưa thu"><br><sub>Hình 11.6 Thu các khoản chưa thu</sub></p>

### Công nợ hội viên

Cách xem này cần quyền Công nợ: công nợ hội viên. Mở ra là thấy số liệu ngay, không có bộ lọc. Tiêu đề "DANH MỤC CÔNG NỢ"; mỗi hội viên đang nợ một dòng: Tên đăng nhập, Tên, Họ, Điện thoại, **Công nợ** (tiền đã mượn), **Nợ dịch vụ** (món chưa thu), Tổng cộng; dòng tổng cả ba cột. Báo cáo có In, Lưu. Hội viên trả nợ mượn ở chi tiết hội viên ([chương 6](06-hoi-vien.md)); nợ dịch vụ thu ở Khoản chưa thu.

## 11.11 Báo cáo kho

Tra cứu › Báo cáo › **Kho**. Lọc theo ngày (không có giờ), mặc định một tháng tới hôm nay. Ô chọn người mang tên theo từng cách xem: Người nhập, Người xuất, Người điều chỉnh, Người chốt.

<table>
<tr><th>Cách xem</th><th>Dùng để</th><th>Cột chính</th><th>Lọc</th></tr>
<tr><td>Nhập</td><td>Hàng đã nhập, tiền nhập hàng.</td><td>Tên dịch vụ, Nhóm dịch vụ, Người nhập, Thời điểm, Số lượng, Đơn vị nhập, Giá nhập, Thành tiền; Tổng thành tiền.</td><td>Từ, Đến; Nhóm dịch vụ; Dịch vụ; Người nhập</td></tr>
<tr><td>Xuất</td><td>Món đã giao cho khách, đã thu hay chưa.</td><td>Người xuất, Thời điểm xuất, Người thu tiền, Thời điểm thanh toán, Tên dịch vụ, Đơn vị gốc, Số lượng, Giá bán, Thành tiền, Trạng thái; Tổng thành tiền.</td><td>Từ, Đến; Nhóm dịch vụ; Dịch vụ; Trạng thái (Chưa thanh toán, Đã thanh toán); Người xuất</td></tr>
<tr><td>Điều chỉnh</td><td>Các lần sửa số tồn bằng tay.</td><td>Nhóm dịch vụ, Thời điểm, Người điều chỉnh, Tên dịch vụ, Đơn vị gốc, SL dự kiến, SL trước điều chỉnh, SL điều chỉnh, SL thực tế, Ghi chú.</td><td>Từ, Đến; Nhóm dịch vụ; Dịch vụ; Người điều chỉnh</td></tr>
<tr><td>Tồn kho</td><td>Số tồn hiện tại, chênh lệch giữa sổ và thực tế.</td><td>Nhóm dịch vụ, Tên dịch vụ, Đơn vị gốc, SL dự kiến, SL thực tế, SL chênh lệch (= dự kiến − thực tế).</td><td>Nhóm dịch vụ; Dịch vụ (không có Từ, Đến)</td></tr>
<tr><td>Tổng hợp tồn kho</td><td>Số liệu các lần chốt kho.</td><td>Nhóm dịch vụ, Thời điểm, Người chốt, Tên dịch vụ, Đơn vị gốc, SL đầu kỳ, SL nhập, SL điều chỉnh, SL bán, SL cuối kỳ.</td><td>Từ, Đến; Nhóm dịch vụ; Dịch vụ; Người chốt</td></tr>
</table>

Cách nhập kho, điều chỉnh và chốt kho: xem mục [7.10](07-ban-hang-dich-vu-va-kho.md#710-nhập-kho)–7.12.

> [!NOTE]
> **Xuất kho không phải doanh thu dịch vụ**
>
> Báo cáo Xuất tính theo lúc giao món và gồm cả món chưa thu tiền, nên tổng của nó thường khác Dịch vụ: chi tiết (tính theo lúc thu). Muốn biết tiền dịch vụ đã thu, dùng nhóm Doanh thu.

## 11.12 Đối soát tiền cuối ca

Phần mềm không kết nối với ngân hàng và không đếm được két. Cuối mỗi ca, người giao ca đếm tiền và so với báo cáo như dưới.

### Bước 1: thu hết khoản còn treo

- Tab Máy trạm: tính tiền các máy khách vãng lai đã về, các máy còn nợ.
- Tra cứu › Báo cáo › Công nợ › Khoản chưa thu: thu các món đã giao mà chưa thu tiền (hoặc ghi lại để ca sau thu).

### Bước 2: lập báo cáo của ca

1. Mở Tra cứu › Báo cáo › Doanh thu, cách xem **Doanh thu hằng ngày**.
2. Sửa ô Từ thành giờ vào ca (ca qua nửa đêm: ngày hôm trước, mục [11.6](#116-thanh-lọc-khoảng-giờ-và-ca-qua-nửa-đêm)); để nguyên ô Đến.
3. Ô Nhân viên: chọn người trực ca nếu mỗi ca một người; chọn Tất cả nếu ca có nhiều người cùng thu một két.
4. Bấm **Xem**. Lưu PDF hoặc In để giữ làm biên bản giao ca.

### Bước 3: đếm két tiền mặt

Số **Tiền mặt** ở đầu báo cáo (ô Hình thức là Tất cả) là số tiền mặt ca đã thu, đã trừ các khoản quán trả lại khách bằng tiền mặt. Tiền trong két phải bằng:

> [!NOTE]
> **Tiền trong két cuối ca**
>
> Tiền lẻ đầu ca + Tiền mặt trên báo cáo

Ví dụ: đầu ca để sẵn 500.000 đ tiền lẻ, báo cáo ghi Tiền mặt 2.350.000 đ thì két phải có 2.850.000 đ. Các khoản tặng tiền, tặng giờ, cho mượn, cấn trừ, chuyển tiền giữa hội viên, khách nạp thẻ cào tại máy không có tiền mặt đổi tay nên không ảnh hưởng két.

### Bước 4: đối chiếu chuyển khoản với sao kê

1. Chuyển cách xem sang **Theo loại khoản và hình thức** (khoảng giờ giữ nguyên), ô Hình thức chọn **Chuyển khoản**, bấm Xem. Mỗi tài khoản nhận có một cột "CK &lt;ngân hàng&gt; …&lt;bốn số cuối&gt;"; hàng tổng của từng cột là số phải thấy trên sao kê của tài khoản đó trong ca.
2. Mở ứng dụng ngân hàng của từng tài khoản, cộng tiền vào trong khoảng giờ của ca, so với cột của tài khoản đó.
3. Lệch thì dò từng khoản: Nhật ký giao dịch, cùng khoảng ngày, ô Hình thức chọn đúng tài khoản. Nội dung chuyển khoản trên mã giúp nhận ra khoản trên sao kê: Tính tiền, trả trước, ghi giờ ghi **tên máy** (vd "MAY05"); nạp tiền, trả nợ ghi "NAP &lt;tài khoản&gt;"; bán thẻ, bán combo, khách không dùng máy, thu khoản chưa thu ghi "QUAY"; khách gửi yêu cầu nạp từ máy trạm ghi "&lt;máy&gt; &lt;tài khoản&gt;"; đơn gọi món chuyển khoản ghi "DV&lt;số đơn&gt; &lt;máy&gt;".

- Một lần thu có thể gồm nhiều dòng trong nhật ký (vd tiền giờ và phí dịch vụ của cùng một lần tính tiền): trên sao kê chỉ là một giao dịch bằng tổng các dòng có cùng thời điểm.
- Cột **"CK không rõ tài khoản"**: các khoản ghi Chuyển khoản mà không có mã QR (quán đang đặt Không nhận chuyển khoản, thu từ trước khi phần mềm lưu tài khoản…). Bạn phải tự dò các khoản này trên sao kê của từng tài khoản.
- Tài khoản nhận là tài khoản trên mã QR đã hiện cho khách. Nếu khách chuyển theo một mã cũ lưu trong điện thoại (của tài khoản khác), phần mềm không biết được: tiền nằm ở tài khoản khác với cột trên báo cáo.
- Nếu phát hiện thu ngân chọn nhầm Tiền mặt/Chuyển khoản hay nhầm tài khoản, Người Quản Lý sửa bằng Sửa hình thức (mục [11.2](#112-nhật-ký-giao-dịch)).

> [!IMPORTANT]
> **Kiểm tiền thật đã về trước khi bấm thu**
>
> Khi chọn Chuyển khoản, hộp thu nhắc "Kiểm tiền đã về tài khoản của quán (không theo màn hình điện thoại của khách) rồi mới bấm." Ảnh chụp màn hình chuyển khoản của khách có thể là giả; chỉ tin thông báo của ngân hàng trên tài khoản quán.

### Các đẳng thức giữa báo cáo

Các báo cáo cùng lấy số từ một sổ, nên với **cùng khoảng thời gian, cùng nhân viên, cùng lựa chọn Hình thức** các số dưới đây phải bằng nhau. Một đẳng thức không đúng thường do chọn khác khoảng giờ hay khác người lọc giữa hai lần xem.

<table>
<tr><th>#</th><th>Đẳng thức</th></tr>
<tr><td>1</td><td>Số tiền thực thu của Doanh thu hằng ngày = tổng của Theo nhân viên thu = hàng tổng của Theo loại khoản và hình thức = cột Tổng của Doanh thu hằng tuần, hằng tháng (khi khoảng là trọn tuần, trọn tháng).</td></tr>
<tr><td>2</td><td>Tiền mặt + Chuyển khoản = Số tiền thực thu. Ở Theo loại khoản và hình thức, cột Không hình thức luôn có tổng 0.</td></tr>
<tr><td>3</td><td>Phí thời gian + Phí dịch vụ = Số tiền thực thu.</td></tr>
<tr><td>4</td><td>Phí dịch vụ = hàng Dịch vụ của Theo loại khoản và hình thức = Tổng của Dịch vụ: chi tiết = Tổng thành tiền của Dịch vụ: theo món. Lọc một Hình thức cũng vậy (mục Cấn trừ ứng với cột Không hình thức).</td></tr>
<tr><td>5</td><td>Tổng của Thẻ nạp tiền = hàng Bán thẻ nạp; Tổng của Thẻ combo = hàng Bán thẻ combo; phần Nạp tại quầy của Nạp tiền hội viên = hàng Nạp tiền hội viên (cùng Hình thức). Nạp thẻ không thuộc Doanh thu.</td></tr>
<tr><td>6</td><td>Nhật ký giao dịch lọc Tiền mặt (hay một tài khoản), cộng cột Số tiền trong khoảng ngày = số tương ứng trên Doanh thu hằng ngày. Các cột tài khoản cộng "CK không rõ tài khoản" = Tổng chuyển khoản = Chuyển khoản khi chọn Tất cả.</td></tr>
<tr><td>7</td><td>Mỗi dòng Theo nhân viên thu = Doanh thu hằng ngày lọc riêng nhân viên đó; cộng các nhân viên = không lọc nhân viên.</td></tr>
<tr><td>8</td><td>Ca trước (Đến 06:59:59) + ca sau (Từ 07:00:00) = cả ngày, ở mọi cách xem của Doanh thu, Theo máy, Nạp tiền hội viên.</td></tr>
<tr><td>9</td><td>Bản In, PDF, Excel = màn hình (cùng "Số liệu tới").</td></tr>
</table>

Những số **không** bằng nhau, và vì sao:

- **Theo máy &lt; Doanh thu**: Theo máy không có các khoản không gắn máy (nạp tiền, trả nợ, bán thẻ nạp, bán combo, bán cho khách không dùng máy).
- **Theo hội viên** là tiền trừ tài khoản khi chơi, không phải tiền thu vào.
- **Xuất kho** khác Dịch vụ: chi tiết vì tính theo lúc giao món và gồm cả món chưa thu.
- **Nạp tiền hội viên (Tất cả)** lớn hơn hàng Nạp tiền hội viên của Doanh thu đúng bằng phần Nạp thẻ.
- **Số đã đếm lúc giao ca khác số xem lại hôm sau**: có người Sửa hình thức hay Xóa nhật ký giao dịch xen giữa. Xem Nhật ký máy chủ.

## 11.13 Xem báo cáo từ xa trên điện thoại

Chủ quán xem quán có đông không, máy nào trục trặc và doanh thu trên điện thoại hay máy tính, không cần ngồi ở quầy. Trang chỉ để xem: không thao tác nào trên trang đổi được dữ liệu.

### Bật

1. Người Quản Lý mở Cài đặt › Dữ liệu › **Xem báo cáo từ xa**.
2. Tích **Bật xem báo cáo từ xa**, bấm Lưu. Tài khoản Người Quản Lý phải có mật khẩu (mục [12.7](12-cai-dat-du-lieu-va-an-toan.md#127-mật-khẩu-người-quản-lý)); chưa có thì quầy báo và không cho Lưu.
3. Dòng **Trạng thái** phải là "Đang mở ở cổng 25252". "Cổng đang bị chương trình khác dùng" là có phần mềm khác chiếm cổng đó trên máy chủ; dịch vụ tự thử lại mỗi phút, hoặc đổi sang cổng khác (dưới).

### Đổi cổng (tùy chọn)

Ô **Cổng** mặc định 25252, nhận 1 tới 65535 trừ 25250 (cổng của máy trạm và quầy). Cổng 80 thì gõ địa chỉ không cần ghi cổng (http://192.168.1.10), nhưng cổng 80 hay bị phần mềm khác trên máy chủ dùng. Đổi cổng khi đang bật thì mọi trình duyệt phải đăng nhập lại.

Bộ cài chỉ mở cổng 25252 trên tường lửa Windows. Dùng cổng khác thì mở cổng đó trên máy chủ: mở **Windows Defender Firewall with Advanced Security** › Inbound Rules › New Rule › Port › TCP, ô Specific local ports gõ cổng mới › Allow the connection › chọn cả Domain, Private, Public › đặt tên (vd "Kzone Billing Web 8080"). Hoặc chạy trong cửa sổ lệnh quyền quản trị:

netsh advfirewall firewall add rule name="Kzone Billing Web 8080" dir=in action=allow protocol=TCP localport=8080

### Xem trong quán

Điện thoại bắt Wi-Fi của quán, mở trình duyệt, gõ một địa chỉ ở mục **Địa chỉ trong quán** của khối trên (dạng http://192.168.1.10:25252, theo cổng đã lưu). Muốn thử ngay trên máy chủ thì bấm vào địa chỉ đó trong khối: trang mở trên trình duyệt mặc định của máy chủ. Đăng nhập bằng **tên và mật khẩu của tài khoản Người Quản Lý** (như khi đăng nhập quầy); tài khoản nhân viên không đăng nhập được. Trình duyệt nhớ đăng nhập 30 ngày.

- Trang **Máy trạm**: số máy đang sử dụng, tỉ lệ, lưới máy theo nhóm. Bấm một nút đếm để chỉ xem máy ở tình trạng đó; bấm một ô máy để xem giờ bắt đầu, thời gian đã dùng.
- Trang **Doanh thu**: chọn Hôm nay, Hôm qua, 7 ngày, Tháng này, Tháng trước hay Chọn ngày (tối đa 31 ngày). Số liệu giống hệt Tra cứu › Báo cáo › Doanh thu cùng khoảng ngày (mục [11.8](#118-nhóm-doanh-thu), 11.12).
- Bấm nút Làm mới ở góc trên để lấy số mới; mở lại tab trên điện thoại cũng tự lấy số mới.

Ngày giờ trên trang là giờ của máy chủ. Sai mật khẩu 5 lần trong 15 phút thì địa chỉ đó bị chặn 15 phút. Tắt ô Bật, đổi cổng, đổi mật khẩu Người Quản Lý hay khởi động lại dịch vụ thì mọi trình duyệt phải đăng nhập lại.

### Xem ngoài quán (tùy chọn)

> [!IMPORTANT]
> **Kết nối không mã hóa**
>
> Trang dùng kết nối thường (http), không mã hóa: người bắt được gói tin trên đường truyền đọc được số liệu và **mật khẩu Người Quản Lý**. Mật khẩu đó chỉ đăng nhập quầy được khi ngồi ở chính máy chủ, nhưng nên đặt mật khẩu Người Quản Lý khác mọi mật khẩu khác. Mở cổng ra Internet là để máy lạ cũng gõ cửa được máy chủ; chỉ mở khi thật cần, và tắt ô Bật khi không dùng.

1. Đặt **IP LAN cố định** cho máy chủ (trên modem hay trong Windows), để địa chỉ ở mục Địa chỉ trong quán không đổi sau khi khởi động lại.
2. Vào trang quản trị của modem, mục chuyển cổng (Port Forwarding, NAT, Virtual Server): chuyển cổng ngoài (tùy chọn, vd 25252) về **IP máy chủ, cổng ở ô Cổng** (mặc định 25252), giao thức TCP.
3. Xem địa chỉ WAN trên modem. Nếu nó khác địa chỉ công cộng (trang tra "IP của tôi" trên điện thoại khi bắt Wi-Fi quán) thì đường truyền đang dùng CGNAT: không mở cổng được, phải hỏi nhà mạng xin IP công cộng.
4. IP công cộng của quán thường đổi theo ngày: dùng dịch vụ tên miền động (DDNS) có sẵn trên modem để có một tên cố định.
5. Ngoài quán, mở http://&lt;IP công cộng hay tên DDNS&gt;:&lt;cổng ngoài&gt;. Chỉ dùng được địa chỉ IPv4.

Trong quán vẫn dùng địa chỉ LAN: nhiều modem không cho điện thoại trong quán đi vòng qua địa chỉ công cộng của chính quán.

---

[← Chương 10. Khống chế ứng dụng, website, thời gian](10-khong-che-ung-dung-website-thoi-gian.md) · [Mục lục](README.md) · [Chương 12. Cài đặt, dữ liệu và an toàn →](12-cai-dat-du-lieu-va-an-toan.md)
