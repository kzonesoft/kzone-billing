# Chương 5. Vận hành máy trạm hằng ngày

Mọi việc với khách đang ngồi máy đều làm ở tab **Máy trạm** (phím <kbd>F2</kbd>): mở máy cho khách, thu tiền, bán thêm giờ, đổi máy, xử lý máy tắt ngang. Ví dụ trong chương dùng giá khách vãng lai 3.000 đ/giờ và cách làm tròn mặc định (làm tròn trung bình, đơn vị 500 đ).

## 5.1 Đọc lưới máy

Trang Máy trạm có ba phần: **thanh lệnh** ở trên, **lưới máy** bên trái và **danh sách phụ** bên phải.

<p align="center"><img src="anh/h5-01.png" alt="Trang Máy trạm"><br><sub>Hình 5.1 Trang Máy trạm</sub></p>

### Hai cách xem: Chi tiết và Biểu tượng

Bấm nút **Hiển thị** ở bên phải thanh lệnh rồi chọn **Chi tiết** (dạng bảng, mặc định) hoặc **Biểu tượng** (mỗi máy một ô). Ở dạng Biểu tượng, mỗi ô ghi tên máy, tên người dùng (hoặc tình trạng khi máy trống) và thời gian đã dùng; máy trả sau hiện thêm số tiền, máy khác hiện thời gian còn lại.

<p align="center"><img src="anh/h5-02.png" alt="Lưới máy dạng Biểu tượng"><br><sub>Hình 5.2 Lưới máy dạng Biểu tượng</sub></p>

Dạng Chi tiết có các cột sau (bấm tiêu đề cột để sắp xếp):

<table>
<tr><th>Cột</th><th>Ý nghĩa</th></tr>
<tr><td>Tên máy</td><td>Tên máy tính của máy trạm. Sau tên có thể có dấu số tin nhắn chưa đọc và dấu chặn (số lần khách bị chặn ứng dụng, website trong phiên); bấm dấu để mở tin nhắn hoặc Nhật ký chặn của máy.</td></tr>
<tr><td>Tình trạng</td><td>Máy trống, đang dùng, mất kết nối… (bảng dưới).</td></tr>
<tr><td>Tên người dùng</td><td>Hội viên: tên đăng nhập. Khách vãng lai: tên máy. Máy đăng nhập quyền ADMIN hay người quản lý máy trạm: tên tài khoản quản lý máy trạm. Máy trống để trống.</td></tr>
<tr><td>Bắt đầu</td><td>Giờ khách bắt đầu phiên.</td></tr>
<tr><td>Đã dùng</td><td>Giờ:phút đã dùng.</td></tr>
<tr><td>Còn lại</td><td>Trả trước: thời gian còn lại của lần mua. Hội viên: thời gian tiền trong tài khoản còn dùng được. Trả sau: 999:00 trừ Đã dùng (trả sau không giới hạn giờ, trần 999 giờ).</td></tr>
<tr><td>Số tiền</td><td>Trả sau: số phải thu nếu tính tiền lúc này (đã cộng dịch vụ, phí chuyển đến và đã làm tròn), bằng số mặc định của hộp Tính tiền. Trả trước: tiền giờ phần đã dùng cộng dịch vụ, phí chuyển đến, đã làm tròn. Hội viên: số đã trừ thật của phiên, chưa làm tròn. Thẻ Combo: 0.</td></tr>
<tr><td>Ngày</td><td>Ngày bật máy trạm.</td></tr>
<tr><td>Phiên bản</td><td>Phiên bản phần mềm máy trạm.</td></tr>
<tr><td>Nhóm máy</td><td>Nhóm máy (quyết định giá).</td></tr>
<tr><td>Ghi chú</td><td>Câu hệ thống tự điền (mất liên lạc, cần nâng cấp…) rồi tới ghi chú của nhân viên (mục 9.4).</td></tr>
</table>

Ví dụ cột Số tiền: khách trả sau dùng 37 phút ở 3.000 đ/giờ, tiền giờ 1.850 đ, cột hiện 2.000 đ. Khách trả sau dùng 15 phút (750 đ) và gọi 2.400 đ dịch vụ: tổng 3.150 đ, cột hiện 3.000 đ.

### Tình trạng máy và màu

Chữ ở cột Tình trạng mặc định là tiếng Việt; muốn dùng chữ tiếng Anh (AVAILABLE, ONLINE…) thì đổi ở Cài đặt › Quầy › Hiển thị quầy › Trạng thái máy trạm. Màu mặc định dưới đây đổi được ở Cài đặt › Quầy › Điều chỉnh màu.

<table>
<tr><th>Chữ tiếng Việt</th><th>Chữ tiếng Anh</th><th>Nghĩa</th><th>Màu ô Tình trạng (mặc định)</th></tr>
<tr><td>Sẵn sàng</td><td>AVAILABLE</td><td>Máy bật, chưa có ai dùng.</td><td>Nền xanh lá nhạt, chữ xanh lá</td></tr>
<tr><td>Đang sử dụng</td><td>ONLINE</td><td>Máy có khách đang dùng.</td><td>Nền xanh nhạt, chữ xanh dương</td></tr>
<tr><td>Đang sử dụng (Khóa màn hình)</td><td>ONLINE (Khóa màn hình)</td><td>Khách tự khóa màn hình để đi đâu đó; phiên vẫn chạy, tiền vẫn tính.</td><td>Như Đang sử dụng</td></tr>
<tr><td>Đang sử dụng (máy ADMIN)</td><td>ONLINE</td><td>Máy đăng nhập quyền ADMIN hoặc người quản lý máy trạm; không tính tiền (mục 9.2).</td><td>Nền vàng, chữ đỏ</td></tr>
<tr><td>Cảnh báo</td><td>WARNING</td><td>Máy vẫn có thể đang dùng nhưng 15 giây không liên lạc được với máy chủ, hoặc giao diện máy trạm không chạy.</td><td>Màu cảnh báo, có biểu tượng tam giác</td></tr>
<tr><td>Không phản hồi</td><td>NOT RESPONDING</td><td>Máy còn trên mạng nhưng phần mềm máy trạm bị dừng, bị treo.</td><td>Như Cảnh báo</td></tr>
<tr><td>Mất kết nối</td><td>DISCONNECTED</td><td>Máy tắt hoặc mất liên lạc quá 60 giây.</td><td>Nền đỏ, chữ trắng</td></tr>
<tr><td>Đã tắt máy</td><td>POWERED OFF</td><td>Máy báo tắt Windows, hoặc quầy dò thấy máy đã tắt.</td><td>Như Mất kết nối</td></tr>
</table>

Máy Sẵn sàng hay Mất kết nối mà còn phiên khách vãng lai chưa thu tiền (**còn nợ**) được tô màu xanh lá riêng kèm biểu tượng còn nợ. Ngoài ô Tình trạng, lưới còn tô:

- **Ô Tên người dùng**: tím khi khách đang gọi món chưa được nhận (Gọi dịch vụ, có biểu tượng chuông), xanh ngọc khi có món đã nhận chưa thu tiền (Nợ dịch vụ), cam khi có phí chuyển từ máy khác chưa thu (Chuyển thanh toán). Hội viên chưa đủ 18 tuổi (theo ngày sinh trong tài khoản) có dấu "&lt;18".
- **Hội viên đã rời máy mà còn nợ**: hội viên kết thúc phiên (đăng xuất, hết tiền, quầy khóa máy, máy tắt…) khi còn món dịch vụ hay phí chuyển đến chưa thu thì máy họ ngồi sau cùng vẫn ghi tên đăng nhập của họ ở ô Tên người dùng và tô màu Nợ dịch vụ hoặc Chuyển thanh toán, để quầy không quên thu. Dấu này mất khi nợ đã thu hay hủy hết, hoặc khi hội viên đăng nhập lại (nợ được tô ở máy họ đang ngồi). Nếu có khách khác ngồi vào máy đó, dòng máy theo khách mới; nợ cũ vẫn thu ở hộp Dịch vụ của máy (mục [7.4](07-ban-hang-dich-vu-va-kho.md#74-gọi-dịch-vụ-hộ-khách)) hay hộp Trả nợ (mục [6.6](06-hoi-vien.md#66-cho-mượn-tiền-trả-nợ)). Khi khách mới dùng xong rời máy, lưới hiện theo khách mới đó: nợ của hội viên trước thôi hiện trên lưới, chỉ còn thu ở hộp Trả nợ hay Xem tất cả công nợ.
- **Cột Đã dùng, Còn lại**: màu riêng (mặc định nền hồng chữ đỏ cho Đã dùng, nền xanh nhạt chữ xanh dương cho Còn lại).

Tên máy giữ màu thường cả khi máy mất liên lạc; ô Tình trạng và câu ở cột Ghi chú cho biết máy đang thế nào.

### Chọn máy

- Bấm một máy để chọn; <kbd>Ctrl</kbd> + bấm để thêm hoặc bỏ một máy; <kbd>Shift</kbd> + bấm để chọn một dải; <kbd>Ctrl</kbd> <kbd>A</kbd> chọn mọi máy đang hiện.
- Gõ vào ô **Tìm máy, người dùng** (<kbd>Ctrl</kbd> <kbd>F</kbd>) để lọc; <kbd>Enter</kbd> chọn máy đầu tiên, <kbd>Esc</kbd> xóa ô tìm.
- Chọn đúng một máy hội viên đang chơi rồi nhấn <kbd>Ctrl</kbd> <kbd>C</kbd> để chép tên đăng nhập của hội viên, quầy báo "Đã sao chép tên hội viên …"; dán tên đó vào ô tìm ở trang Hội viên hay hộp nạp tiền cho nhanh. Máy không có phiên hội viên hoặc đang chọn nhiều máy thì phím này không làm gì; đang gõ trong ô nhập hay đang bôi đen chữ thì <kbd>Ctrl</kbd> <kbd>C</kbd> chép chữ như bình thường.
- Bấm vùng trống của lưới hoặc thanh lệnh (hay <kbd>Esc</kbd>) để bỏ chọn.

### Thanh lệnh

Đầu hàng là ô tìm; sau nó các nút thường dùng đứng cố định theo thứ tự, chỉ sáng khi hợp với máy đang chọn: **Đăng nhập (trả tiền trước)**, **Ghi giờ Tính phí**, **Dịch vụ**, **Đổi máy trạm**, **Đăng nhập (trả tiền sau)**, **Tính tiền** (với máy trả trước nút này thành **Xem hóa đơn và thanh toán**), rồi nút **⋯ Thao tác khác** mở menu đầy đủ. Bên phải có **Mở máy trạm** (mục [9.1](09-dieu-khien-may-tram.md#91-mở-máy-tắt-máy-khởi-động-lại)) và **Hiển thị**. Nút thiếu quyền không hiện.

### Nhấp đúp, phím tắt

Nhấp đúp một máy (hoặc chọn rồi bấm <kbd>Enter</kbd>) làm việc chính của máy đó:

<table>
<tr><th>Máy</th><th>Nhấp đúp làm</th></tr>
<tr><td>Sẵn sàng, không còn nợ</td><td>Đăng nhập (trả tiền sau)</td></tr>
<tr><td>Khách vãng lai trả sau</td><td>Tính tiền (chọn nhiều máy thì tính gom)</td></tr>
<tr><td>Khách vãng lai trả trước</td><td>Xem hóa đơn và thanh toán</td></tr>
<tr><td>Hội viên</td><td>Ghi giờ Tính phí (nạp thêm tiền)</td></tr>
<tr><td>Máy khác (Thẻ Combo, ADMIN, mất kết nối, Sẵn sàng còn nợ…)</td><td>Không làm gì</td></tr>
</table>

<table>
<tr><th>Phím</th><th>Việc</th></tr>
<tr><td><kbd>F1</kbd></td><td>Mở bảng phím tắt của trang</td></tr>
<tr><td><kbd>F9</kbd></td><td>Tính tiền (trả sau) hoặc Xem hóa đơn và thanh toán (trả trước) các máy đang chọn</td></tr>
<tr><td><kbd>Shift</kbd> <kbd>F10</kbd></td><td>Mở menu thao tác của máy đang chọn</td></tr>
<tr><td><kbd>↑</kbd> <kbd>↓</kbd> (dạng Biểu tượng thêm <kbd>←</kbd> <kbd>→</kbd>)</td><td>Chọn máy bên cạnh; giữ <kbd>Shift</kbd> để chọn dải</td></tr>
</table>

### Menu chuột phải

Bấm chuột phải lên một máy (hoặc lên một máy trong số các máy đang chọn) để mở menu. Đầu menu ghi tên máy, tình trạng và địa chỉ IP. Mục không hợp với máy đang chọn thì mờ; mục bạn không có quyền thì không hiện.

<p align="center"><img src="anh/h5-03.png" alt="Menu thao tác máy"><br><sub>Hình 5.3 Menu thao tác máy</sub></p>

<table>
<tr><th>Nhóm</th><th>Mục</th><th>Xem</th></tr>
<tr><td rowspan="2">Mở phiên</td><td>Đăng nhập (trả tiền sau), Đăng nhập (trả tiền trước)</td><td>Mục 5.2, 5.3</td></tr>
<tr><td>Chuyển sang trả tiền trước</td><td>Mục 5.2</td></tr>
<tr><td rowspan="2">Thu tiền</td><td>Tính tiền, Xem hóa đơn và thanh toán</td><td>Mục 5.2, 5.3</td></tr>
<tr><td>Thanh toán phí chuyển đến</td><td>Mục 5.6</td></tr>
<tr><td>Thêm giờ, tiền</td><td>Ghi giờ Tính phí, Ghi giờ Miễn phí, Cho mượn tiền</td><td>Mục 5.5</td></tr>
<tr><td rowspan="2">Trong phiên</td><td>Dịch vụ</td><td>Mục 7.4</td></tr>
<tr><td>Thông tin khách vãng lai</td><td>Mục 5.8</td></tr>
<tr><td rowspan="4">Phiên khác</td><td>Đăng nhập lại, Ngưng sử dụng (chờ tính tiền)</td><td>Mục 5.7</td></tr>
<tr><td>Đổi máy trạm, Đổi máy trạm ONLINE</td><td>Mục 5.6</td></tr>
<tr><td>Khóa máy trạm</td><td>Mục 9.2</td></tr>
<tr><td>Chuyển nhóm máy</td><td>Mục 5.6</td></tr>
<tr><td rowspan="4">Điều khiển</td><td>Điều khiển máy trạm › Xem các ứng dụng từ xa, Lấy màn hình máy trạm, Điều khiển từ xa, Điều chỉnh âm lượng</td><td>Mục 9.4, 9.5</td></tr>
<tr><td>Đăng nhập quyền ADMIN, Khởi động lại, Tắt máy, Tạm nghỉ, Đóng tất cả ứng dụng trên…</td><td>Mục 9.1, 9.2, 9.4</td></tr>
<tr><td>Giao tiếp, Ghi chú</td><td>Mục 9.3, 9.4</td></tr>
<tr><td>Nâng cấp phiên bản (chỉ Người Quản Lý)</td><td>Mục 9.6</td></tr>
<tr><td>Tra cứu</td><td>Hiển thị máy trạm › Nhật ký website máy trạm, Nhật ký chặn</td><td>Chương 11</td></tr>
</table>

Máy đang mất liên lạc chỉ còn các mục làm được mà không cần máy trả lời: mục kết thúc phiên theo loại khách (Tính tiền, Xem hóa đơn và thanh toán, Khóa máy trạm), Dịch vụ, Đổi máy trạm, Chuyển nhóm máy, Ghi chú. Máy khách vãng lai đã tắt, kể cả do quầy bấm Tắt máy hay hẹn giờ tắt, vẫn thu ngay trên dòng máy như khi khách tự tắt. Máy đã bật lại, đứng ở màn hình khóa (ô Tình trạng Sẵn sàng tô màu còn nợ) có thêm Đăng nhập lại và đăng nhập khách mới.

Bấm chuột phải vào **vùng trống** của lưới có ba nhóm: **Mở máy trạm**; **Ẩn các máy mất kết nối**, **Hiện lại N máy đã ẩn**; **Dòng thời gian**, **Nhật ký website**, **Nhật ký chặn** (mở mục đó của trang Tra cứu, mọi máy).

> [!NOTE]
> **Ẩn các máy mất kết nối**
>
> Mỗi lần mở quầy, các máy mất kết nối không có phiên được tự động ẩn. Máy tắt sau đó vẫn hiện: bấm **Ẩn các máy mất kết nối** để ẩn tiếp, các máy đã ẩn vẫn ẩn. Muốn xem lại, bấm **Hiện lại N máy đã ẩn** (N là số máy đang ẩn). Máy đã tắt mà còn phiên ADMIN hay người quản lý máy trạm (tên mặc định KZONE), không tính tiền, cũng được ẩn; máy bật lại thì hiện lại. Máy có phiên khác, máy còn món chưa thu, đơn gọi món còn chờ hay phí chuyển đến chưa thu, máy **Không phản hồi** (còn trên mạng mà không liên lạc với quầy) không bao giờ bị ẩn. Hai mục này cũng có trong menu Hiển thị.

### Danh sách phụ

Cột bên phải lưới gồm các danh sách dưới đây. Bấm một dòng để làm việc chính của dòng; chuột phải dòng để mở menu của dòng. Nút mũi tên ở đầu cột thu gọn hoặc mở lại cả cột.

<table>
<tr><th>Danh sách</th><th>Có gì</th><th>Bấm dòng</th><th>Chuột phải dòng</th></tr>
<tr><td>Tin nhắn</td><td>Máy có tin nhắn khách gửi mà quầy chưa đọc, số tin, tin mới nhất.</td><td>Mở hộp Giao tiếp của máy (mục 9.3)</td><td>—</td></tr>
<tr><td>Danh sách dịch vụ chờ</td><td>Máy có món khách gọi chưa được nhận; quầy có tiếng chuông khi khách gọi.</td><td>Mở hộp Dịch vụ của máy (mục 7.4)</td><td>—</td></tr>
<tr><td>Yêu cầu nạp tiền</td><td>Hội viên gửi yêu cầu nạp tiền từ máy trạm.</td><td>Mở hộp Nạp tiền (mục 5.9)</td><td>Nạp tiền, Từ chối</td></tr>
<tr><td>Danh sách máy chờ tính tiền</td><td>Phiên đã Ngưng sử dụng, chờ thu: tên máy, tổng tiền; chọn dòng để xem Bắt đầu, Kết thúc, Thời gian, các khoản phí.</td><td>Thanh toán (mở hộp Tính tiền)</td><td>Thanh Toán, Xem chi tiết và thanh toán, Chuyển tiền, Sử dụng tiếp</td></tr>
<tr><td>Máy trạm còn nợ</td><td>Phiên khách vãng lai (trả sau hay trả trước) đã rời máy vì khách khác vào máy đó mà chưa thu tiền (mục 5.10).</td><td>Thu tiền</td><td>Thu tiền</td></tr>
</table>

## 5.2 Khách vãng lai trả tiền sau

Khách vãng lai trả tiền sau chơi trước, về thì trả tiền theo thời gian đã dùng.

### Mở máy

1. Chọn máy Sẵn sàng (chọn nhiều máy nếu cả nhóm khách vào cùng lúc).
2. Bấm **Đăng nhập (trả tiền sau)** trên thanh lệnh, hoặc nhấp đúp máy. Máy được đăng nhập ngay, không mở hộp nào. Chọn từ hai máy trở lên thì quầy hỏi lại trước khi đăng nhập.
3. Máy trạm mở khóa, cột Đã dùng và Số tiền bắt đầu chạy.

### Tính tiền

1. Chọn máy (chọn nhiều máy để tính gom một lần cho cả nhóm khách), bấm **Tính tiền** hoặc <kbd>F9</kbd>.
2. Hộp **Tính tiền** hiện: phần **Sử dụng** (Người dùng, Thời gian, Thời gian phí, Dịch vụ phí), **Phí chuyển đến** (phí máy khác chuyển sang), **Tổng cộng** (Số tiền máy tính, Số tiền thực thu chữ lớn).
3. Chọn **Hình thức**: Tiền mặt (mặc định) hoặc Chuyển khoản (xem dưới).
4. Điền ô **Ghi chú** nếu cần, bấm **Chấp nhận**. Máy khóa lại và về Sẵn sàng.
5. Nếu quầy đã chọn máy in hóa đơn (Cài đặt › Quầy › Máy in), quầy hỏi "Bạn có muốn in hóa đơn?"; bấm **In** hoặc **Không**.

<p align="center"><img src="anh/h5-04.png" alt="Hộp Tính tiền"><br><sub>Hình 5.4 Hộp Tính tiền</sub></p>

**Số tiền máy tính và số tiền thực thu.** Số tiền máy tính là tổng chưa làm tròn; số thực thu là số đã làm tròn. Ví dụ dùng 37 phút: máy tính 1.850 đ, thực thu 2.000 đ. Tính gom nhiều máy thì mỗi máy làm tròn riêng rồi cộng lại; hộp có thêm bảng **Thông tin chi tiết các máy tính tiền** liệt kê từng máy.

**Sửa số tiền thực thu.** Bấm biểu tượng bút cạnh Số tiền thực thu (tính gom: bút ở từng dòng máy) để thu nhiều hơn hoặc giảm giá. Nút bút chỉ dùng được với người có quyền sửa số tiền thực thu; mỗi lần sửa được ghi vào nhật ký máy chủ với số cũ, số mới.

### Thu bằng chuyển khoản, mã QR

Chọn **Chuyển khoản** ở ô Hình thức. Nếu quán đã cài tài khoản nhận tiền (Cài đặt › Tính tiền › Chuyển khoản, mục [4.7](04-thiet-lap-ban-dau-lam-mot-lan.md#47-nhận-chuyển-khoản)), hộp hiện mã QR đúng số tiền và nội dung chuyển khoản để khách quét.

- Hộp giữ nguyên số tiền tại lúc hiện mã ("Số đã chốt lúc 21:30:15, giữ tới 21:35:15"): trong 5 phút, số này không tự tăng theo phút, để khớp với số khách đã chuyển.
- Nếu số tiền đổi trong lúc mã đang hiện, hộp hỏi "Số đã đổi: … Khách đã chuyển … chưa?" với hai nút **Đã chuyển** và **Chưa chuyển**; hỏi khách rồi bấm đúng nút.
- Chỉ bấm Chấp nhận khi đã thấy tiền về tài khoản của quán (xem ứng dụng ngân hàng của quán, không xem màn hình điện thoại của khách).
- Quán không nhận chuyển khoản thì không có mã, nhưng vẫn ghi được hình thức Chuyển khoản.

> [!NOTE]
> **Đối chiếu cuối ca**
>
> Hình thức và tài khoản nhận của mỗi lần thu được ghi vào Nhật ký giao dịch, lọc được theo từng tài khoản để đối chiếu với sao kê ngân hàng (mục [11.2](11-tra-cuu-nhat-ky-va-bao-cao.md#112-nhật-ký-giao-dịch)).

### Chuyển sang trả tiền trước

Khách đang trả sau muốn mua trọn một số giờ: chuột phải máy › **Chuyển sang trả tiền trước**. Hộp **Chuyển sang đăng nhập trả tiền trước** hiện Máy sử dụng, Loại đăng nhập, Thời gian đã dùng; nhập **Thời gian** hoặc **Số tiền** (ô kia tự quy đổi), chọn Hình thức, bấm **Đồng ý**.

- Số nhập là **tổng cho cả phiên**, phần đã dùng trừ vào. Ví dụ đã dùng 00:10, nhập 6.000 đ (02:00) thì còn lại 01:50. Số nhập không được nhỏ hơn thời gian đã dùng.
- Món dịch vụ chưa thu vẫn giữ, thu sau ở hóa đơn trả trước.
- Máy còn phí chuyển đến chưa thu thì phải thu phí đó trước (mục [5.6](#56-đổi-máy-chuyển-nhóm-chuyển-phí)).

## 5.3 Khách vãng lai trả tiền trước

Khách vãng lai trả tiền trước mua một số giờ; hết giờ máy tự khóa.

### Mở máy

1. Chọn một máy Sẵn sàng, bấm **Đăng nhập (trả tiền trước)**.
2. Hộp **Khách vãng lai đăng nhập trả tiền trước**: chọn ở ô **Chọn loại đăng nhập** (nhóm khách vãng lai kèm giá, vd "Khách vãng lai (3000)").
3. Nhập **Thời gian** hoặc **Số tiền**, ô kia tự quy đổi (ở 3.000 đ/giờ: 6.000 đ = 02:00; 2.000 đ = 00:40). Có thể bấm các nút mệnh giá cộng nhanh bên phải (mặc định **+5.000** … **+500.000**, đổi được ở mục [4.6](04-thiet-lap-ban-dau-lam-mot-lan.md#46-giá-thấp-nhất-làm-tròn-trần-một-lần-nhập-mệnh-giá-cộng-nhanh)): mỗi lần bấm cộng thêm vào số đang có; **Xóa** đưa về 0.
4. Chọn Hình thức (Tiền mặt, Chuyển khoản như mục [5.2](#52-khách-vãng-lai-trả-tiền-sau)), bấm **Đồng ý**. Quầy hỏi in hóa đơn nếu đã chọn máy in.

<p align="center"><img src="anh/h5-05.png" alt="Đăng nhập trả tiền trước"><br><sub>Hình 5.5 Đăng nhập trả tiền trước</sub></p>

> [!IMPORTANT]
> **Trần một lần nhập**
>
> Mỗi lần nhập không quá trần đặt ở Cài đặt › Tính tiền › Giá và làm tròn › Trần một lần nhập (mặc định 1.000.000 đ). Trần này chặn lỗi gõ thừa số 0.

### Mua thêm giờ

Chọn máy, bấm **Ghi giờ Tính phí** (mục [5.5](#55-ghi-giờ-cho-mượn-tiền)). Hết giờ mà khách chưa mua thêm thì máy tự khóa; quầy không cần làm gì.

### Khách về: hóa đơn trả trước, trả lại tiền thừa

1. Chọn máy, bấm **Xem hóa đơn và thanh toán** (hoặc <kbd>F9</kbd>).
2. Hộp **Hóa đơn (khách trả trước)** hiện: **Phí phát sinh** (Dịch vụ phí sử dụng, Thời gian phí chuyển đến, Dịch vụ phí chuyển đến) và **Tính tiền** (Số tiền đã trả trước, Thời gian phí sử dụng, Thời gian phí còn thừa, Tổng phí phát sinh), cuối cùng là **Số tiền trả lại khách** hoặc **Số tiền khách phải trả thêm**.
3. Bấm nút theo tình huống:  **Trả lại tiền**: thối lại cho khách số ở dòng Số tiền trả lại khách, kết thúc phiên. **Không trả lại**: kết thúc phiên, không thối tiền. Nếu có phí phát sinh, phí đó trừ vào phần còn thừa. **Thanh toán** (thay cho Trả lại tiền khi phí phát sinh lớn hơn hoặc bằng phần còn thừa): khách trả thêm số ở dòng Số tiền khách phải trả thêm.

<p align="center"><img src="anh/h5-06.png" alt="Hóa đơn trả tiền trước"><br><sub>Hình 5.6 Hóa đơn trả tiền trước</sub></p>

**Có trả lại tiền thừa hay không** là do Người Quản Lý chọn ở Cài đặt › Tính tiền › Giá và làm tròn › Giá tiền thấp nhất | Thiết lập thanh toán, ô **Trả lại tiền khi ngưng sử dụng** (mặc định tắt):

- **Tắt** (mặc định): khách về sớm thì phần giờ dư coi như mất; Thời gian phí sử dụng bằng toàn bộ số đã trả, trả lại 0 đ.
- **Bật**: trả lại = số đã trả − tiền giờ đã dùng (đã làm tròn). Ví dụ mua 6.000 đ, dùng 37 phút (1.850 đ, làm tròn 2.000 đ): trả lại 4.000 đ. Bấm bút cạnh Thời gian phí còn thừa để trả lại ít hơn (cần quyền sửa số tiền thực thu).

Dùng Khóa máy trạm (mục [9.2](09-dieu-khien-may-tram.md#92-khóa-máy-trạm-đăng-nhập-quyền-admin)) với máy trả trước cũng kết thúc phiên như khi bấm **Không trả lại**; món dịch vụ chưa thu vẫn giữ ở trạng thái chưa thu.

## 5.4 Hội viên đăng nhập tại máy

Hội viên tự đăng nhập trên màn hình khóa của máy trạm bằng tên và mật khẩu của mình; quầy không cần làm gì (cách khách đăng nhập: [chương 13](13-may-tram-nhin-tu-phia-khach.md)). Khách Thẻ Combo cũng đăng nhập ở đó ([chương 8](08-the-nap-tien-va-the-combo.md)).

- Trên lưới, cột Tên người dùng là tên đăng nhập của hội viên; Còn lại là thời gian số dư còn dùng được; Số tiền là số đã trừ của phiên.
- Tiền trừ dần từ tài khoản mỗi phút. Hết tiền thì máy tự khóa.
- Hội viên về thì tự bấm **Đăng xuất** ở máy trạm. Nếu khách quên, quầy chọn máy › **Khóa máy trạm** (mục [9.2](09-dieu-khien-may-tram.md#92-khóa-máy-trạm-đăng-nhập-quyền-admin)): kết quả như Đăng xuất.
- Hội viên muốn nạp thêm ngay tại máy: chọn máy › **Ghi giờ Tính phí** (mục [5.5](#55-ghi-giờ-cho-mượn-tiền)), hoặc khách gửi yêu cầu nạp tiền từ máy trạm (mục [5.9](#59-yêu-cầu-nạp-tiền-từ-máy-trạm)).
- Món hội viên gọi mà không thu tiền mặt ngay được thì thành nợ dịch vụ của tài khoản ([chương 7](07-ban-hang-dich-vu-va-kho.md)).

## 5.5 Ghi giờ, cho mượn tiền

### Ghi giờ Tính phí (mua thêm giờ, nạp thêm tiền)

Dùng cho máy khách trả trước và máy hội viên. Chọn máy › **Ghi giờ Tính phí**.

- **Máy trả trước**: hộp **Ghi thời gian phí**. Nhập Thời gian hoặc Số tiền (có nút mệnh giá cộng nhanh), xem **Thời gian còn lại** sau khi mua, chọn Hình thức, bấm **Đồng ý**. Quầy hỏi in hóa đơn như lúc đăng nhập.
- **Máy hội viên**: hộp **Nạp tiền (Hội viên Online)**, giống Nạp tiền ở tab Hội viên (mục [6.3](06-hoi-vien.md#63-nạp-tiền)): nhập 3.000 đ thì Thời gian 01:00, hộp hiện Thời gian còn lại và Số tiền còn lại sau khi nạp. Khuyến mãi nạp tiền được áp như nạp thường. Nếu hội viên đang có yêu cầu nạp tiền chờ xử lý thì hộp làm theo yêu cầu đó (mục [5.9](#59-yêu-cầu-nạp-tiền-từ-máy-trạm)).
- **Ghi nhầm**: nhập số âm để bớt. Ví dụ ở 3.000 đ/giờ nhập −600 đ thì bớt 00:12. Không bớt quá phần còn lại; quầy báo ngay khi nhập quá.

<p align="center"><img src="anh/h5-07.png" alt="Ghi giờ Tính phí"><br><sub>Hình 5.7 Ghi giờ Tính phí</sub></p>

### Ghi giờ Miễn phí (tặng giờ)

Chọn máy hội viên hoặc trả trước › **Ghi giờ Miễn phí**. Hộp **Ghi thời gian miễn phí**: nhập Thời gian cho (hoặc Số tiền cho) và Ghi chú, bấm **Đồng ý**. Chỉ nhân viên có quyền ghi giờ miễn phí mới làm được. Hộp này chỉ cộng, không bớt (muốn thu hồi tiền tặng nhầm cho hội viên, dùng Tặng tiền ở [chương 6](06-hoi-vien.md)). Giờ tặng của khách trả trước không đổi ra tiền khi trả lại tiền thừa. Máy trả sau không ghi giờ được.

### Cho mượn tiền

Hội viên đang chơi hết tiền mà chưa trả được: chọn máy hội viên › **Cho mượn tiền**. Hộp **Mượn tiền** hiện Công nợ hiện tại, Số tiền còn lại, Hạn mức tín dụng; nhập **Số tiền mượn** rồi bấm **Đồng ý**. Tổng nợ không được vượt hạn mức. Cần quyền cho mượn tiền. Khoản mượn thành công nợ của hội viên, trả ở tab Hội viên (mục [6.6](06-hoi-vien.md#66-cho-mượn-tiền-trả-nợ)).

## 5.6 Đổi máy, chuyển nhóm, chuyển phí

### Đổi máy trạm (sang máy trống)

Khách muốn đổi chỗ, hoặc máy đang dùng bị hỏng:

1. Chọn máy khách đang dùng, bấm **Đổi máy trạm**.
2. Hộp **Đổi máy trạm** liệt kê các máy Sẵn sàng (Máy, Địa chỉ IP); chọn **Máy đích**, bấm **Đồng ý**.
3. Máy cũ khóa và hiện tên máy mới để khách sang ngồi; phiên chạy tiếp ở máy mới.

- Dùng được với khách vãng lai, hội viên, Thẻ Combo (Thẻ Combo chỉ sang máy thuộc nhóm máy của loại combo).
- Trả sau: thời gian hai máy cộng lại; trả trước: giữ thời gian còn lại. Món chưa thu, phí chuyển đến đi theo khách sang máy mới; ghi chú của máy thì ở lại máy cũ.
- Không đổi được máy khách đang tự khóa màn hình.
- Máy cũ đang mất liên lạc vẫn đổi được: phần ở máy cũ tính tới lần cuối quầy còn nghe được máy.

<p align="center"><img src="anh/h5-08.png" alt="Đổi máy trạm"><br><sub>Hình 5.8 Đổi máy trạm</sub></p>

### Đổi máy trạm ONLINE (hoán đổi hai máy đang dùng)

Hai khách đang dùng muốn đổi chỗ cho nhau: chọn một máy › **Đổi máy trạm ONLINE**, chọn máy đang dùng còn lại trong hộp (cột Máy, Người dùng), bấm **Đồng ý**. Hai phiên đổi máy cho nhau, tiền của ai vẫn của người đó. Không áp với máy đang khóa màn hình. Cần quyền đổi máy trạm ONLINE. Hội viên không phải nhập lại mật khẩu khi đổi máy.

### Chuyển nhóm máy

Chọn một máy › **Chuyển nhóm máy**. Hộp **Cập nhật danh sách máy** có hai cột nhóm máy; chọn nhóm ở mỗi bên, chọn máy rồi dùng nút **&gt;**, **&gt;&gt;**, **&lt;**, **&lt;&lt;** để chuyển, bấm **Đồng ý**. Cần quyền chuyển máy giữa các nhóm. Máy đang có khách thì giá mới áp cho các phút từ lúc chuyển trở đi; phần đã dùng giữ giá cũ. Khách trả trước giữ một giá cả phiên.

### Chuyển phí sang máy khác

Một khách trả tiền cho cả nhóm bạn (ví dụ bạn ở máy MAY02 về trước, khách ở MAY05 trả hộ):

1. Mở **Tính tiền** của máy MAY02, bấm **Chuyển tiền** ở góc trái hộp.
2. Hộp **Chọn máy chuyển tiền** liệt kê máy đang dùng (Máy, Người dùng, Loại đăng nhập); chọn MAY05, bấm **Xác nhận**.
3. MAY02 kết thúc phiên, không thu gì. Thời gian phí và dịch vụ phí của MAY02 thành **Phí chuyển đến** ở MAY05 (ô Tên người dùng của MAY05 tô màu Chuyển thanh toán).

- Cần quyền chuyển tiền khách vãng lai. Máy nhận phải là máy khách vãng lai (trả sau, trả trước) hoặc máy hội viên đang dùng.
- Phiên đang ở Danh sách máy chờ tính tiền cũng chuyển được: chuột phải dòng › **Chuyển tiền**.
- Phí chuyển sang máy hội viên thành nợ của tài khoản hội viên.

### Thanh toán phí chuyển đến

Khi Tính tiền, máy nhận thu luôn phí chuyển đến cùng với tiền của chính máy đó. Muốn thu riêng trước: chọn máy › **Thanh toán phí chuyển đến**. Hộp hiện Người dùng, Thời gian phí, Dịch vụ phí, Tổng cộng; chọn Hình thức, bấm **Đồng ý**. Khoản này thu đúng số, không làm tròn; Tính tiền sau đó không thu lại.

## 5.7 Ngưng sử dụng, đăng nhập lại

### Ngưng sử dụng (chờ tính tiền)

Dùng khi nhiều khách trả sau cùng ra quầy một lúc: dừng tính giờ ngay để khách khỏi chờ, thu tiền sau.

1. Chọn một hay nhiều máy trả sau › **Ngưng sử dụng (chờ tính tiền)**, bấm **Ngưng sử dụng** ở câu hỏi xác nhận.
2. Máy đăng xuất, ngừng tính giờ và về Sẵn sàng (khách mới vào được ngay). Phiên thành một dòng ở **Danh sách máy chờ tính tiền**.
3. Bấm dòng đó để mở hộp Tính tiền và thu như mục [5.2](#52-khách-vãng-lai-trả-tiền-sau).

- Số phút chốt lúc ngưng, bỏ phút dở (2 phút 44 giây tính 2 phút). Thu muộn không tính thêm.
- Chỉ dùng cho máy khách vãng lai trả sau, và cần quyền ngưng sử dụng. Máy trả trước, hội viên không có mục này.
- Bấm nhầm: chuột phải dòng chờ › **Sử dụng tiếp**, chọn một máy trống trong hộp **Sử dụng tiếp** (cột Máy, Địa chỉ IP), bấm **Chọn**. Phiên chạy lại ở máy đó, cột Đã dùng đếm tiếp từ số phút đã chốt; khoảng ngưng không tính.

### Đăng nhập lại

Máy khách vãng lai (trả sau hay trả trước) bị tắt ngang rồi bật lại thường tự đăng nhập lại và chạy tiếp phiên cũ. Nếu Người Quản Lý đã tắt tùy chọn tự đăng nhập lại (mục [9.8](09-dieu-khien-may-tram.md#98-mật-khẩu-admin-máy-trạm-tiện-ích-quảng-cáo-hình-nền-khóa)), máy bật lại đứng ở màn hình khóa, ô Tình trạng Sẵn sàng tô màu còn nợ, và chờ quầy:

1. Hỏi đúng khách cũ đã ngồi vào lại.
2. Chọn máy › **Đăng nhập lại**, bấm **Đăng nhập lại** ở câu hỏi. Mục chỉ bật khi máy đã bật lại xong, phần mềm máy trạm đang chạy.
3. Phiên chạy tiếp từ thời gian lúc xảy ra sự cố; khoảng máy tắt không tính.

Nếu khách cũ đã về, thu tiền ngay trên dòng máy bằng **Tính tiền** (trả sau) hoặc **Xem hóa đơn và thanh toán** (trả trước), hoặc đăng nhập khách mới vào máy: phiên cũ chuyển sang Máy trạm còn nợ (mục [5.10](#510-máy-tắt-mất-liên-lạc-khi-đang-có-phiên)). Nếu đã có khách khác đăng nhập vào máy đó thì không dùng Đăng nhập lại được nữa.

## 5.8 Thông tin khách vãng lai

Ghi số căn cước, họ tên, địa chỉ của khách vãng lai đang dùng máy (khi cần theo quy định địa phương).

1. Chọn máy khách vãng lai đang dùng › **Thông tin khách vãng lai**.
2. Hộp **Nhập thông tin cho khách vãng lai**: nhập **Số CCCD** (hoặc số giấy tờ khác: thẻ sinh viên, học sinh…). Khách đã từng ghi thì bấm **Tìm** để điền sẵn Họ và tên, Địa chỉ.
3. Nhập **Họ và tên**, **Địa chỉ**, bấm **Đồng ý**, rồi xác nhận câu hỏi cập nhật thông tin.

- Ô **Danh sách khách vãng lai** (chỉ Người Quản Lý) mở bảng khách đã ghi; chọn một dòng để điền sẵn.
- Khách đã tự nhập thông tin ở máy trạm thì hộp điền sẵn.
- Sửa, xóa bản ghi cũ ở Quản lý › Người dùng › Quản lý thông tin khách vãng lai ([chương 6](06-hoi-vien.md)).

<p align="center"><img src="anh/h5-09.png" alt="Thông tin khách vãng lai"><br><sub>Hình 5.9 Thông tin khách vãng lai</sub></p>

## 5.9 Yêu cầu nạp tiền từ máy trạm

Hội viên đang chơi có thể bấm **Nạp tiền** trên bảng điều khiển của máy trạm, chọn số tiền và cách trả (Tiền mặt hay Chuyển khoản), rồi gửi yêu cầu. Chuyển khoản thì máy trạm hiện mã QR cho khách quét. Gửi yêu cầu chưa làm tài khoản được cộng tiền: quầy chỉ cộng khi đã nhận được tiền.

1. Quầy kêu chuông một lần, yêu cầu hiện ở danh sách phụ **Yêu cầu nạp tiền**: tài khoản, số tiền, máy, hình thức, giờ gửi, thời gian đã chờ (cũ nhất ở trên). Yêu cầu chờ quá 5 phút đổi màu để nhắc.
2. Kiểm tra tiền: Chuyển khoản thì xem tiền đã về tài khoản của quán; Tiền mặt thì nhận tiền từ khách (khách ra quầy hoặc nhân viên ra máy).
3. Bấm dòng yêu cầu. Hộp Nạp tiền mở ra, đã điền sẵn Số tiền, Hình thức và hiện mã QR đúng tài khoản khách đã quét.
4. Bấm **Đã nhận tiền** (Chuyển khoản) hoặc **Đã thu tiền** (Tiền mặt). Tiền vào tài khoản hội viên.

- Khách trả khác số hoặc khác cách: sửa Số tiền, Hình thức trước khi bấm; quầy hỏi lại để xác nhận.
- Không nhận được tiền: bấm **Từ chối** (hoặc chuột phải dòng › Từ chối) và xác nhận. Nếu khách tự hủy, quầy được báo và dòng yêu cầu biến mất.
- Khi hội viên có yêu cầu đang chờ, mọi lần nạp cho hội viên đó (ở tab Hội viên hay Ghi giờ Tính phí) đều gắn với yêu cầu đó. Muốn nạp khoản khác thì Từ chối yêu cầu trước. Quy tắc này chặn việc nạp hai lần cho cùng một khoản tiền.
- Khách cần mượn tiền thì Từ chối yêu cầu rồi dùng Cho mượn tiền (mục [5.5](#55-ghi-giờ-cho-mượn-tiền)).
- Bấm nhầm nút nhận tiền: sửa bằng nạp số âm như mọi lần nạp nhầm ([chương 6](06-hoi-vien.md)).

<p align="center"><img src="anh/h5-10.png" alt="Xử lý yêu cầu nạp tiền"><br><sub>Hình 5.10 Xử lý yêu cầu nạp tiền</sub></p>

## 5.10 Máy tắt, mất liên lạc khi đang có phiên

Thời gian của mọi phiên do máy chủ giữ, nên máy trạm tắt ngang, mất mạng hay máy quầy tắt đều không làm mất tiền. Nguyên tắc: **khách không trả tiền cho khoảng máy đã tắt**, nhưng **trả đủ cho khoảng máy vẫn chạy** dù quầy tạm không nghe được máy.

### Quầy thấy gì

- Máy không liên lạc 15 giây: **Cảnh báo**; 60 giây hoặc kết nối bị đóng: **Mất kết nối**. Cột Đã dùng, Số tiền dừng ở lần cuối quầy nghe được máy.
- Máy báo tắt Windows, hoặc quầy dò thấy máy đã tắt: **Đã tắt máy**.
- Máy còn trên mạng mà phần mềm máy trạm không trả lời: **Không phản hồi**, Ghi chú "Phần mềm máy trạm không phản hồi từ hh:mm, máy vẫn còn trên mạng". Máy đang có phiên thì quầy phát âm báo và hiện **dải cảnh báo** dưới hàng tab, ví dụ "MAY05 không phản hồi từ 10:05, máy vẫn đang bật. Hãy tới kiểm tra máy." Lúc này giờ chơi không được tính tiếp, có thể khách đã tắt phần mềm máy trạm. Dải tự mất khi máy nối lại, tắt hẳn hoặc đã tính tiền; bấm nút đóng ở cuối dải để ẩn.
- Sau 2 phút, cột Ghi chú ghi rõ: "Mất liên lạc từ hh:mm, chưa rõ máy tắt hay mất mạng" hoặc "Máy trạm đã đóng kết nối từ hh:mm".

### Tiền được tính ra sao

<table>
<tr><th>Tình huống</th><th>Khách vãng lai (trả sau, trả trước)</th><th>Hội viên, Thẻ Combo</th></tr>
<tr><td>Mất mạng ngắn, máy vẫn chạy rồi nối lại</td><td colspan="2">Phiên giữ nguyên, khoảng mất liên lạc vẫn tính (khách vẫn chơi). Ví dụ dùng thật 10 phút, trong đó mất mạng 5 phút 22 giây: tính 10 phút.</td></tr>
<tr><td>Máy tắt ngang rồi bật lại</td><td>Phiên giữ; khoảng máy tắt không tính. Máy tự đăng nhập lại và chạy tiếp (hoặc chờ quầy Đăng nhập lại, mục 5.7). Ví dụ dùng 2 phút 10 giây, tắt 8 phút 15 giây, dùng thêm 1 phút 13 giây: tính 3 phút. Trả trước không mất thời gian còn lại.</td><td>Phiên kết thúc ở lần cuối quầy nghe được máy, trừ như Đăng xuất; khách đăng nhập lại là phiên mới. Ví dụ dùng 2 phút 12 giây rồi tắt: trừ 3 phút.</td></tr>
<tr><td>Máy tắt hẳn, khách bỏ về</td><td>Thu trên dòng máy: Tính tiền (trả sau) hoặc Xem hóa đơn và thanh toán (trả trước). Khách trả trước về hẳn, không trả lại tiền thì <b>Khóa máy trạm</b> ngay cả khi máy đang tắt, để người sau bật máy không dùng tiếp giờ dư. Thời gian tính tới lần cuối quầy nghe được máy, dù thu muộn.</td><td>Giữ phiên tới khi quầy Khóa máy trạm hoặc khách đăng nhập máy khác; tính tới lần cuối nghe được máy.</td></tr>
</table>

Khi mở hộp Tính tiền của máy đang mất liên lạc, ô Ghi chú tự điền câu có giờ, như "Máy tắt lúc 21:15" hoặc "Mất liên lạc từ 21:15". Nếu khách thừa nhận vẫn chơi sau giờ đó (ví dụ mạng hỏng mà máy vẫn chạy), dùng nút sửa số tiền thực thu để thu đúng.

### Máy trạm còn nợ

Khách khác đã đăng nhập vào máy mà phiên khách vãng lai cũ chưa thu thì phiên cũ vào danh sách **Máy trạm còn nợ**. Máy tắt, kể cả do quầy bấm Tắt máy, hay máy đã bật lại chờ Đăng nhập lại thì phiên vẫn ở dòng máy, thu ngay trên dòng máy. Bấm dòng › **Thu tiền** để mở hộp Tính tiền (trả sau) hoặc hóa đơn trả trước; thời gian tính tới lần cuối quầy nghe được máy.

> [!NOTE]
> **Trả trước khi mất điện**
>
> Nếu máy chủ có UPS mà máy trạm mất điện, Người Quản Lý có thể bật ô **Trả lại tiền khi máy trạm mất kết nối (mất điện)** (cùng chỗ với ô Trả lại tiền khi ngưng sử dụng, mục [5.3](#53-khách-vãng-lai-trả-tiền-trước)) để thối lại phần giờ khách chưa dùng khi thu tiền máy chưa bật lại.

### Âm báo khách rời máy còn nợ

Khi khách tự tắt máy (hoặc máy tắt ngang) mà còn tiền giờ, dịch vụ hay phí chuyển đến chưa thu, quầy phát một âm riêng (trầm và dài hơn chuông gọi món) và hiện thông báo, ví dụ "MAY05 đã tắt máy: chưa thu tiền giờ, dịch vụ." Khi phiên kết thúc tại máy (hết giờ, khách đăng xuất) mà còn khoản chưa thu, câu là "… đã kết thúc phiên: …". Phiên kết thúc do chính quầy ra lệnh (Tính tiền, Tắt máy…) thì không báo. Còn món khách đã gọi mà quầy chưa nhận cũng được báo (kể cả khách Thẻ Combo); các món đó tự hủy theo phiên.

### Máy quầy tắt, mất điện

Máy trạm vẫn đếm giờ trong lúc máy quầy (dịch vụ máy chủ) tắt. Máy quầy chạy lại thì các máy trở lại Đang sử dụng với đúng giờ bắt đầu; khoảng máy quầy tắt được tính đủ, không tính trùng. Đóng màn hình quầy hay thoát quầy không làm dịch vụ máy chủ dừng ([chương 14](14-cau-hoi-thuong-gap-xu-ly-su-co.md)).

## 5.11 Xóa máy khỏi lưới

Máy đã bỏ hẳn (bán, đổi tên máy tính) vẫn nằm trên lưới ở trạng thái Mất kết nối. Để xóa:

1. Vào **Quản lý › Máy trạm › Danh sách máy** (chỉ Người Quản Lý xóa được). Ô chọn **Không bật từ 30 ngày** lọc nhanh các máy lâu không dùng; máy đã đổi tên có ghi chú **Cùng MAC với …** ở dòng tên cũ.
2. Chọn máy cần xóa, bấm **Xóa** và xác nhận. Máy mất nhóm máy, ghi chú và chỗ trên sơ đồ; máy còn dùng mà bật lại thì hiện ở nhóm Mặc định và tính theo giá nhóm đó.

Lịch sử phiên, nhật ký của máy vẫn được giữ theo tên máy. Máy đã xóa mà kết nối lại thì hiện như máy mới. Đổi tên máy tính của máy trạm cũng làm máy hiện như máy mới; xóa dòng tên cũ theo cách trên.

## 5.12 Cửa sổ Sơ đồ phòng máy

Sơ đồ phòng máy là cửa sổ thứ hai của quầy để chiếu lên tivi cho khách, lễ tân xem máy nào trống. Cửa sổ chỉ để xem: không có tên khách, tiền, menu phiên.

- Mở: nút **Hiển thị** › **Mở sơ đồ phòng máy**. Kéo cửa sổ sang màn hình tivi, chuột phải › **Toàn màn hình** (<kbd>F11</kbd>).
- Mỗi máy tô theo ba trạng thái, số đếm ở đầu cửa sổ: **Trống** (máy không có phiên, kể cả máy đã tắt: khách bật lên là dùng), **Đang dùng** (có phiên, kể cả chờ tính tiền, mất liên lạc), **Sắp trống** (trả trước, hội viên, Thẻ Combo còn 5 phút trở xuống, có nhãn số phút còn lại, ví dụ 5′).
- Cạnh tên mỗi khu là số máy trống của khu; hết máy trống thì hiện số máy sắp trống, không còn thì "hết chỗ". Có nhiều tầng thì tầng đang không xem cũng kèm câu này, bấm tên tầng để xem.
- Chuột phải trên cửa sổ: **Xoay 90°**, **Xoay 180°**, **Tầng** và **Tự chuyển tầng** (khi có nhiều tầng), **Toàn màn hình**.
- Khi quầy khóa, đang ở hộp đăng nhập hay mất kết nối với dịch vụ, cửa sổ hiện "Tạm dừng" và ngừng cập nhật.

<p align="center"><img src="anh/h5-11.png" alt="Sơ đồ phòng máy trên tivi"><br><sub>Hình 5.11 Sơ đồ phòng máy trên tivi</sub></p>

### Xếp sơ đồ (Người Quản Lý)

Hiển thị › **Sửa sơ đồ phòng máy** mở trang Sửa sơ đồ. Cột trái là các máy chưa có chỗ: bấm một máy để đặt vào chỗ trống, hoặc kéo vào sơ đồ. Thêm khu, dãy bàn, chữ, mốc để vẽ phòng; kéo khu hay dãy bàn thì máy trên đó đi theo, kéo ra ngoài sơ đồ để bỏ. Thêm tầng nếu quán có nhiều tầng. Bấm **Lưu sơ đồ**. Sơ đồ chỉ đổi cách hiển thị, không đổi tên máy, nhóm máy hay giá. Ô **Tự mở sơ đồ khi khởi động quầy** lưu riêng cho máy quầy đang dùng.

---

[← Chương 4. Thiết lập ban đầu (làm một lần)](04-thiet-lap-ban-dau-lam-mot-lan.md) · [Mục lục](README.md) · [Chương 6. Hội viên →](06-hoi-vien.md)
