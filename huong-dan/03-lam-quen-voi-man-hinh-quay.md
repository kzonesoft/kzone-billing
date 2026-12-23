# Chương 3. Làm quen với màn hình quầy

## 3.1 Lần đầu mở quầy: tạo Người Quản Lý

Mở **Kzone Billing** (biểu tượng trên Desktop hoặc menu Start). Màn hình quầy hiện "Đang kết nối tới dịch vụ Kzone Billing…" vài giây rồi mở hộp đầu tiên.

Ở lần đầu tiên (dữ liệu mới, chưa có Người Quản Lý), quầy mở hộp **Tạo tài khoản người quản lý** thay cho hộp đăng nhập:

<table>
<tr><th>Ô</th><th>Nhập</th></tr>
<tr><td>Tên đăng nhập</td><td>Điền sẵn <b>ADMIN</b>; sửa được.</td></tr>
<tr><td>Mật khẩu</td><td>Bắt buộc. Để trống thì báo "Mật khẩu không được để trống."</td></tr>
<tr><td>Xác nhận mật khẩu</td><td>Nhập lại đúng mật khẩu trên.</td></tr>
</table>

Bấm **Đồng ý**: tài khoản được tạo và bạn vào quầy luôn bằng tài khoản đó. Bấm **Thoát** thì đóng màn hình quầy.

<p align="center"><img src="anh/h3-01.png" alt="Tạo Người Quản Lý lần đầu"><br><sub>Hình 3.1 Tạo Người Quản Lý lần đầu</sub></p>

- Người Quản Lý có toàn quyền. Cả quán chỉ có **một** Người Quản Lý; người khác dùng tài khoản nhân viên (mục [4.8](04-thiet-lap-ban-dau-lam-mot-lan.md#48-nhân-viên-và-phân-quyền)).
- Ghi mật khẩu ở nơi an toàn. Đổi mật khẩu sau này: bấm tên người trực ở góc phải hàng tab › **Thay đổi mật khẩu người quản lý** (nhập Mật khẩu cũ, Mật khẩu mới, Xác nhận mật khẩu; sửa được cả Tên đăng nhập).

### Quên mật khẩu Người Quản Lý

Hộp đăng nhập cố ý không có nút "Quên mật khẩu", để nhân viên ngồi quầy không tự đặt lại được. Cách lấy lại:

**Quán chưa có dữ liệu cần giữ** (vừa cài, chưa có hội viên): gỡ Kzone Billing Server, cài lại, trả lời **Không** ở câu "Cơ sở dữ liệu đang tồn tại, bạn có muốn giữ lại không?". Lần mở quầy sau sẽ hỏi tạo Người Quản Lý mới.

**Quán đã có dữ liệu**: dùng công cụ **KzoneBillingResetPassword.exe** (tải kèm bộ cài, mục [2.2](02-cai-dat.md#22-cài-máy-chủ-máy-quầy)). Công cụ đặt mật khẩu Người Quản Lý thành một mật khẩu ngẫu nhiên 10 ký tự rồi hiện ra cho bạn.

1. Chép công cụ sang máy chủ (máy đang cài Kzone Billing Server), bấm đúp để chạy, bấm **Yes** khi Windows hỏi quyền quản trị.
2. Cửa sổ hỏi "Reset the Manager password? The Kzone Billing service will stop during the reset. (Y/N)". Gõ <kbd>Y</kbd> rồi <kbd>Enter</kbd>. Gõ phím khác thì không đổi gì.
3. Công cụ tạm dừng dịch vụ nền, đặt lại mật khẩu, rồi chạy lại dịch vụ (vài giây tới một phút; máy trạm tạm mất liên lạc, tiền giờ vẫn tính đúng).
4. Cửa sổ hiện dòng "The password of ADMIN has been reset. New password: *xxxxxxxxxx*". Chép lại mật khẩu mới (phân biệt chữ hoa, chữ thường), bấm phím bất kỳ để đóng cửa sổ.
5. Mở quầy, đăng nhập bằng mật khẩu mới, rồi đổi ngay sang mật khẩu của bạn (Thay đổi mật khẩu người quản lý).

<p align="center"><img src="anh/h3-02.png" alt="Công cụ đặt lại mật khẩu Người Quản Lý"><br><sub>Hình 3.2 Công cụ đặt lại mật khẩu Người Quản Lý</sub></p>

Chữ trên cửa sổ công cụ là tiếng Anh. Các câu báo lỗi thường gặp:

<table>
<tr><th>Câu báo</th><th>Nghĩa, cách xử lý</th></tr>
<tr><td>Kzone Billing Server is not installed on this computer.</td><td>Máy này không phải máy chủ. Chạy công cụ trên máy chủ.</td></tr>
<tr><td>The data folder is on a network drive…</td><td>Thư mục dữ liệu nằm trên ổ mạng; chạy công cụ trên máy giữ thư mục đó.</td></tr>
<tr><td>A data restore is waiting to be applied…</td><td>Đang có một lần khôi phục dữ liệu chưa xong. Khởi động lại máy chủ (hoặc chạy lại dịch vụ Kzone Billing Service) cho khôi phục xong, rồi chạy lại công cụ.</td></tr>
<tr><td>The database has no Manager yet…</td><td>Dữ liệu chưa có Người Quản Lý: mở quầy để tạo (đầu mục này).</td></tr>
<tr><td>The data folder is held by the KzoneBillingService service or a db command…</td><td>Dữ liệu đang bận; chờ một lát rồi chạy lại.</td></tr>
<tr><td>Could not restart the KzoneBillingService service…</td><td>Mật khẩu có thể đã đổi nhưng dịch vụ chưa chạy lại: khởi động lại máy chủ, hoặc mở Services (gõ <b>services.msc</b>), chọn <b>Kzone Billing Service</b> › Start.</td></tr>
</table>

> [!IMPORTANT]
> **Giữ công cụ ở nơi kín**
>
> Ai có công cụ và quyền quản trị Windows trên máy chủ đều đặt lại được mật khẩu Người Quản Lý. Đừng để tệp này trên máy quầy, và hãy đặt mật khẩu cho tài khoản Windows của máy chủ. Mỗi lần đặt lại được ghi vào Nhật ký máy chủ.

## 3.2 Đăng nhập, đổi người trực

### Đăng nhập

Hộp **Đăng nhập** có hai ô Tên đăng nhập và Mật khẩu. Nhập rồi bấm **Đồng ý** (hoặc <kbd>Enter</kbd>).

- Tên đăng nhập không phân biệt chữ hoa, chữ thường; mật khẩu thì có phân biệt.
- Sai tên hoặc mật khẩu: báo "Tên đăng nhập hoặc mật khẩu sai." Sai nhiều lần cũng không bị khóa.
- Chỉ Người Quản Lý và nhân viên đăng nhập được quầy. Hội viên không đăng nhập ở đây.
- Nhân viên bị bỏ "Cho phép sử dụng" hay đã hết hạn thì không đăng nhập được (sửa ở Quản lý › Người dùng › Nhân viên).

<p align="center"><img src="anh/h3-03.png" alt="Đăng nhập quầy"><br><sub>Hình 3.3 Đăng nhập quầy</sub></p>

Sau khi đăng nhập, tiêu đề cửa sổ ghi người đang trực, vd "Kzone Billing - [ Nhân viên: ADMIN (Quản lý) ]" hoặc "Kzone Billing - [ Nhân viên: NV01 ]".

### Menu người trực

Ở góc phải hàng tab có nút **KHÓA** và tên, vai trò (Quản lý / Nhân viên) của người đang trực. Bấm vào tên để mở menu:

<table>
<tr><th>Mục</th><th>Việc</th><th>Ai dùng</th></tr>
<tr><td>Thay đổi mật khẩu người quản lý</td><td>Đổi tên đăng nhập, mật khẩu của Người Quản Lý.</td><td>Người Quản Lý</td></tr>
<tr><td>Thông tin về Kzone Billing</td><td>Hộp "Giới thiệu Kzone Billing": phiên bản và ngày dựng của chương trình quầy.</td><td>Mọi người</td></tr>
<tr><td>Khóa chương trình</td><td>Như nút KHÓA (dưới).</td><td>Mọi người</td></tr>
<tr><td>Thoát</td><td>Đóng màn hình quầy (dưới).</td><td>Mọi người</td></tr>
</table>

<p align="center"><img src="anh/h3-04.png" alt="Nút KHÓA và menu người trực"><br><sub>Hình 3.4 Nút KHÓA và menu người trực</sub></p>

Nhân viên muốn đổi mật khẩu của chính mình: vào Quản lý › Người dùng › Nhân viên, chọn dòng của mình, bấm **Sửa**.

### Giao ca, rời quầy: KHÓA

Bấm **KHÓA** (không hỏi lại): người đang trực được đăng xuất, quầy về hộp Đăng nhập để người ca sau đăng nhập bằng tài khoản của họ.

- Các máy đang chơi không bị ảnh hưởng; người sau tính tiền bình thường.
- Mỗi khoản thu ghi tên người thu, nên báo cáo lọc theo nhân viên được. Kzone không có thao tác "mở ca, kết ca" riêng; muốn xem số liệu của một ca, hãy chọn khoảng giờ của ca đó ở báo cáo (mục [11.6](11-tra-cuu-nhat-ky-va-bao-cao.md#116-thanh-lọc-khoảng-giờ-và-ca-qua-nửa-đêm)).
- Nhật ký máy chủ ghi lại mỗi lần đăng nhập, đăng xuất (vd "ADMIN đăng xuất", "NV01 đăng nhập").

> [!NOTE]
> **Thói quen tốt**
>
> Rời quầy dù chỉ ít phút cũng bấm KHÓA, để không ai dùng tài khoản của bạn.

### Thoát màn hình quầy

Chọn **Thoát** ở menu người trực (hoặc bấm nút đóng cửa sổ, <kbd>Alt</kbd>+<kbd>F4</kbd>). Quầy hỏi "Bạn có muốn tắt Kzone Billing Server?"; bấm **Có** để đóng.

Thoát chỉ đóng màn hình quầy. Dịch vụ nền trên máy chủ vẫn chạy, nên:

- máy đang chơi vẫn tính tiền; hội viên vẫn đăng nhập, nạp thẻ được; máy trả trước vẫn tự khóa khi hết giờ;
- khách vẫn gọi món, nhắn tin được; quầy thấy khi mở lại và đăng nhập;
- khoản phát sinh tại máy trạm (vd nạp thẻ) được ghi cho người trực gần nhất;
- hẹn giờ tắt máy, sao lưu theo lịch vẫn chạy.

Nếu màn hình quầy bị tắt ngang (do lỗi, hoặc bị đóng bằng Task Manager), dịch vụ tự mở lại quầy ở hộp Đăng nhập.

## 3.3 Bố cục màn hình

<p align="center"><img src="anh/h3-05.png" alt="Màn hình chính"><br><sub>Hình 3.5 Màn hình chính</sub></p>

<table>
<tr><th>Số</th><th>Vùng</th><th>Nội dung</th></tr>
<tr><td>1</td><td>Dải tiêu đề</td><td>Tên, phiên bản Kzone Billing; trạng thái nối với dịch vụ nền: "Đã kết nối", "Đang kết nối…", "Đang kết nối lại…"; nút thu nhỏ, phóng to, đóng.</td></tr>
<tr><td>2</td><td>Hàng tab</td><td>Máy trạm, Hội viên, Bán hàng (ba tab dùng nhiều trong ca, có phím <kbd>F2</kbd>, <kbd>F3</kbd>, <kbd>F4</kbd>), Quản lý, Tra cứu, Cài đặt. Tab Máy trạm có số tin nhắn chưa đọc.</td></tr>
<tr><td>3</td><td>Người trực</td><td>Nút KHÓA, tên và vai trò người trực, menu người trực (mục 3.2).</td></tr>
<tr><td>4–6</td><td>Vùng làm việc</td><td>Nội dung của tab đang chọn (bảng dưới).</td></tr>
<tr><td>7</td><td>Thanh trạng thái</td><td>Số liệu nhanh của quán (bảng dưới).</td></tr>
<tr><td>8</td><td>Sáng / Tối, cỡ chữ</td><td>Đổi nhanh giao diện Sáng hoặc Tối và cỡ chữ vừa (<b>A</b>) hoặc lớn (<b>A+</b>). Bấm là đổi và lưu ngay; cũng chỉnh được ở Cài đặt › Quầy › Hiển thị quầy (mục 12.1).</td></tr>
</table>

### Các tab

<table>
<tr><th>Tab</th><th>Gồm</th><th>Xem</th></tr>
<tr><td>Máy trạm</td><td>Thanh lệnh (ô tìm máy, người dùng, các nút theo máy đang chọn, nút ⋯ Thao tác khác, Mở máy trạm, Hiển thị: Chi tiết / Biểu tượng / sơ đồ phòng máy); lưới máy; bên phải là danh sách phụ: Tin nhắn, Danh sách dịch vụ chờ, Yêu cầu nạp tiền, Danh sách máy chờ tính tiền, Máy trạm còn nợ (thu gọn được).</td><td>chương 5, 9</td></tr>
<tr><td>Hội viên</td><td>Danh sách hội viên: thêm, sửa, nạp, tặng, chuyển, cho mượn tiền.</td><td>chương 6</td></tr>
<tr><td>Bán hàng</td><td>Bán thẻ Combo · Gọi dịch vụ · Phục vụ · Thanh toán · Bán thẻ nạp tiền.</td><td>chương 7, 8</td></tr>
<tr><td>Quản lý</td><td><b>Dịch vụ, kho</b>: Quản lý mặt hàng, Nhập kho, Điều chỉnh, Chốt kho. <b>Thẻ</b>: Thẻ Combo đã bán, Thẻ nạp tiền, Tạo hội viên tự động, In thẻ tài khoản tự động. <b>Giá</b>: Nhóm máy, Nhóm người dùng. <b>Khống chế</b>: Quản lý ứng dụng, Khống chế Website, Khống chế thời gian. <b>Người dùng</b>: Nhân viên, Phân quyền nhân viên, Quản lý thông tin khách vãng lai.</td><td>chương 4, 6, 7, 8, 10</td></tr>
<tr><td>Tra cứu</td><td><b>Nhật ký</b>: Giao dịch, Hệ thống, Dòng thời gian, Website, Chặn, Máy chủ. <b>Báo cáo</b>: Doanh thu, Sử dụng máy, Tặng, Hội viên, Công nợ, Kho.</td><td>chương 11</td></tr>
<tr><td>Cài đặt</td><td><b>Máy trạm</b>: Hẹn giờ, Chức năng hệ thống máy trạm, Các tiện ích điều khiển máy trạm, Thiết lập thông tin quảng cáo, Hình nền màn hình khóa, Đổi mật khẩu ADMIN cho các máy trạm. <b>Tính tiền</b>: Giá và làm tròn, Chuyển khoản. <b>Quầy</b>: Hiển thị quầy, Điều chỉnh màu, Thông tin phòng máy, Máy in. <b>Dữ liệu</b>: Sao lưu và khôi phục, Làm gọn dữ liệu.</td><td>chương 4, 9, 12</td></tr>
</table>

Trong tài liệu này, đường dẫn tới một mục được viết dạng **Tab › Khối › Mục**, vd Quản lý › Giá › Nhóm máy.

- **Mục mờ** là mục tài khoản của bạn không có quyền dùng (Người Quản Lý cấp quyền ở Quản lý › Người dùng › Phân quyền nhân viên). Khi bạn làm thao tác không đủ quyền, quầy báo "Bạn không có quyền thực hiện chức năng này."
- Ở trang Cài đặt, rời một mục khi còn ô chưa lưu thì quầy hỏi "Có thay đổi chưa lưu. Bỏ các thay đổi này?" (Bỏ thay đổi / Ở lại).
- Khi mất kết nối với dịch vụ nền, quầy hiện dải vàng "Mất kết nối với dịch vụ Kzone Billing. Số liệu dưới đây là của lúc mất kết nối; thao tác tạm khóa tới khi nối lại." Quầy tự kết nối lại; nếu mất lâu, xem [chương 14](14-cau-hoi-thuong-gap-xu-ly-su-co.md).

### Thanh trạng thái

<table>
<tr><th>Mục</th><th>Đếm gì</th></tr>
<tr><td>Số thành viên</td><td>Số hội viên (không tính nhân viên, không tính tài khoản đã xóa).</td></tr>
<tr><td>Số máy trạm</td><td>Số máy đang có trên lưới.</td></tr>
<tr><td>Đang sử dụng</td><td>Máy ở tình trạng Đang sử dụng, kể cả máy khách tạm khóa và máy đăng nhập quyền ADMIN.</td></tr>
<tr><td>Sẵn sàng</td><td>Máy bật, chưa có ai dùng.</td></tr>
<tr><td>Mất kết nối</td><td>Máy mất liên lạc (không tính máy Đã tắt máy, Không phản hồi).</td></tr>
<tr><td>Đã tắt máy</td><td>Máy đã tắt.</td></tr>
<tr><td>Tỉ Lệ</td><td>Đang sử dụng / Số máy trạm, làm tròn xuống phần trăm nguyên: 9 trên 10 máy là 90%, 1 trên 3 máy là 33%.</td></tr>
</table>

Máy ở tình trạng Cảnh báo, Không phản hồi chỉ được đếm vào Số máy trạm. Nếu chọn chữ tình trạng tiếng Anh (mục [12.2](12-cai-dat-du-lieu-va-an-toan.md#122-trạng-thái-máy-trạm)), các nhãn thành ONLINE, AVAILABLE, DISCONNECTED, POWERED OFF.

<p align="center"><img src="anh/h3-06.png" alt="Thanh trạng thái"><br><sub>Hình 3.6 Thanh trạng thái</sub></p>

## 3.4 Phím tắt

Tab Máy trạm và các trang danh sách có bảng phím tắt riêng; bấm <kbd>F1</kbd> để xem ngay trên màn hình.

<p align="center"><img src="anh/h3-07.png" alt="Bảng phím tắt của tab Máy trạm"><br><sub>Hình 3.7 Bảng phím tắt của tab Máy trạm</sub></p>

### Phím dùng ở mọi nơi

<table>
<tr><th>Phím</th><th>Việc</th></tr>
<tr><td><kbd>F2</kbd></td><td>Sang tab Máy trạm</td></tr>
<tr><td><kbd>F3</kbd></td><td>Sang tab Hội viên</td></tr>
<tr><td><kbd>F4</kbd></td><td>Sang tab Bán hàng</td></tr>
<tr><td><kbd>F1</kbd></td><td>Mở bảng phím tắt của trang (trang có bảng phím tắt)</td></tr>
<tr><td><kbd>Alt</kbd>+<kbd>F4</kbd></td><td>Thoát màn hình quầy (có hỏi lại)</td></tr>
</table>

### Tab Máy trạm

<table>
<tr><th>Phím</th><th>Việc</th></tr>
<tr><td><kbd>Ctrl</kbd>+<kbd>F</kbd></td><td>Tìm máy hoặc người dùng; trong ô tìm, <kbd>Enter</kbd> chọn máy đầu tiên tìm thấy, <kbd>Esc</kbd> xóa ô tìm</td></tr>
<tr><td><kbd>↑</kbd> <kbd>↓</kbd></td><td>Chọn máy trên, dưới. Ở cách xem Biểu tượng dùng cả <kbd>←</kbd> <kbd>→</kbd></td></tr>
<tr><td><kbd>Shift</kbd>+mũi tên, <kbd>Shift</kbd>+bấm chuột</td><td>Chọn một dải máy</td></tr>
<tr><td><kbd>Ctrl</kbd>+bấm chuột</td><td>Thêm hoặc bỏ một máy khỏi các máy đang chọn</td></tr>
<tr><td><kbd>Ctrl</kbd>+mũi tên, <kbd>Ctrl</kbd>+<kbd>Space</kbd></td><td>(Cách xem Biểu tượng) Dời ô đang đứng mà không đổi chọn; chọn hoặc bỏ ô đó</td></tr>
<tr><td><kbd>Ctrl</kbd>+<kbd>A</kbd></td><td>Chọn tất cả máy đang hiện</td></tr>
<tr><td><kbd>Enter</kbd></td><td>Như nhấp đúp vào máy: Đăng nhập (trả tiền sau) với máy trống; Tính tiền, Xem hóa đơn và thanh toán hoặc Ghi giờ Tính phí với máy đang dùng, tùy loại khách</td></tr>
<tr><td><kbd>F9</kbd></td><td>Tính tiền (trả sau) hoặc Xem hóa đơn và thanh toán (trả trước) các máy đang chọn</td></tr>
<tr><td><kbd>Shift</kbd>+<kbd>F10</kbd> hoặc phím Menu</td><td>Mở menu thao tác của máy đang chọn (như bấm chuột phải)</td></tr>
<tr><td><kbd>Esc</kbd></td><td>Đóng menu; bỏ chọn (bấm vào vùng trống của lưới cũng được)</td></tr>
</table>

### Trang danh sách

Áp dụng cho danh sách Hội viên, Nhân viên, Thẻ Combo đã bán, Nhóm máy, Nhóm người dùng. Trang Quản lý ứng dụng và Khống chế thời gian dùng được <kbd>Insert</kbd>, <kbd>Delete</kbd>.

<table>
<tr><th>Phím</th><th>Việc</th></tr>
<tr><td><kbd>Insert</kbd></td><td>Thêm</td></tr>
<tr><td><kbd>Enter</kbd> (hoặc nhấp đúp)</td><td>Sửa dòng đang chọn (Thẻ Combo đã bán: Xem thông tin)</td></tr>
<tr><td><kbd>Delete</kbd></td><td>Xóa dòng đang chọn</td></tr>
<tr><td><kbd>Ctrl</kbd>+<kbd>F</kbd></td><td>Tìm (Hội viên, Nhân viên, Thẻ Combo đã bán)</td></tr>
<tr><td><kbd>↑</kbd> <kbd>↓</kbd>, <kbd>Page Up</kbd> <kbd>Page Down</kbd>, <kbd>Home</kbd> <kbd>End</kbd></td><td>Chọn dòng trên, dưới; lật trang; về đầu, cuối danh sách</td></tr>
<tr><td><kbd>Shift</kbd>+<kbd>↑</kbd> <kbd>↓</kbd>, <kbd>Shift</kbd>/<kbd>Ctrl</kbd>+bấm chuột, <kbd>Ctrl</kbd>+<kbd>A</kbd></td><td>Chọn nhiều dòng (danh sách cho chọn nhiều: Hội viên, Nhân viên, Thẻ Combo đã bán)</td></tr>
<tr><td><kbd>Shift</kbd>+<kbd>F10</kbd> hoặc phím Menu</td><td>Mở menu thao tác của dòng đang chọn</td></tr>
<tr><td><kbd>Esc</kbd></td><td>Đóng menu; bỏ chọn</td></tr>
</table>

Bảng nào cũng đổi được bề rộng cột: đưa chuột vào mép phải của tiêu đề cột tới khi hiện vạch xanh rồi kéo. Nhấp đúp vào vạch thì cột vừa với chữ dài nhất đang hiện. Quầy nhớ bề rộng đã kéo của từng bảng; muốn trở lại như ban đầu, bấm chuột phải vào hàng tiêu đề, chọn **Bề rộng cột mặc định**. Bảng của báo cáo tự vừa nội dung nên không kéo.

### Hộp thoại

<table>
<tr><th>Phím</th><th>Việc</th></tr>
<tr><td><kbd>Enter</kbd></td><td>Bấm nút chính của hộp (Đồng ý, Lưu, Tính tiền…). Ở ô có nút riêng bên cạnh (vd ô thêm món, ô tìm) thì <kbd>Enter</kbd> bấm nút đó</td></tr>
<tr><td><kbd>Esc</kbd></td><td>Đóng hộp, không lưu (như nút Hủy, Đóng). Hộp Đăng nhập, Tạo tài khoản người quản lý không đóng bằng Esc</td></tr>
<tr><td><kbd>Tab</kbd>, <kbd>Shift</kbd>+<kbd>Tab</kbd></td><td>Sang ô sau, ô trước</td></tr>
</table>

### Sơ đồ phòng máy

<table>
<tr><th>Phím</th><th>Việc</th></tr>
<tr><td><kbd>F11</kbd></td><td>Bật, tắt toàn màn hình ở cửa sổ sơ đồ (chiếu lên tivi); <kbd>Esc</kbd> thoát toàn màn hình</td></tr>
<tr><td><kbd>Ctrl</kbd>+<kbd>Z</kbd>, <kbd>Ctrl</kbd>+<kbd>Y</kbd></td><td>Hoàn tác, làm lại khi sửa sơ đồ phòng máy</td></tr>
</table>

---

[← Chương 2. Cài đặt](02-cai-dat.md) · [Mục lục](README.md) · [Chương 4. Thiết lập ban đầu (làm một lần) →](04-thiet-lap-ban-dau-lam-mot-lan.md)
