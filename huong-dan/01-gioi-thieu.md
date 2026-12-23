# Chương 1. Giới thiệu

## 1.1 Kzone Billing là gì

Kzone Billing là phần mềm quản lý và tính tiền phòng máy, dùng miễn phí. Phần mềm giúp quán:

- tính tiền giờ chơi cho khách vãng lai (trả sau, trả trước), hội viên và khách mua Thẻ Combo;
- quản lý hội viên: tạo tài khoản, nạp tiền, tặng tiền, cho mượn tiền;
- bán đồ ăn uống, dịch vụ; quản lý kho;
- làm và bán thẻ nạp tiền, Thẻ Combo;
- điều khiển máy trạm từ quầy: mở máy, tắt máy, nhắn tin, xem màn hình;
- chặn ứng dụng, website, giới hạn giờ chơi;
- xem nhật ký, báo cáo doanh thu, công nợ, kho; sao lưu dữ liệu.

Kzone Billing không cần đăng ký, không giới hạn số máy trạm và không cần Internet: mọi thứ chạy trong mạng nội bộ của quán.

## 1.2 Các thành phần

Quán có **một máy chủ** (thường chính là máy quầy, nơi thu ngân ngồi) và nhiều **máy trạm** cho khách. Hai loại máy cài hai bộ cài khác nhau; không cài cả hai lên cùng một máy.

<table>
<tr><th>Máy</th><th>Chương trình</th><th>Việc</th></tr>
<tr><td rowspan="3">Máy chủ (máy quầy)</td><td>Dịch vụ nền "Kzone Billing Service"</td><td>Giữ dữ liệu, tính tiền, liên lạc với máy trạm, chạy việc hẹn giờ (tắt máy theo giờ, sao lưu theo lịch). Tự chạy khi bật Windows, vẫn chạy khi màn hình quầy đã đóng.</td></tr>
<tr><td>Màn hình quầy "Kzone Billing"</td><td>Nơi nhân viên và Người Quản Lý làm việc: xem máy, mở và tính tiền, hội viên, bán hàng, báo cáo, cài đặt.</td></tr>
<tr><td>Dữ liệu của quán</td><td>Nằm trên máy chủ và được mã hóa. Sao lưu, khôi phục ngay từ màn hình quầy.</td></tr>
<tr><td rowspan="2">Máy trạm</td><td>Dịch vụ nền "Kzone Billing Client Service"</td><td>Giữ kết nối với máy chủ, giữ máy ở trạng thái đúng, tự mở lại màn hình khóa nếu bị tắt.</td></tr>
<tr><td>Màn hình khóa và bảng điều khiển của khách</td><td>Khách đăng nhập, nạp thẻ, xem thời gian và tiền, gọi món, nhắn tin cho quầy. Chặn các chức năng Windows, ứng dụng, website theo cài đặt của quán.</td></tr>
<tr><td>Máy chủ</td><td>Công cụ đặt lại mật khẩu Người Quản Lý</td><td>Tệp riêng, tải kèm bộ cài; chỉ dùng khi quên mật khẩu Người Quản Lý (xem mục 3.1).</td></tr>
</table>

<p align="center"><img src="anh/h1-01.png" alt="Mô hình phòng máy dùng Kzone Billing"><br><sub>Hình 1.1 Mô hình phòng máy dùng Kzone Billing</sub></p>

> [!NOTE]
> **Đóng màn hình quầy không làm dừng quán**
>
> Tiền giờ của khách do dịch vụ nền trên máy chủ tính. Khi bạn đóng (Thoát) màn hình quầy, khách vẫn chơi, hội viên vẫn đăng nhập được, máy vẫn tự khóa khi hết giờ. Chỉ khi máy chủ tắt hẳn thì máy trạm mới mất liên lạc (xem [chương 14](14-cau-hoi-thuong-gap-xu-ly-su-co.md)).

## 1.3 Ai dùng Kzone Billing

<table>
<tr><th>Người dùng</th><th>Dùng ở đâu</th><th>Làm gì</th></tr>
<tr><td>Người Quản Lý</td><td>Quầy</td><td>Chủ quán, có toàn quyền. Cả quán chỉ có một Người Quản Lý (mặc định tên ADMIN), được tạo ở lần đầu mở quầy.</td></tr>
<tr><td>Nhân viên</td><td>Quầy</td><td>Thu ngân, làm các việc theo quyền Người Quản Lý cấp (xem mục 4.8).</td></tr>
<tr><td>Hội viên</td><td>Máy trạm</td><td>Khách có tài khoản và tiền trong tài khoản; tự đăng nhập tại máy, tiền trừ dần theo giờ chơi.</td></tr>
<tr><td>Khách vãng lai</td><td>Máy trạm</td><td>Khách không có tài khoản; nhân viên mở máy ở quầy, khách trả tiền sau hoặc trả tiền trước.</td></tr>
<tr><td>Khách Thẻ Combo</td><td>Máy trạm</td><td>Đăng nhập bằng tài khoản in trên phiếu Thẻ Combo đã mua.</td></tr>
<tr><td>Người quản lý máy trạm</td><td>Máy trạm</td><td>Thợ cài đặt, hoặc chủ quán khi cần sửa máy. Cả quán dùng chung một tài khoản (mặc định <b>kzone</b> / <b>kzone</b>). Khi đăng nhập tài khoản này, máy đó được gỡ mọi chặn và không tính tiền.</td></tr>
</table>

## 1.4 Các khái niệm cần biết

<table>
<tr><th>Từ</th><th>Nghĩa</th></tr>
<tr><td>Phiên</td><td>Một lượt dùng máy, từ lúc đăng nhập vào máy tới lúc tính tiền, khách đăng xuất hoặc máy tự khóa.</td></tr>
<tr><td>Trả tiền sau / trả tiền trước</td><td>Hai cách cho khách vãng lai: trả sau là chơi rồi trả khi về; trả trước là mua trước một số tiền (quy ra thời gian), hết giờ máy tự khóa.</td></tr>
<tr><td>Nhóm máy, nhóm người dùng</td><td>Hai loại nhóm này cùng quyết định giá giờ: mỗi nhóm người dùng (Khách vãng lai, Hội viên, VIP…) có giá riêng trên từng nhóm máy (máy thường, máy VIP…).</td></tr>
<tr><td>Thời gian phí, phí dịch vụ</td><td>Thời gian phí là tiền giờ máy; phí dịch vụ là tiền đồ ăn uống, dịch vụ.</td></tr>
<tr><td>Số tiền máy tính, số tiền thực thu</td><td>Số tiền máy tính là số phần mềm tính ra. Số tiền thực thu là số thu thật của khách, đã làm tròn; người có quyền thì sửa được.</td></tr>
<tr><td>Phí chuyển đến</td><td>Tiền của máy khác chuyển sang máy này để thu một lần (vd nhóm bạn trả chung).</td></tr>
<tr><td>Danh sách máy chờ tính tiền</td><td>Các phiên đã <b>Ngưng sử dụng</b>: phiên thôi tính giờ và chờ thu tiền sau, còn máy được trả lại cho khách khác.</td></tr>
<tr><td>Máy trạm còn nợ</td><td>Phiên khách vãng lai đã rời máy mà chưa trả tiền, vì khách khác đã đăng nhập vào máy đó. Máy tắt mà phiên còn ở máy thì thu ngay trên dòng máy.</td></tr>
<tr><td>Người trực</td><td>Người đang đăng nhập màn hình quầy. Mọi khoản thu ghi tên người này.</td></tr>
</table>

Tình trạng máy hiện ở cột Tình trạng của lưới máy và ở thanh trạng thái (chữ đổi được sang tiếng Anh, xem mục [12.2](12-cai-dat-du-lieu-va-an-toan.md#122-trạng-thái-máy-trạm)):

<table>
<tr><th>Tình trạng</th><th>Nghĩa</th></tr>
<tr><td>Sẵn sàng</td><td>Máy bật, ở màn hình khóa, chưa có ai dùng.</td></tr>
<tr><td>Đang sử dụng</td><td>Máy có phiên. Thêm chữ "(Khóa màn hình)" khi khách tạm khóa máy.</td></tr>
<tr><td>Cảnh báo</td><td>Máy không liên lạc được vài giây, hoặc dịch vụ máy trạm còn chạy nhưng màn hình khóa không chạy.</td></tr>
<tr><td>Mất kết nối</td><td>Máy không còn liên lạc với máy chủ.</td></tr>
<tr><td>Đã tắt máy</td><td>Máy báo đang tắt Windows, hoặc quầy dò thấy máy đã tắt.</td></tr>
<tr><td>Không phản hồi</td><td>Máy không trả lời nhưng vẫn còn trên mạng (thường do phần mềm máy trạm bị tắt).</td></tr>
</table>

## 1.5 Một ngày ở quán

Bảng dưới liệt kê theo thứ tự các việc thường gặp trong một ngày, kèm chỗ xem hướng dẫn chi tiết.

<table>
<tr><th>Việc</th><th>Làm thế nào</th><th>Xem</th></tr>
<tr><td>Mở quán</td><td>Bật máy chủ, mở màn hình quầy, đăng nhập. Bật các máy trạm (bằng tay, hoặc bấm <b>Mở máy trạm</b> trên tab Máy trạm để bật qua mạng). Máy lên màn hình khóa và hiện <b>Sẵn sàng</b> trên lưới.</td><td>3.2, 5.1, 9.1</td></tr>
<tr><td>Giao ca</td><td>Mỗi người đăng nhập bằng tài khoản riêng. Hết ca: bấm <b>KHÓA</b>, người ca sau đăng nhập. Máy đang chơi không bị ảnh hưởng; tiền thu ghi đúng tên người thu.</td><td>3.2, 11.2</td></tr>
<tr><td>Khách vãng lai trả sau</td><td>Mở máy <b>Đăng nhập (trả tiền sau)</b>; khách về thì <b>Tính tiền</b>. Nhiều khách về cùng lúc: <b>Ngưng sử dụng</b> từng máy rồi thu dần ở Danh sách máy chờ tính tiền.</td><td>5.2, 5.7</td></tr>
<tr><td>Khách vãng lai trả trước</td><td>Mở máy <b>Đăng nhập (trả tiền trước)</b> với số tiền khách đưa; mua thêm bằng <b>Ghi giờ Tính phí</b>; hết giờ máy tự khóa. Khách đang trả sau muốn chuyển sang trả trước: <b>Chuyển sang trả tiền trước</b>.</td><td>5.3, 5.5</td></tr>
<tr><td>Hội viên mới, nạp tiền</td><td>Thêm hội viên ở tab Hội viên, nạp tiền tại quầy (khuyến mãi nạp tự cộng), hoặc khách mua thẻ nạp tiền rồi tự nạp tại máy. Cũng có: tặng tiền, chuyển tiền, cho mượn tiền, tạo tài khoản tự động.</td><td>chương 6, 8.2</td></tr>
<tr><td>Hội viên dùng máy</td><td>Hội viên tự đăng nhập ở màn hình khóa; chơi xong bấm Đăng xuất, hoặc hết tiền máy tự khóa.</td><td>5.4, chương 13</td></tr>
<tr><td>Thẻ Combo</td><td>Bán thẻ ở tab Bán hàng; khách đăng nhập bằng tài khoản trên phiếu.</td><td>8.3</td></tr>
<tr><td>Gọi đồ ăn uống</td><td>Khách gọi món từ máy trạm, quầy nhận và phục vụ ở tab Bán hàng; khách không dùng máy mua tại quầy.</td><td>7.3, 7.4, 7.5</td></tr>
<tr><td>Đổi máy</td><td>Khách muốn sang máy khác: <b>Đổi máy trạm</b>, thời gian và tiền đi theo khách.</td><td>5.6</td></tr>
<tr><td>Một người trả cho cả nhóm</td><td>Chuyển tiền của các máy sang một máy; máy đó trả một lần khi Tính tiền hoặc <b>Thanh toán phí chuyển đến</b>.</td><td>5.6</td></tr>
<tr><td>Sự cố</td><td>Khi máy trạm tắt đột ngột, mất mạng hay máy chủ tắt, tiền giờ vẫn được giữ đúng.</td><td>chương 14</td></tr>
<tr><td>Đóng quán</td><td>Tính tiền hết các máy, tắt các máy trạm (chọn máy rồi Tắt máy, hoặc hẹn giờ tắt tất cả), rồi Thoát màn hình quầy. Dữ liệu tự sao lưu mỗi giờ và theo lịch bạn đặt.</td><td>5.2, 9.1, 9.7, 12.4</td></tr>
<tr><td>Việc quản trị định kỳ</td><td>Chỉnh giá, khuyến mãi; nhập kho, chốt kho; xem báo cáo, Nhật ký máy chủ; quản lý nhân viên, quyền; dọn hội viên lâu không dùng; làm gọn dữ liệu; sao lưu.</td><td>chương 4, 7.10–7.12, 11, 12</td></tr>
</table>

---

[Mục lục](README.md) · [Chương 2. Cài đặt →](02-cai-dat.md)
