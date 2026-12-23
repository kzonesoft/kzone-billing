# Chương 8. Thẻ nạp tiền và Thẻ Combo

Kzone Billing có hai loại thẻ bán cho khách:

<table>
<tr><th></th><th>Thẻ nạp tiền</th><th>Thẻ Combo</th></tr>
<tr><td>Là gì</td><td>Mã số in trên thẻ giấy; hội viên nhập mã ở máy trạm để cộng tiền vào tài khoản của mình.</td><td>Gói giờ chơi giá cố định; mỗi thẻ là một tài khoản riêng (tên, mật khẩu in trên phiếu).</td></tr>
<tr><td>Ai dùng</td><td>Hội viên đã có tài khoản.</td><td>Bất kỳ khách nào cầm phiếu.</td></tr>
<tr><td>Dùng khi nào, ở đâu</td><td>Cho tới hạn sử dụng của thẻ.</td><td>Trong thời hạn của thẻ, trong khung giờ của combo, tại nhóm máy của combo.</td></tr>
<tr><td>Doanh thu</td><td colspan="2">Tính lúc bán thẻ, thuộc loại thời gian phí.</td></tr>
</table>

## 8.1 Thẻ nạp tiền: cách chạy

1. Người Quản Lý **tạo thẻ** theo lô và in ra giấy (mục [8.2](#82-tạo-và-in-thẻ-nạp-tiền)). Thẻ mới có tình trạng **Chưa nạp**.
2. Nhân viên **bán thẻ** cho khách theo ID in trên thẻ (mục [8.4](#84-bán-thẻ-nạp-tiền)). Thẻ thành **Đã bán**; doanh thu ghi lúc này.
3. Hội viên **nạp thẻ** ở máy trạm (mục [8.5](#85-hội-viên-nạp-thẻ-ở-máy-trạm)). Tiền cộng vào tài khoản, thẻ thành **Đã nạp**.

> [!IMPORTANT]
> **Thẻ chưa bán không nạp được**
>
> Thẻ in xong mà chưa qua bước Bán thẻ nạp tiền thì khách nạp sẽ bị báo "Thẻ này chưa được bán, hãy liên hệ quầy.". Nhờ vậy, thẻ bị lấy mất khỏi quầy trước khi bán cũng không nạp thành tiền được. Nhớ bán thẻ trên phần mềm mỗi lần giao thẻ cho khách.

## 8.2 Tạo và in thẻ nạp tiền

Chỉ Người Quản Lý làm được việc này. Vào **Quản lý › Thẻ › Thẻ nạp tiền**, bấm **Tạo thẻ**.

<p align="center"><img src="anh/h8-01.png" alt="Tạo thẻ nạp tiền"><br><sub>Hình 8.1 Tạo thẻ nạp tiền</sub></p>

<table>
<tr><th>Ô</th><th>Cách dùng</th></tr>
<tr><td>Số lượng</td><td>Số thẻ của lô, từ 1 tới 1.000.</td></tr>
<tr><td>Mệnh giá</td><td>Chọn trong danh sách: 10.000, 20.000, 30.000, 50.000 (mặc định), 100.000, 200.000, 300.000, 500.000 đ.</td></tr>
<tr><td>Ngày hết hạn</td><td>Mặc định 6 tháng sau. Để trống là không hết hạn.</td></tr>
<tr><td>Tên tập tin</td><td>Tập tin lưu danh sách mã của lô, dùng để in lại.</td></tr>
<tr><td>Ghi chú</td><td>In trên thẻ; nên ghi tên nhân viên phụ trách lô.</td></tr>
<tr><td>Mẫu giấy, Có thông tin phòng máy</td><td>A4 (hai thẻ một hàng) hoặc máy in nhiệt POS 58; chọn có in kèm tên phòng máy hay không.</td></tr>
</table>

1. Điền các ô, bấm **Tạo thẻ**.
2. Hộp báo số thẻ đã tạo. Bấm **Lưu tập tin** để lưu danh sách mã, rồi **In**.

Mỗi thẻ in tiêu đề "THẺ NẠP TIỀN", ID, Mã thẻ (dạng XXXX-XXXX-XXXX), Mệnh giá, Hạn sử dụng, Thời điểm tạo, Ghi chú. Khuyến mãi nạp tiền của hội viên (nếu có) tự áp khi hội viên nạp thẻ.

### In lại một lô thẻ

Bấm **In thẻ**, **Chọn tập tin…** (tập tin đã lưu lúc tạo), nhập ghi chú, chọn Mẫu giấy, bấm **In**.

## 8.3 Danh sách thẻ nạp tiền

**Quản lý › Thẻ › Thẻ nạp tiền** là danh sách mọi thẻ, thẻ mới nhất trên cùng.

<p align="center"><img src="anh/h8-02.png" alt="Danh sách thẻ nạp tiền"><br><sub>Hình 8.2 Danh sách thẻ nạp tiền</sub></p>

- Tìm một thẻ: gõ số vào ô **ID** ở đầu hàng, danh sách lọc ngay khi gõ; xóa ô để hiện lại mọi thẻ.
- Lọc: **Ngày** (Tất cả, Tạo thẻ, Nạp thẻ, Hết hạn) cùng Từ – Đến; **Tình trạng** (Tất cả, Chưa nạp, Đã bán, Đã nạp, Khóa). Bấm **Xem**.
- Cột: ID, Mã thẻ, Mệnh giá, Ngày tạo, Giờ tạo, Hạn sử dụng, Tình trạng, Ngày nạp, Giờ nạp, Người nạp (hội viên đã nạp), Ghi chú.
- **Xóa toàn bộ**: xóa các thẻ đã nạp và thẻ chưa nạp đã hết hạn trong danh sách đang xem. Thẻ chưa nạp còn hạn (kể cả đã bán) vẫn được giữ. Doanh thu bán thẻ, giao dịch nạp thẻ cũ không đổi.

> [!IMPORTANT]
> **Giữ kín trang này**
>
> Cột Mã thẻ hiện đủ mã. Ai mở được trang này là thấy mã của thẻ chưa nạp, nên trang chỉ dành cho Người Quản Lý.

## 8.4 Bán thẻ nạp tiền

Vào **Bán hàng › Bán thẻ nạp tiền**.

<p align="center"><img src="anh/h8-03.png" alt="Bán thẻ nạp tiền"><br><sub>Hình 8.3 Bán thẻ nạp tiền</sub></p>

1. Gõ **ID thẻ** in trên các thẻ giao cho khách: từng ID cách nhau dấu phẩy, hoặc khoảng ID của một lô. Ví dụ **12-20, 25** là 10 thẻ.
2. Bấm **Xem**. Bảng hiện mỗi mệnh giá một dòng (Số lượng, Thành tiền) và Tổng tiền. Đổi ô ID thì phải bấm Xem lần nữa.
3. Chọn **Hình thức** (Tiền mặt, Chuyển khoản), bấm **Thanh toán**, xác nhận.

Chỉ bán được thẻ chưa bán, còn hạn. Chỉ cần một ID không bán được (không có, đã bán, đã nạp, hết hạn) là phần mềm báo "Có thẻ không bán được (không có, đã bán, đã nạp hoặc hết hạn). Hãy kiểm tra lại ID thẻ." và không bán thẻ nào. Doanh thu bán thẻ thuộc loại thời gian phí.

## 8.5 Hội viên nạp thẻ ở máy trạm

Hội viên nạp thẻ được ở hai chỗ: màn hình khóa (chọn thẻ **Nạp thẻ** của hộp Đăng nhập, mục [13.3](13-may-tram-nhin-tu-phia-khach.md#133-nạp-thẻ-tại-màn-hình-khóa)), hoặc khi đang chơi (nút Khách hàng › tab Nạp thẻ). Nhập Tên đăng nhập và Mã thẻ (ba ô, dán cả mã cũng được), bấm **Nạp tiền**. Nạp xong máy báo, ví dụ "Nạp thẻ thành công: +50.000 vào tài khoản HV03.".

- Khuyến mãi nạp tiền của hội viên được áp như khi nạp ở quầy.
- Tiền nạp thẻ không tính lại vào doanh thu (đã tính lúc bán thẻ); chỉ hiện ở Nhật ký nạp tiền của hội viên và báo cáo Nạp tiền hội viên.
- **Chống dò mã**: một máy nhập sai mã 5 lần liên tiếp thì chức năng nạp thẻ của máy đó khóa 15 phút; câu báo có giờ mở khóa. Gõ sai dạng mã (thiếu ký tự, ký tự lạ) thì máy báo ngay, không tính lần sai.

<table>
<tr><th>Câu báo ở máy trạm</th><th>Nghĩa, cách xử lý</th></tr>
<tr><td>Mã thẻ không đúng. Còn n lần thử.</td><td>Không có thẻ mã này. Khách gõ lại cho đúng.</td></tr>
<tr><td>Thẻ này đã được nạp.</td><td>Thẻ đã dùng rồi. Tra ở danh sách thẻ (cột Người nạp).</td></tr>
<tr><td>Thẻ này đã hết hạn sử dụng.</td><td>Quá Hạn sử dụng in trên thẻ.</td></tr>
<tr><td>Thẻ này chưa được bán, hãy liên hệ quầy.</td><td>Quầy quên bán thẻ trên phần mềm: bán thẻ (mục 8.4) rồi cho khách nạp lại.</td></tr>
<tr><td>Tên đăng nhập không đúng!</td><td>Tên này không phải hội viên còn dùng được (không có, đã xóa, bị khóa, hết hạn). Không tính lần sai.</td></tr>
<tr><td>Chức năng nạp thẻ của máy này đang bị khóa tới hh:mm.</td><td>Máy đã sai 5 lần; chờ tới giờ đó hoặc nạp ở máy khác.</td></tr>
</table>

## 8.6 Thẻ Combo: cách chạy

Thẻ Combo là gói giờ chơi bán trước với giá cố định. Gói chỉ dùng được trong một khung giờ mỗi ngày, ở một số nhóm máy, và có thể kèm món tặng. Thẻ Combo giúp kéo khách vào giờ vắng (đêm, ngày nghỉ), bán bớt hàng tồn, và quán không cần người tính tiền vì khách đã trả tiền khi mua thẻ.

Ví dụ: loại "Combo Đêm" giá 50.000 đ, khung 22 giờ – 7 giờ, Số ngày 1, nhóm máy Mặc định, tặng 1 Sting.

1. Người Quản Lý tạo **loại combo** (mục [8.7](#87-thiết-lập-loại-combo)).
2. Nhân viên **bán thẻ** (mục [8.8](#88-bán-thẻ-combo)). Khách trả tiền ngay. Mỗi thẻ là một tài khoản riêng có mật khẩu, thuộc nhóm người dùng "Thẻ Combo". Nhân viên in phiếu đưa khách (mục [8.9](#89-in-phiếu-thẻ-combo)).
3. Khách **đăng nhập máy trạm** bằng tên và mật khẩu trên phiếu (mục [8.11](#811-khách-dùng-thẻ-combo-ở-máy-trạm)). Máy không tính tiền giờ.

> [!NOTE]
> **Không thu tiền giờ**
>
> Tài khoản combo không bị trừ tiền, kể cả khi nhóm người dùng "Thẻ Combo" có giá khác 0. Giá của nhóm này chỉ dùng để ghi số tiền giờ tương ứng vào nhật ký phiên, phục vụ báo cáo giờ dùng.

## 8.7 Thiết lập loại combo

Vào **Bán hàng › Bán thẻ Combo** (tab đầu, mở sẵn khi vào Bán hàng). Khung **Loại Thẻ Combo** bên trái là lưới ô, mỗi ô một loại: tên, giá, giờ, số ngày, "có món tặng" nếu có.

- Thêm loại: bấm ô cuối **Thêm**.
- Sửa, xóa loại: bấm nút **⋯** trên ô › **Sửa** hoặc **Xóa**.

Ba việc này cần quyền Thêm, Sửa, Xóa thẻ combo; bán thẻ thì không cần quyền.

<p align="center"><img src="anh/h8-04.png" alt="Hộp thiết lập loại combo"><br><sub>Hình 8.4 Hộp thiết lập loại combo</sub></p>

<table>
<tr><th>Ô</th><th>Cách dùng</th></tr>
<tr><td>Tên Combo</td><td>Bắt buộc, tối đa 50 ký tự, không trùng loại khác. Tên tài khoản của thẻ lấy từ tên này (bỏ dấu, viết hoa, chỉ giữ chữ và số): "Combo Đêm" → COMBODEM.</td></tr>
<tr><td>Giá bán</td><td>Giá một thẻ, từ 0 tới 9.999.999 đ.</td></tr>
<tr><td>Thời gian sử dụng từ, Đến</td><td>Khung giờ mỗi ngày, theo giờ tròn. Giờ Đến nhỏ hơn giờ Từ nghĩa là qua đêm (22 – 7). Từ và Đến không được bằng nhau.</td></tr>
<tr><td>Số ngày</td><td>Thẻ dùng được trong bao nhiêu ngày (1 tới 30). Mỗi ngày dùng trong khung giờ trên.</td></tr>
<tr><td>Nhóm máy</td><td>Chọn nhóm rồi bấm <b>Thêm</b>; thêm được nhiều nhóm. Bắt buộc ít nhất một nhóm. Thẻ chỉ đăng nhập được ở máy thuộc các nhóm này.</td></tr>
<tr><td>Danh sách dịch vụ tặng kèm</td><td>Chọn món, nhập số lượng (1 tới 999), bấm <b>Thêm</b>. Không bắt buộc.</td></tr>
</table>

Bấm **Đồng ý** để lưu. Các lỗi thường gặp:

- Đã chọn một nhóm máy hay một món ở ô chọn mà quên bấm Thêm: phần mềm không lưu và nhắc bấm Thêm (hoặc chọn "—" để bỏ).
- Chưa có nhóm máy nào: "Vui lòng nhập nhóm máy.".
- Tên đã có: "Combo '…' đã tồn tại.".

> [!IMPORTANT]
> **Sửa, xóa loại không đổi thẻ đã bán**
>
> Thẻ đã bán giữ nguyên thời hạn và khung giờ lúc bán; riêng nhóm máy thì theo loại hiện tại. Xóa loại combo chỉ làm loại đó biến khỏi lưới: thẻ đã bán vẫn đăng nhập được, vẫn có ở danh sách Thẻ Combo đã bán và báo cáo.

Món tặng là dịch vụ trong danh mục; món đang là quà tặng của một loại combo thì không xóa được khỏi danh mục.

## 8.8 Bán Thẻ Combo

<p align="center"><img src="anh/h8-05.png" alt="Bán Thẻ Combo"><br><sub>Hình 8.5 Bán Thẻ Combo</sub></p>

1. Nhập **Số lượng** thẻ (1 tới 100).
2. Bấm ô loại combo. Danh sách bên phải thêm số thẻ đó, tiêu đề "Chờ bán: N thẻ". Có thể bấm nhiều ô, nhiều loại; danh sách cộng dồn. Bấm nhầm thì bấm nút **−** trên ô (hoặc chuột phải ô) để bớt 1 thẻ của loại đó.
3. Kiểm danh sách: tên tài khoản và thời hạn lúc này chỉ là dự kiến; tổng tiền hiện dưới ô Số lượng.
4. Chọn **Hình thức** (Tiền mặt, Chuyển khoản). Muốn in phiếu ngay thì tích **In từ máy**.
5. Bấm **Bán**, xác nhận ("Bạn có chắc muốn bán N thẻ combo, tổng …?"). Tiêu đề danh sách đổi thành "Đã bán: N thẻ", cột Mật khẩu hiện mật khẩu từng thẻ.

**Xóa danh sách** bỏ cả danh sách chờ. Mỗi lần bán tối đa 100 thẻ.

### Mỗi thẻ gồm

<table>
<tr><th>Mục</th><th>Giải thích</th></tr>
<tr><td>Tài khoản Combo</td><td>Tên của loại (bỏ dấu, viết hoa) nối số thứ tự tăng dần, ví dụ COMBODEM111, COMBODEM112. Tên loại tận cùng bằng số thì có dấu "-" xen giữa (loại "VIP 2" → VIP2-7).</td></tr>
<tr><td>Mật khẩu</td><td>4 chữ số ngẫu nhiên.</td></tr>
<tr><td>Thời hạn sử dụng</td><td>Khoảng Từ ngày giờ → Đến ngày giờ, tính lúc bấm Bán (bảng dưới).</td></tr>
<tr><td>Giờ sử dụng</td><td>Khung giờ hằng ngày của loại, ví dụ 22:00 → 07:00.</td></tr>
</table>

> [!IMPORTANT]
> **Mật khẩu chỉ hiện lần này**
>
> Phần mềm không lưu mật khẩu ở dạng xem lại được. Mật khẩu chỉ có trong danh sách vừa bán và trên phiếu in. Bỏ danh sách khi còn thẻ chưa in thì phần mềm hỏi "Mật khẩu các thẻ vừa bán chưa in và không xem lại được. Bạn có chắc muốn bỏ danh sách này?". Khách mất phiếu thì cấp mật khẩu mới (mục [8.10](#810-thẻ-combo-đã-bán)). Danh sách vừa bán chưa in vẫn giữ khi bạn chuyển sang tab, trang khác rồi quay lại.

### Thời hạn sử dụng tính thế nào

Thời hạn bắt đầu từ giờ Từ của ngày bán. Nếu lúc bán, khung giờ của ngày hôm đó đã qua giờ Đến thì thời hạn dời sang ngày mai.

<table>
<tr><th>Bán lúc</th><th>Loại combo</th><th>Thời hạn</th></tr>
<tr><td>13-09 (bất kỳ giờ nào trước 22:00)</td><td>22 – 7, Số ngày 1</td><td>13-09 22:00 → 14-09 07:00</td></tr>
<tr><td>13-09 01:00 (sau nửa đêm)</td><td>22 – 7, Số ngày 3</td><td>13-09 22:00 → 16-09 07:00 (không dùng đêm đang chạy)</td></tr>
<tr><td>13-09 23:30</td><td>22 – 7, Số ngày 1</td><td>13-09 22:00 → 14-09 07:00: khách vào chơi ngay được</td></tr>
<tr><td>Hôm nay 10:00</td><td>8 – 17, Số ngày 3</td><td>hôm nay 08:00 → hai ngày sau 17:00</td></tr>
<tr><td>Hôm nay 18:00</td><td>8 – 17, Số ngày 1</td><td>mai 08:00 → mai 17:00</td></tr>
</table>

Báo khách đúng thời hạn in trên phiếu để khách không đến sai ngày.

### Món tặng và kho

Bán thẻ đồng thời xuất kho món tặng (giá 0 đ, không vào doanh thu dịch vụ). Nếu món tặng có quản lý tồn mà không đủ hàng thì không bán được thẻ nào; phần mềm báo dạng "+ Sting: tồn [5], gọi [10].". Nhân viên đưa món tặng cho khách lúc bán thẻ.

### Bán không rõ kết quả

Nếu mất kết nối lúc bấm Bán, nút đổi thành nút gửi lại; bấm nút này để gửi lại đúng lần bán đó (không bán thêm bộ thẻ thứ hai). Nếu thẻ đã bán ở lần trước, phần mềm báo "Các thẻ đã được bán nhưng không nhận được mật khẩu."; khi đó vào Thẻ Combo đã bán cấp mật khẩu mới cho các thẻ này rồi in phiếu.

## 8.9 In phiếu Thẻ Combo

Phiếu in tiêu đề "THẺ COMBO": Tài khoản, Mật khẩu, Thời hạn sử dụng, Giờ sử dụng, Dịch vụ tặng kèm; nếu chọn thì có thêm tên, địa chỉ, điện thoại phòng máy.

- **Cấu hình máy in**: mở hộp Máy in chung của quầy; chọn máy in ở ô **Phiếu Thẻ Combo** và tích "In thông tin phòng máy trên phiếu" nếu muốn. Tên máy in đang dùng hiện cạnh ô In từ máy. Chưa chọn thì dùng máy in đầu tiên đang dùng.
- **In từ máy**: tích thì bán xong tự in. Phần mềm nhớ ô này theo máy quầy: đã tích thì lần sau mở quầy vẫn tích, không phụ thuộc người trực.
- **In phiếu từng thẻ**: bấm chuột phải (hoặc <kbd>Shift</kbd>+<kbd>F10</kbd>) lên một dòng thẻ đã bán › **In phiếu** để in lại riêng thẻ đó. Dùng khi chưa tích In từ máy, khi máy in hết giấy, hoặc in lỗi giữa chừng.
- **Máy in giấy cuộn** (POS 58, POS 80): mỗi thẻ in thành một phiếu riêng; máy có dao cắt thì cắt sau mỗi phiếu, không phải xé tay. Nếu một phiếu in lỗi, phần mềm dừng lại và báo số thẻ còn chưa in, ví dụ "Còn 2 thẻ chưa in: chuột phải dòng thẻ, chọn In phiếu để in tiếp.". Máy in A4 in cả danh sách một lần, hai thẻ một hàng.

> [!IMPORTANT]
> **In qua hộp in của Windows**
>
> Khi máy in của phiếu đặt là "Hộp in của Windows" (hoặc máy in đã chọn bị ngưng), phần mềm không biết bạn đã in hay đã Hủy, nên vẫn coi thẻ là chưa in và vẫn hỏi trước khi bỏ danh sách. Nên chọn máy in thật cho phiếu Thẻ Combo.

## 8.10 Thẻ Combo đã bán

Vào **Quản lý › Thẻ › Thẻ Combo đã bán**. Mỗi thẻ đã bán là một dòng, mới nhất trên cùng; thẻ hết hạn không tự xóa.

<p align="center"><img src="anh/h8-06.png" alt="Thẻ Combo đã bán"><br><sub>Hình 8.6 Thẻ Combo đã bán</sub></p>

<table>
<tr><th>Lệnh</th><th>Dùng để</th></tr>
<tr><td>Xem thông tin (<kbd>Enter</kbd>, nhấp đúp)</td><td>Tài khoản, Loại combo, Thời hạn, Giờ sử dụng, Giá bán, Tình trạng, Nhóm máy, Dịch vụ tặng kèm, Lúc bán, Người bán. Không có mật khẩu.</td></tr>
<tr><td>Đổi mật khẩu</td><td>Dùng khi khách mất phiếu, quên mật khẩu. Phần mềm hỏi xác nhận rồi cấp mật khẩu mới 4 chữ số, chỉ hiện một lần; bấm <b>In phiếu</b> để in phiếu mới. Cần quyền Mật khẩu (trong Sửa hội viên).</td></tr>
<tr><td>Xóa (<kbd>Delete</kbd>)</td><td>Hỏi "Bạn có chắc muốn xóa thẻ combo '…'? Thẻ đã bán không được hoàn tiền.". Thẻ biến khỏi danh sách, không đăng nhập được nữa; doanh thu đã ghi giữ nguyên. Thẻ đang dùng máy thì phiên kết thúc. Thẻ còn nợ chưa thu thì không xóa được. Cần quyền Xóa hội viên/Dọn dẹp hội viên.</td></tr>
</table>

Tình trạng: **Chưa tới hạn** (chưa tới giờ bắt đầu của thời hạn), **Còn hạn**, **Hết hạn**. Ô tìm chỉ tìm theo Tên đăng nhập. Cột Lúc bán, Người bán giúp đối chiếu với khách và ca trực.

## 8.11 Khách dùng Thẻ Combo ở máy trạm

Khách gõ Tài khoản và Mật khẩu trên phiếu vào hộp Đăng nhập của màn hình khóa (cùng chỗ hội viên đăng nhập). Phần mềm kiểm lần lượt:

<table>
<tr><th>Điều kiện</th><th>Câu báo khi không đạt</th></tr>
<tr><td>Đúng tên, mật khẩu</td><td>"Tên đăng nhập không đúng!" / "Mật khẩu không đúng!"</td></tr>
<tr><td>Máy thuộc nhóm máy của combo</td><td>"Thẻ Combo không dùng được ở máy này!" → chỉ khách sang máy đúng nhóm.</td></tr>
<tr><td>Đã tới đầu thời hạn</td><td>"Thẻ Combo chưa tới thời hạn sử dụng!"</td></tr>
<tr><td>Chưa quá cuối thời hạn</td><td>"Tài khoản này đã hết hạn sử dụng!"</td></tr>
<tr><td>Giờ hiện tại trong khung giờ</td><td>"Thẻ Combo chỉ dùng được từ 22 giờ đến 7 giờ!" (giờ theo thẻ)</td></tr>
</table>

- Khung giờ được kiểm ở mỗi lần đăng nhập: thẻ 22 – 7 dù còn nhiều ngày vẫn không vào được lúc 14:00.
- **Hết khung giờ** (ví dụ 7:00 sáng) thì máy tự khóa như khách trả trước hết giờ. Thẻ còn thời hạn thì tối hôm sau đăng nhập lại được. Vì vậy thẻ 22 – 7 ba ngày chơi tối đa 9 giờ mỗi đêm.
- Khách đăng xuất rồi đăng nhập lại bao nhiêu lần cũng được, miễn còn đủ các điều kiện trên. Một thẻ không đăng nhập cùng lúc ở hai máy.
- Đổi máy cho khách dùng combo làm như với hội viên (mục [5.6](05-van-hanh-may-tram-hang-ngay.md#56-đổi-máy-chuyển-nhóm-chuyển-phí)).
- Bảng điều khiển của khách combo ghi loại "Thẻ Combo", không có ô tiền giờ, không có nút Khách hàng, Nạp tiền. Bảng lệnh xếp hai cột cố định: cột trái Giao tiếp, Dịch vụ, Tiện ích (và Nạp tiền khi có), cột phải Khách hàng, Chính sách giá, Giới thiệu; loại phiên thiếu nút nào thì cột đó ngắn lại, nên nút Dịch vụ vẫn ở đúng hàng hai bên trái như phiên hội viên. Nút Đăng xuất dùng được.
- Khách combo **gọi dịch vụ được** từ máy trạm, nhưng quầy chỉ **Thanh toán** (thu luôn khi mang món ra) hoặc **Hủy bỏ** cả đơn: mỗi đơn hiện thành một khối riêng (nhãn Tiền mặt hay Chuyển khoản) có nút Hủy bỏ, Thanh toán (và In ở hộp Dịch vụ, trang Gọi dịch vụ; trang Phục vụ không có In); không Chấp nhận, Cấn trừ, không gọi hộ cho máy combo. Món của khách combo không bao giờ thành nợ.

## 8.12 Doanh thu và đối soát thẻ

Tiền thẻ nạp tiền và Thẻ Combo được tính vào doanh thu **lúc bán**, thuộc loại **thời gian phí** (không thuộc phí dịch vụ). Khi khách nạp thẻ hay dùng combo về sau, doanh thu không tăng thêm.

<table>
<tr><th>Báo cáo (Tra cứu › Doanh thu)</th><th>Thẻ nạp tiền</th><th>Thẻ Combo</th></tr>
<tr><td>Doanh thu hằng ngày</td><td>Mỗi lần bán một dòng, số tiền = thành tiền của lần bán, Nhân viên = người bán.</td><td>Mỗi thẻ một dòng, số tiền = giá bán, Nhân viên = người bán.</td></tr>
<tr><td>Cách xem riêng</td><td><b>Thẻ nạp tiền</b>: nhóm theo mệnh giá (Số lượng, Số tiền), Hình thức, Tài khoản nhận, Nhân viên.</td><td><b>Thẻ combo</b>: Tài khoản Combo, Tên Combo, Thời điểm thanh toán, Giá bán, Hình thức, Tài khoản nhận, Nhân viên; lọc thêm theo Tên combo.</td></tr>
<tr><td>Theo loại khoản và hình thức</td><td>Hàng "Bán thẻ nạp".</td><td>Hàng "Bán thẻ combo".</td></tr>
</table>

### Đối soát doanh thu Thẻ Combo cuối ca

1. Tra cứu › Doanh thu › cách xem **Thẻ combo**, đặt Từ – Đến theo ca, chọn Nhân viên của ca. Đếm số dòng và Tổng tiền.
2. So với số phiếu đã giao khách và tiền thu được. Chọn Hình thức Tiền mặt để so với két, Chuyển khoản (từng tài khoản nhận) để so với sao kê ngân hàng.
3. Tổng của cách xem Thẻ combo phải bằng ô hàng "Bán thẻ combo" ở cách xem **Theo loại khoản và hình thức** cùng khoảng giờ, cùng Hình thức. Nếu hai số lệch nhau là có sai sót, cần báo người hỗ trợ.
4. Thẻ đã xóa vẫn còn trong báo cáo (thẻ đã bán không hoàn tiền).

Làm tương tự với cách xem **Thẻ nạp tiền** và hàng "Bán thẻ nạp". Món tặng kèm combo hiện ở báo cáo kho Xuất với giá 0 đ. Xem thêm [chương 11](11-tra-cuu-nhat-ky-va-bao-cao.md).

---

[← Chương 7. Bán hàng, dịch vụ và kho](07-ban-hang-dich-vu-va-kho.md) · [Mục lục](README.md) · [Chương 9. Điều khiển máy trạm →](09-dieu-khien-may-tram.md)
