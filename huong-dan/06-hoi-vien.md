# Chương 6. Hội viên

Hội viên là khách có tài khoản riêng (tên đăng nhập, mật khẩu) và tiền trong tài khoản. Hội viên tự đăng nhập ở màn hình khóa máy trạm; tiền trong tài khoản trừ dần theo phút chơi. Chương này hướng dẫn tạo, sửa hội viên và mọi thao tác tiền của tài khoản: nạp, tặng, chuyển, cho mượn, trả nợ.

> [!NOTE]
> **Tài khoản giữ tiền, không giữ giờ**
>
> Tài khoản lưu số tiền. Thời gian còn lại hiện ở quầy và máy trạm chỉ là số quy đổi theo giá giờ. Ví dụ hội viên có 10.000 đ, giá 3.000 đ/giờ thì thời gian còn lại là 03:20. Khi giá thay đổi (sang khung giờ khác, nhóm máy khác), thời gian quy đổi thay đổi theo, còn số tiền giữ nguyên.

## 6.1 Danh sách hội viên

Bấm tab **Hội viên** (phím <kbd>F3</kbd>). Danh sách xếp hội viên mới tạo lên đầu.

<p align="center"><img src="anh/h6-01.png" alt="Danh sách hội viên"><br><sub>Hình 6.1 Danh sách hội viên</sub></p>

<table>
<tr><th>Cột</th><th>Nghĩa</th></tr>
<tr><td>Tên đăng nhập</td><td>Tên hội viên gõ ở màn hình khóa. Luôn hiện chữ hoa.</td></tr>
<tr><td>Tên, Họ, Tên đệm</td><td>Thông tin cá nhân.</td></tr>
<tr><td>Số tiền còn lại</td><td>Tiền còn trong tài khoản. Dòng 0 đ hiện mờ.</td></tr>
<tr><td>Nhóm người dùng</td><td>Nhóm quyết định giá giờ của hội viên (xem mục 4.3).</td></tr>
<tr><td>Số CCCD, Điện thoại</td><td>Chỉ người có quyền xem thông tin liên hệ của hội viên mới thấy; người khác thấy cột trống.</td></tr>
</table>

Bấm tiêu đề một cột để sắp xếp cả danh sách theo cột đó.

### Tìm hội viên

- Gõ tên đăng nhập, họ tên, số CCCD hay số điện thoại vào ô tìm (<kbd>Ctrl</kbd>+<kbd>F</kbd>). Danh sách lọc ngay khi gõ. Nhân viên không được xem số CCCD, điện thoại thì không tìm được theo hai số đó.
- Gõ một phần là đủ, không phân biệt hoa thường. Họ tên không cần gõ dấu: gõ "nguyen" thấy "NGUYỄN".
- **Tìm nâng cao**: lọc theo số tiền đã nạp (tối thiểu, tối đa, trong khoảng ngày) và số tiền còn lại. Kết quả thêm cột Số tiền đã nạp. Bấm **Bỏ lọc** để về cả danh sách.

### Menu chuột phải

Bấm chuột phải lên một dòng (hoặc chọn dòng rồi bấm <kbd>Shift</kbd>+<kbd>F10</kbd>):

<table>
<tr><th>Mục</th><th>Dùng để</th></tr>
<tr><td>Thêm, Sửa, Xóa</td><td>Mục 6.2, 6.8. Phím tắt: <kbd>Insert</kbd>, <kbd>Enter</kbd> (hoặc nhấp đúp), <kbd>Delete</kbd>.</td></tr>
<tr><td>Nạp tiền, Tặng tiền, Chuyển tiền, Cho mượn tiền, Trả nợ</td><td>Mục 6.3 đến 6.6.</td></tr>
<tr><td>Tìm nâng cao, Dọn dẹp hội viên</td><td>Lọc hội viên; xóa hàng loạt hội viên lâu không dùng (mục 6.8).</td></tr>
<tr><td>Nhật ký người dùng</td><td>Mỗi lần hội viên dùng máy là một dòng, gồm máy, giờ bắt đầu, giờ kết thúc, thời gian và số tiền đã dùng.</td></tr>
<tr><td>Nhật ký nạp tiền</td><td>Các lần nạp thật của hội viên: nạp tại quầy, nạp thẻ (không gồm tiền tặng, khuyến mãi, tiền mượn, tiền chuyển). Lọc theo thời điểm và loại, có tổng tiền.</td></tr>
<tr><td>Làm mới</td><td>Tải lại danh sách.</td></tr>
</table>

Mục bị mờ là mục bạn chưa được cấp quyền (xem mục [4.8](04-thiet-lap-ban-dau-lam-mot-lan.md#48-nhân-viên-và-phân-quyền)).

## 6.2 Thêm, sửa hội viên

Bấm **Thêm** (<kbd>Insert</kbd>) để mở hộp **Chi tiết hội viên**. Muốn sửa, chọn dòng rồi bấm **Sửa** (<kbd>Enter</kbd>, hoặc nhấp đúp).

<p align="center"><img src="anh/h6-02.png" alt="Hộp Chi tiết hội viên"><br><sub>Hình 6.2 Hộp Chi tiết hội viên</sub></p>

<table>
<tr><th>Ô</th><th>Cách dùng</th></tr>
<tr><td>Thông tin cá nhân</td><td>Họ, Tên đệm, Tên, Ngày sinh, Điện thoại, Số CCCD, Email, Địa chỉ, Tỉnh/Thành phố, Quận/Huyện, Ghi chú. Không bắt buộc. Họ, Tên tự chuyển thành chữ hoa.</td></tr>
<tr><td>Tên đăng nhập</td><td>Bắt buộc. Tối đa 30 ký tự, chỉ gồm chữ không dấu, chữ số và dấu "-". Không trùng tài khoản khác (không phân biệt hoa thường).</td></tr>
<tr><td>Mật khẩu</td><td>Bắt buộc khi thêm. Khi sửa, để trống là giữ mật khẩu cũ.</td></tr>
<tr><td>Ngày ghi</td><td>Mặc định hôm nay.</td></tr>
<tr><td>Ngày hết hạn</td><td>Để trống là không hết hạn. Hội viên vẫn đăng nhập được trong ngày hết hạn; từ ngày hôm sau thì không.</td></tr>
<tr><td>Nhóm</td><td>Nhóm người dùng loại Hội viên, quyết định giá giờ. Mặc định "Hội viên".</td></tr>
<tr><td>Khống chế TG</td><td>Khung giờ hội viên được dùng máy (xem mục 10.3). Mặc định không khống chế.</td></tr>
<tr><td>Cho phép sử dụng</td><td>Bỏ tích là khóa tài khoản: hội viên không đăng nhập được, màn hình khóa báo "Bạn hãy đi gặp người quản lý!".</td></tr>
</table>

Bấm **Thêm**. Hộp không đóng mà chuyển sang chế độ sửa, nên bạn nạp tiền ngay được bằng nút **Nạp tiền** trong khối **Các khoản**. Sửa xong bấm **Cập nhật**.

### Mật khẩu hội viên

- Thêm hội viên mà để trống ô Mật khẩu thì phần mềm báo "Mật khẩu không được để trống."
- Quầy đặt mật khẩu tùy ý, một ký tự vẫn được. Nếu mật khẩu dễ đoán (như 1234, 1111, trùng tên đăng nhập, dưới 4 ký tự), khi đăng nhập ở máy trạm hội viên sẽ được nhắc đổi mật khẩu (mục [13.5](13-may-tram-nhin-tu-phia-khach.md#135-mật-khẩu-yếu-đổi-mật-khẩu-hộp-khách-hàng)).
- Hội viên cũ chưa có mật khẩu (dữ liệu từ trước) sẽ không đăng nhập được máy trạm (máy báo "Mật khẩu không đúng!") cho tới khi quầy đặt mật khẩu cho họ.

### Khối Các khoản

<table>
<tr><th>Khoản</th><th>Nghĩa</th></tr>
<tr><td>Hạn mức tín dụng</td><td>Số nợ tối đa được mượn (đặt trong hộp Mượn tiền, mục 6.6).</td></tr>
<tr><td>Công nợ</td><td>Tiền hội viên đang mượn, chưa trả.</td></tr>
<tr><td>Số tiền đã nạp</td><td>Tổng tiền đã nạp (gồm cả tiền mượn).</td></tr>
<tr><td>Số tiền đã dùng</td><td>Tiền đã trừ do dùng máy.</td></tr>
<tr><td>Số tiền được tặng</td><td>Tổng tiền tặng, kể cả khuyến mãi nạp tiền.</td></tr>
<tr><td>Số tiền chuyển</td><td>Tổng tiền đã chuyển cho hội viên khác.</td></tr>
<tr><td>Số tiền còn lại</td><td>Tiền đang có trong tài khoản. Tiền nạp và tiền tặng gộp chung một khoản.</td></tr>
</table>

### Sửa khi hội viên đang dùng máy

- Đổi tên đăng nhập: cột Tên người dùng ở quầy và bảng điều khiển máy trạm đổi ngay.
- Bỏ tích Cho phép sử dụng, hay đổi Ngày hết hạn thành hôm qua: phiên đang chạy tiếp tục và vẫn trừ tiền; chỉ lần đăng nhập sau bị chặn. Muốn dừng ngay thì khóa máy đó từ tab Máy trạm.

> [!NOTE]
> **Quyền khi sửa**
>
> Mỗi phần của hộp cần quyền riêng: tên đăng nhập, mật khẩu, thông tin cá nhân, nhóm. Nhân viên thiếu quyền thì ô đó bị khóa. Đổi mật khẩu, đổi tên đăng nhập của hội viên được ghi vào Nhật ký máy chủ.

## 6.3 Nạp tiền

Bấm chuột phải vào dòng hội viên › **Nạp tiền**, hoặc bấm nút **Nạp tiền** trong hộp Chi tiết hội viên. Mọi nhân viên đều nạp được.

<p align="center"><img src="anh/h6-03.png" alt="Hộp Nạp tiền"><br><sub>Hình 6.3 Hộp Nạp tiền</sub></p>

1. Nhập **Số tiền**, hoặc nhập **Thời gian** (ô kia tự quy đổi theo giá). Có thể bấm các nút mệnh giá cộng nhanh (mặc định **+5.000** … **+500.000**, đổi được ở mục [4.6](04-thiet-lap-ban-dau-lam-mot-lan.md#46-giá-thấp-nhất-làm-tròn-trần-một-lần-nhập-mệnh-giá-cộng-nhanh)) để cộng dồn; **Xóa** đưa ô về 0.
2. Chọn **Hình thức**: Tiền mặt hoặc Chuyển khoản. Chọn Chuyển khoản thì hộp hiện mã QR của tài khoản ngân hàng quán (nếu đã cài, mục [4.7](04-thiet-lap-ban-dau-lam-mot-lan.md#47-nhận-chuyển-khoản)) để khách quét.
3. Bấm **Đồng ý**.

Hộp mở cho hội viên đang chơi (từ tab Máy trạm) có tiêu đề "Nạp tiền (Hội viên Online)"; cách dùng như trên.

> [!IMPORTANT]
> **Chuyển khoản: kiểm tiền đã về rồi mới bấm**
>
> Chỉ bấm Đồng ý khi tiền đã về tài khoản của quán (xem trên ứng dụng ngân hàng của quán), đừng dựa vào màn hình điện thoại khách đưa ra.

### Khuyến mãi nạp tiền tự áp

Nếu nhóm Hội viên đang bật khuyến mãi nạp tiền (mục [4.4](04-thiet-lap-ban-dau-lam-mot-lan.md#44-giá-theo-khung-giờ-và-khuyến-mãi)), mỗi lần nạp sẽ tự được tặng thêm. Phần mềm không hỏi lại; số tiền tặng và số dư mới hiện trong câu báo ở góc màn hình, ví dụ "Đã nạp 60.000 ₫ cho hội viên KT01, khuyến mãi tặng thêm 10.000 ₫. Số dư 80.000 ₫".

Ví dụ chính sách tặng ngay: mức 20.000 đ tặng 2.000 đ, mức 50.000 đ tặng 10.000 đ. Phần mềm xét mức cao nhất trước, mỗi mức được tính lặp lại nhiều lần:

<table>
<tr><th>Nạp</th><th>Được tặng</th></tr>
<tr><td>60.000 đ</td><td>10.000 đ (một mức 50.000; 10.000 còn lại chưa đủ mức 20.000)</td></tr>
<tr><td>70.000 đ</td><td>12.000 đ (50.000 + 20.000)</td></tr>
<tr><td>120.000 đ</td><td>22.000 đ (2 × 50.000 + 20.000)</td></tr>
</table>

Khuyến mãi áp dụng khi nạp tại quầy, khi ghi giờ tính phí của hội viên và khi nạp thẻ ở máy trạm; không áp dụng cho tặng tiền, tiền mượn, tiền chuyển giữa hội viên, tài khoản tạo tự động. Tiền khuyến mãi không tính vào doanh thu.

### Nạp nhầm: nhập số âm

Nạp nhầm thì mở lại hộp Nạp tiền và nhập **số âm** (ví dụ −50.000) để trừ lại. Chọn đúng hình thức của lần nạp nhầm; nếu là Chuyển khoản thì chọn tài khoản đã nhận tiền. Cần quyền **Nhập tiền âm**.

- Không trừ quá số tiền còn lại: hộp báo ngay dưới ô, ví dụ "Không được trừ quá số tiền còn lại (4,845 đồng)."
- Không trừ quá số tiền đã nạp: báo "Số tiền rút lớn hơn tiền nạp".
- Số âm không lấy lại tiền khuyến mãi đã tặng. Muốn thu lại khuyến mãi của lần nạp nhầm, dùng Tặng tiền số âm (mục [6.4](#64-tặng-tiền-thu-hồi-tiền-tặng)).
- Hội viên đang chơi mà số dư sau khi trừ không đủ cho phút đang chạy thì máy khóa ngay.

### Yêu cầu nạp tiền từ máy trạm

Hội viên đang chơi có thể gửi yêu cầu nạp tiền từ máy trạm (mục [13.7](13-may-tram-nhin-tu-phia-khach.md#137-yêu-cầu-nạp-tiền-chuyển-khoản-bằng-mã-qr)). Quầy nghe chuông và thấy yêu cầu ở danh sách phụ **Yêu cầu nạp tiền** dưới lưới máy (Tài khoản, Máy, Số tiền, Hình thức, Thời điểm, Đã chờ).

1. Bấm dòng yêu cầu. Hộp Nạp tiền mở, điền sẵn số tiền và hình thức khách chọn; yêu cầu Chuyển khoản hiện đúng mã QR khách đã quét.
2. Kiểm tiền: chuyển khoản thì xem tiền đã về tài khoản quán; tiền mặt thì cầm tiền.
3. Bấm **Đã nhận tiền** (chuyển khoản) hoặc **Đã thu tiền** (tiền mặt). Nếu khách trả số tiền khác hoặc theo hình thức khác, sửa Số tiền, Hình thức trước khi bấm; phần mềm sẽ hỏi lại để xác nhận.
4. Không nhận yêu cầu thì bấm **Từ chối**.

Khi hội viên đang có yêu cầu chờ, mở Nạp tiền theo cách thông thường cũng ra hộp của yêu cầu đó. Muốn nạp khoản khác, hãy Từ chối yêu cầu trước. Yêu cầu không tự hết hạn.

## 6.4 Tặng tiền, thu hồi tiền tặng

Bấm chuột phải vào dòng hội viên › **Tặng tiền**. Cần quyền **Ghi giờ miễn phí**.

1. Nhập **Số tiền cho** (hoặc **Thời gian cho**).
2. Ghi lý do ở ô **Ghi chú** nếu cần.
3. Bấm **Đồng ý**.

Tiền tặng cộng vào Số tiền còn lại và Số tiền được tặng. Tặng tiền không có hình thức thu, không vào doanh thu, không kèm khuyến mãi.

### Thu hồi tiền tặng nhầm

1. Mở hộp Tặng tiền, nhập **số âm** ở ô Số tiền cho (ô Thời gian cho không nhận số âm).
2. Ghi lý do ở ô Ghi chú. Ô này bắt buộc: để trống thì hộp báo "Nhập lý do thu hồi." và không cho bấm Đồng ý.
3. Bấm Đồng ý.

Hộp hiện số **Có thể thu hồi**, tức phần tiền tặng chưa dùng, chưa chuyển đi. Tiền khách tự nạp không bao giờ bị thu hồi theo cách này. Ví dụ: hội viên chưa nạp, được tặng 70.000 đ, đã chơi hết 250 đ thì thu hồi được tối đa 69.750 đ.

> [!IMPORTANT]
> **Khuyến mãi tích lũy**
>
> Nếu quán dùng khuyến mãi kiểu tích lũy, phần mềm không lấy lại tiền đã tặng khi bạn sửa một lần nạp nhầm. Thay vào đó, lần nạp số âm được trừ khỏi số tích lũy, nên các lần nạp sau chưa được tặng cho tới khi tích lũy vượt lại mức cũ.

## 6.5 Chuyển tiền giữa hai hội viên

Bấm chuột phải vào dòng của hội viên chuyển tiền › **Chuyển tiền**. Cần quyền **Chuyển tiền hội viên**.

<p align="center"><img src="anh/h6-04.png" alt="Chuyển tiền"><br><sub>Hình 6.4 Chuyển tiền</sub></p>

1. Chọn **Đến tài khoản** (hội viên nhận).
2. Nhập **Số tiền chuyển**.
3. Bấm **Đồng ý**.

- Chuyển theo số tiền, không theo giờ. Có thể chuyển bất kỳ phần nào của Số tiền còn lại, kể cả tiền tặng và tiền mượn; công nợ mượn vẫn thuộc về người chuyển.
- Không chuyển quá số tiền còn lại ("Số tiền chuyển không được vượt quá số tiền còn lại."), không chuyển số âm, không chuyển cho chính mình.
- Người nhận không được khuyến mãi nạp tiền. Người nhận đang chơi thì bảng điều khiển máy trạm cập nhật ngay.
- Nếu người chuyển đang chơi mà số tiền còn lại không đủ cho phút đang chạy thì máy khóa ngay.

## 6.6 Cho mượn tiền, trả nợ

### Cho mượn tiền

Bấm chuột phải vào dòng hội viên › **Cho mượn tiền** (hội viên đang chơi: cho mượn từ tab Máy trạm, mục [5.5](05-van-hanh-may-tram-hang-ngay.md#55-ghi-giờ-cho-mượn-tiền)). Hộp **Mượn tiền** có:

- **Hạn mức tín dụng**: tổng nợ tối đa hội viên được mượn. Mặc định 0, nên lần đầu phải đặt hạn mức trước khi cho mượn.
- **Số tiền mượn**: số cho mượn lần này. Công nợ cũ cộng số mượn không được vượt hạn mức; vượt thì báo "Tiền nợ không được vượt quá hạn mức tín dụng (20,000 VNĐ)."

Tiền mượn cộng vào Số tiền còn lại và Công nợ; không được khuyến mãi. Muốn chặn hội viên mượn thêm, hạ Hạn mức tín dụng xuống (được phép thấp hơn số đang nợ) và để Số tiền mượn là 0.

### Trả nợ

Bấm chuột phải vào dòng hội viên › **Trả nợ**.

- Nếu chỉ có nợ mượn, phần mềm mở hộp **Trả tiền**. Nhập **Số tiền trả** (trả một phần hay đúng bằng nợ đều được, không trả quá nợ), chọn Hình thức, bấm Đồng ý. Số dư tài khoản không đổi vì khách trả bằng tiền mặt hay chuyển khoản.
- Nếu có thêm nợ dịch vụ hoặc phí chuyển đến, phần mềm mở hộp **Trả nợ**, hiện Tổng nợ, Công nợ, Phí chuyển đến (nút Thanh toán), Nợ dịch vụ và Danh sách dịch vụ nợ. Mỗi loại nợ trả riêng: trả công nợ bằng ô Số tiền trả và nút Trả nợ; chọn món trong danh sách rồi bấm Thanh toán, Hủy bỏ hoặc Cấn trừ.

Hội viên rời máy mà còn nợ dịch vụ hay phí chuyển đến thì lưới máy giữ tên họ ở máy họ ngồi sau cùng (mục [5.1](05-van-hanh-may-tram-hang-ngay.md#51-đọc-lưới-máy)), tới khi nợ được thu hay hủy hết ở bất kỳ chỗ nào: hộp Trả nợ, hộp Dịch vụ của máy (mục [7.4](07-ban-hang-dich-vu-va-kho.md#74-gọi-dịch-vụ-hộ-khách)) hay Xem tất cả công nợ, hoặc tới khi có khách khác dùng xong máy đó (lưới luôn hiện theo người dùng máy sau cùng).

> [!NOTE]
> **Cấn trừ**
>
> Cấn trừ là trả món dịch vụ bằng tiền trong tài khoản hội viên. Chỉ làm được khi hội viên không còn nợ mượn, tổng tiền đã nạp và số tiền còn lại đều đủ tiền món. Hội viên chỉ có tiền tặng thì không cấn trừ được.

## 6.7 Đổi mật khẩu, hội viên quên mật khẩu

- Hội viên tự đổi mật khẩu ở máy trạm khi đang chơi: nút Khách hàng › tab Đổi mật khẩu (mục [13.5](13-may-tram-nhin-tu-phia-khach.md#135-mật-khẩu-yếu-đổi-mật-khẩu-hộp-khách-hàng)). Phải nhập đúng mật khẩu cũ.
- Hội viên **quên mật khẩu**: quầy kiểm tra đúng người (ví dụ đối chiếu số CCCD trong hộp), mở **Sửa** hội viên, nhập mật khẩu mới vào ô **Mật khẩu**, bấm Cập nhật. Không cần mật khẩu cũ. Lần đổi này được ghi vào Nhật ký máy chủ.
- Hội viên không tự đổi được tên đăng nhập; đổi tên do quầy làm ở hộp Chi tiết hội viên.

## 6.8 Xóa, dọn dẹp hội viên

Chọn một hay nhiều dòng, bấm **Xóa** (<kbd>Delete</kbd>). Cần quyền **Xóa hội viên/Dọn dẹp hội viên**.

- Hội viên còn tiền vẫn xóa được. Xóa là ẩn khỏi danh sách; số dư và giao dịch cũ vẫn giữ trong nhật ký, báo cáo.
- Hội viên còn nợ mượn, nợ dịch vụ hoặc phí chuyển đến chưa thu thì không xóa được; thu nợ trước (mục [6.6](#66-cho-mượn-tiền-trả-nợ)).
- Hội viên đang chơi: xóa thì phiên kết thúc như khi khóa máy (trừ đủ tiền tới lúc đó), máy về màn hình khóa.
- Hội viên có yêu cầu nạp chuyển khoản đang chờ: câu hỏi xác nhận xóa sẽ nhắc điều này. Nếu khách đã chuyển tiền, hãy nạp tiền cho khách trước khi xóa.
- Có thể tạo lại hội viên trùng tên với hội viên đã xóa, nhưng đó là tài khoản mới, số dư 0.

### Dọn dẹp hội viên

Bấm chuột phải vào danh sách › **Dọn dẹp hội viên** để tìm và xóa bớt hội viên lâu không dùng.

1. Đặt điều kiện: không dùng máy sau ngày (mặc định 6 tháng trước), tiền tối đa trong tài khoản (mặc định 1.000 đ), Công nợ (Không nợ, Có nợ, Tất cả). Bấm **Tìm kiếm**.
2. Tích các dòng muốn xóa rồi bấm **Xóa**, hoặc **Xóa tất cả** (mọi trang của kết quả).

Dòng còn nợ tô đỏ. Nếu trong các dòng đã chọn có hội viên còn nợ thì phần mềm không xóa dòng nào.

## 6.9 Tạo hội viên tự động, in thẻ tài khoản tự động

Chức năng này tạo sẵn hàng loạt tài khoản có tiền và in ra thẻ giấy để bán. Chỉ Người Quản Lý dùng được. Vào **Quản lý › Thẻ › Tạo hội viên tự động**.

<p align="center"><img src="anh/h6-05.png" alt="Tạo hội viên tự động"><br><sub>Hình 6.5 Tạo hội viên tự động</sub></p>

<table>
<tr><th>Ô</th><th>Cách dùng</th></tr>
<tr><td>Tên bắt đầu, Bắt đầu từ, Đến</td><td>Tên tài khoản = Tên bắt đầu + số. Ví dụ TT, từ 1 đến 10 → TT001 … TT010. Số bắt đầu phải nhỏ hơn số kết thúc; tối đa 1.000 tài khoản một lần.</td></tr>
<tr><td>Thuộc nhóm, Khống chế TG</td><td>Như hộp Chi tiết hội viên.</td></tr>
<tr><td>Giá trị</td><td>Tiền có sẵn trong mỗi tài khoản. Giá trị 0 là tài khoản trống.</td></tr>
<tr><td>Hình thức</td><td>Cách quán thu tiền bán các thẻ này.</td></tr>
<tr><td>Ngày hết hạn</td><td>Để trống: không hết hạn.</td></tr>
<tr><td>Ghi chú</td><td>In trên thẻ.</td></tr>
<tr><td>Tên tập tin, Mở tập tin</td><td>Tập tin danh sách tài khoản và mật khẩu, dùng để in lại sau.</td></tr>
<tr><td>Mẫu giấy, Có thông tin phòng máy</td><td>In khổ A4 (hai thẻ một hàng) hoặc máy in nhiệt POS 58; chọn có in kèm tên phòng máy hay không.</td></tr>
</table>

1. Điền các ô, bấm **Tạo**. Phần mềm hỏi lại số tài khoản và tổng tiền, ví dụ "Tạo 10 tài khoản từ TT001 đến TT010, mỗi tài khoản 50.000 ₫ (tổng 500.000 ₫)?". Bấm Tạo.
2. Hộp hiện số tài khoản đã tạo. Bấm **Lưu tập tin** để lưu danh sách (nên lưu), rồi **In** để in thẻ. Mỗi thẻ in Tên đăng nhập, Mật khẩu (6 chữ số), Mệnh giá, Hạn sử dụng, Ghi chú.

> [!IMPORTANT]
> **Mật khẩu chỉ có một lần**
>
> Mật khẩu chỉ hiện trong hộp này. Đóng hộp mà chưa lưu tập tin hay chưa in thì không xem lại được; khi đó phải đặt lại mật khẩu từng tài khoản trong Chi tiết hội viên.

Giá trị của tài khoản tự động được tính là tiền nạp vào lúc tạo, ghi tên người tạo, và không được khuyến mãi nạp tiền.

### In lại thẻ từ tập tin

**Quản lý › Thẻ › In thẻ tài khoản tự động**: bấm **Chọn tập tin…**, chọn tập tin đã lưu lúc tạo, nhập ghi chú, chọn Mẫu giấy, bấm **In**. Tập tin sai dạng thì báo "Tập tin không đúng định dạng tài khoản tự động." và không in.

---

[← Chương 5. Vận hành máy trạm hằng ngày](05-van-hanh-may-tram-hang-ngay.md) · [Mục lục](README.md) · [Chương 7. Bán hàng, dịch vụ và kho →](07-ban-hang-dich-vu-va-kho.md)
