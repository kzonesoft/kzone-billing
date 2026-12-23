# Chương 9. Điều khiển máy trạm

Các lệnh điều khiển nằm ở menu chuột phải của máy (chọn một hay nhiều máy, mục [5.1](05-van-hanh-may-tram-hang-ngay.md#51-đọc-lưới-máy)) và ở trang Cài đặt › Máy trạm. Khi gửi lệnh tới nhiều máy, quầy báo riêng từng máy không thực hiện được lệnh, ví dụ:

<table>
<tr><th>Câu báo</th><th>Nghĩa</th></tr>
<tr><td>Máy không kết nối.</td><td>Máy đang tắt hoặc mất liên lạc, lệnh không tới.</td></tr>
<tr><td>Máy không đúng tình trạng.</td><td>Lệnh không hợp với máy lúc đó (vd đăng nhập quyền ADMIN cho máy đang có khách).</td></tr>
<tr><td>Chưa xác nhận được máy trạm đã nhận lệnh. Hãy kiểm tra máy và làm lại nếu cần.</td><td>Máy không trả lời trong 5 giây; ra xem máy rồi làm lại nếu cần.</td></tr>
</table>

Máy đang mất liên lạc thì menu không có Khởi động lại, Tắt máy, Đóng tất cả ứng dụng, Giao tiếp (máy không nhận được lệnh), chỉ còn Ghi chú.

## 9.1 Mở máy, tắt máy, khởi động lại

### Mở máy trạm từ xa (Wake-on-LAN)

1. Bấm **Mở máy trạm** trên thanh lệnh tab Máy trạm (hoặc chuột phải vùng trống của lưới › Mở máy trạm).
2. Hộp **Mở máy trạm** hiện các máy đang tắt, xếp theo nhóm máy. Bấm vào ô để chọn máy, chọn cả nhóm, hoặc **Chọn tất cả**; gõ tên vào ô tìm khi quán nhiều máy.
3. Bấm **Khởi động**. Ô của máy hiện **Đang khởi động** rồi biến mất khi máy đã lên; quá 3 phút máy chưa lên thì ô hiện **Chưa thấy máy lên**.

<p align="center"><img src="anh/h9-01.png" alt="Mở máy trạm từ xa"><br><sub>Hình 9.1 Mở máy trạm từ xa</sub></p>

> [!IMPORTANT]
> **Máy không bật lên?**
>
> Chức năng này chỉ chạy khi mainboard và card mạng của máy trạm hỗ trợ đánh thức qua mạng và đã bật trong BIOS, Windows; máy phải còn cắm điện. Máy vừa tắt nên chờ ít nhất 60 giây rồi mới mở.

Nút **Xóa** trong hộp này bỏ máy khỏi danh sách máy (mục [5.11](05-van-hanh-may-tram-hang-ngay.md#511-xóa-máy-khỏi-lưới)).

### Khởi động lại, Tắt máy

Chuột phải máy › **Khởi động lại** hoặc **Tắt máy**, rồi chọn phạm vi:

<table>
<tr><th>Phạm vi</th><th>Áp cho</th></tr>
<tr><td>Các máy trạm được chọn</td><td>Các máy đang chọn trên lưới.</td></tr>
<tr><td>Tất cả các máy trạm</td><td>Mọi máy đang bật (có khách và máy trống). Cần quyền riêng; thiếu quyền thì mục mờ.</td></tr>
<tr><td>Những máy trạm AVAILABLE</td><td>Chỉ các máy đang trống.</td></tr>
</table>

Quầy hỏi lại trước khi làm (vd "Bạn có chắc muốn tắt máy trạm 'MAY05'?"). Máy trạm tắt ngay, không hỏi khách, ứng dụng đang mở bị đóng.

- **Khách vãng lai**: phiên được giữ, thời gian máy tắt không tính tiền; máy lên lại thì tự đăng nhập lại (mục [5.7](05-van-hanh-may-tram-hang-ngay.md#57-ngưng-sử-dụng-đăng-nhập-lại)).
- **Hội viên, Thẻ Combo, máy ADMIN**: phiên kết thúc lúc lệnh tắt, khởi động lại; hội viên bị trừ tiền tới lúc đó, phút chưa trọn vẫn tính đủ (2 phút 12 giây trừ 3 phút).

### Tạm nghỉ

Chỉ với máy trống: chuột phải › **Tạm nghỉ** › **Các máy AVAILABLE được chọn** hoặc **Tất cả các máy trạm AVAILABLE**. Máy chuyển sang ngủ đông (Hibernate); chỉ có tác dụng khi Windows máy trạm đã bật Hibernate. Trên lưới máy hiện như máy tắt.

## 9.2 Khóa máy trạm, đăng nhập quyền ADMIN

### Khóa máy trạm

Chọn một hay nhiều máy › **Khóa máy trạm**, bấm **Khóa máy** ở câu hỏi. Màn hình máy trạm khóa lại, máy về Sẵn sàng. Máy đang tắt hay mất liên lạc vẫn khóa được: phiên kết thúc ngay, máy bật lại thì ở màn hình khóa. Chọn một máy trả trước như vậy mà còn giờ thì câu hỏi ghi rõ số giờ sẽ mất, chọn nhiều máy thì ghi số máy còn giờ; cúp điện mà khách còn chơi thì đừng khóa, máy lên lại tự chơi tiếp.

<table>
<tr><th>Máy</th><th>Khóa máy trạm làm gì</th></tr>
<tr><td>Hội viên</td><td>Như hội viên Đăng xuất: trừ tiền tới lúc khóa.</td></tr>
<tr><td>Khách trả trước</td><td>Kết thúc như Xem hóa đơn và thanh toán › Không trả lại; món dịch vụ chưa thu vẫn giữ chưa thu.</td></tr>
<tr><td>Thẻ Combo, máy đăng nhập quyền ADMIN, người quản lý máy trạm</td><td>Kết thúc phiên.</td></tr>
<tr><td>Khách trả sau</td><td>Không có mục này: dùng Tính tiền (mục 5.2).</td></tr>
</table>

> [!NOTE]
> **Khách tự khóa màn hình**
>
> Khác với Khóa máy trạm ở quầy: khách tự khóa trên máy trạm thì phiên vẫn chạy, tiền vẫn tính, quầy thấy "Đang sử dụng (Khóa màn hình)". Người Quản Lý có thể tắt chức năng này (mục [9.8](#98-mật-khẩu-admin-máy-trạm-tiện-ích-quảng-cáo-hình-nền-khóa)).

### Đăng nhập quyền ADMIN

Chức năng này mở máy trạm vào thẳng Windows để cài đặt, sửa máy mà không phải ra tận máy gõ mật khẩu. Cách làm: chọn máy trống › **Đăng nhập quyền ADMIN** › **Các máy AVAILABLE được chọn** hoặc **Tất cả các máy trạm AVAILABLE**. Cần quyền đăng nhập quyền ADMIN.

- Máy vào chế độ người quản lý máy trạm, ô Tình trạng màu ADMIN, không tính tiền.
- Máy đang có khách bị bỏ qua ("Máy không đúng tình trạng.").
- Xong việc: chọn máy › **Khóa máy trạm** để khóa lại.

### Người quản lý máy trạm (đăng nhập tại máy)

Người quản lý máy trạm là một tài khoản chung cho mọi máy trạm, dùng để kỹ thuật viên đăng nhập ngay trên màn hình khóa của máy: cài ứng dụng, đổi địa chỉ IP máy chủ, chạy chương trình mà khách bị cấm. Tài khoản này khác tài khoản Người Quản Lý, Nhân Viên của quầy (hai tài khoản đó không đăng nhập máy trạm được).

- Tài khoản mặc định sau khi cài: tên **kzone**, mật khẩu **kzone**. Đổi ngay sau khi cài (mục [9.8](#98-mật-khẩu-admin-máy-trạm-tiện-ích-quảng-cáo-hình-nền-khóa)).
- Đăng nhập ở hộp Đăng nhập của màn hình khóa như hội viên. Phiên không tính tiền; quầy thấy máy màu ADMIN, tên người dùng là tên tài khoản quản lý máy trạm.
- Trong phiên này, hộp **Cài đặt** trên bảng điều khiển máy trạm có: Địa chỉ IP của Server, đổi tên và mật khẩu người quản lý máy trạm, **Ngưng hoạt động** (giao diện máy trạm không tự chạy nữa tới khi chạy lại bằng tay), **Thoát** (tắt giao diện để dùng Windows, vd trước khi gỡ phần mềm). Chi tiết phía máy trạm: [chương 13](13-may-tram-nhin-tu-phia-khach.md).
- Kết thúc bằng Đăng xuất tại máy, hoặc quầy Khóa máy trạm.

## 9.3 Tin nhắn, giao tiếp với khách

### Nhắn cho một máy

1. Chọn máy › **Giao tiếp** (máy trống cũng nhắn được; tin hiện trên màn hình khóa).
2. Hộp **Giao tiếp** hiện lịch sử tin hai chiều (giờ, người gửi, nội dung), mới nhất ở dưới.
3. Gõ tin vào ô **Nhập nội dung tin nhắn** (tối đa 255 ký tự), bấm **Gởi** hoặc <kbd>Enter</kbd> (<kbd>Shift</kbd> <kbd>Enter</kbd> để xuống dòng). Hộp ở lại để nhắn tiếp.

<p align="center"><img src="anh/h9-02.png" alt="Giao tiếp với máy trạm"><br><sub>Hình 9.2 Giao tiếp với máy trạm</sub></p>

### Nhắn cho nhiều máy

Chọn nhiều máy (<kbd>Ctrl</kbd> + bấm) › **Giao tiếp**. Hộp chỉ có ô **Nội dung** và nút **Gởi**, không có lịch sử; sau khi gửi hộp báo kết quả từng máy.

### Khách nhắn tới quầy

Khi khách gửi tin từ máy trạm, quầy phát âm báo và hiện thông báo kèm nội dung. Dòng của máy trên lưới hiện dấu số tin chưa đọc, danh sách phụ **Tin nhắn** cũng có dòng của máy đó. Bấm vào dấu, vào dòng hay vào thông báo đều mở hộp Giao tiếp; mở hộp là tin được tính là đã đọc.

### Xem lại mọi cuộc trò chuyện

Đọc xong thì máy rời danh sách phụ **Tin nhắn**. Muốn đọc lại hay trả lời tiếp, bấm **Xem tất cả** ở đầu danh sách phụ: hộp **Tin nhắn** liệt kê bên trái các máy đang có tin (tin cuối, giờ, số tin chưa đọc, mới nhất ở trên, tìm được theo tên máy), bên phải là cuộc trò chuyện của máy đang chọn, gõ trả lời ngay trong hộp. Chọn máy nào thì tin của máy đó được tính là đã đọc. Khi hộp đang mở, bấm thông báo tin đến thì hộp chuyển sang máy đó.

Lịch sử tin gắn với phiên của khách. Mặc định tin bị xóa khi phiên kết thúc, để khách sau không đọc được tin của khách trước; Người Quản Lý chọn Xóa hoặc Lưu ở Cài đặt › Máy trạm › Các tiện ích điều khiển máy trạm (mục [9.8](#98-mật-khẩu-admin-máy-trạm-tiện-ích-quảng-cáo-hình-nền-khóa)).

## 9.4 Ứng dụng đang chạy, âm lượng, ghi chú

### Xem và đóng ứng dụng trên một máy

Chọn một máy đang kết nối › **Điều khiển máy trạm** › **Xem các ứng dụng từ xa**. Hộp **Các ứng dụng trên máy …** liệt kê ứng dụng khách đang chạy (Ứng dụng, PID, Bộ nhớ (MB), Đường dẫn); không có phần mềm Kzone và tiến trình lõi Windows.

- Chọn một hay nhiều dòng (<kbd>Ctrl</kbd>, <kbd>Shift</kbd>), bấm **Đóng ứng dụng này** và xác nhận.
- **Cấm ứng dụng này** (cần quyền Thêm ứng dụng của Quản lý ứng dụng): đóng ứng dụng đã chọn và cấm chạy trên **tất cả** máy trạm. Tên ứng dụng tự vào danh sách Ứng dụng khống chế ([chương 10](10-khong-che-ung-dung-website-thoi-gian.md)); muốn bỏ cấm thì xóa nó ở đó. Ứng dụng của Windows (explorer.exe…) không cấm được từ hộp này. Ứng dụng đang chỉ bị cấm ở máy trống (ô "Chỉ áp dụng đối với máy trạm AVAILABLE") thì phần mềm báo; muốn cấm cả lúc khách chơi thì bỏ chọn ô đó ở Quản lý ứng dụng.
- **Đóng tất cả ứng dụng**: đóng mọi ứng dụng của khách trên máy đó.
- **Làm mới**: đọc lại danh sách.
- Ứng dụng nằm trong danh sách Ứng dụng cho phép ([chương 10](10-khong-che-ung-dung-website-thoi-gian.md)) hiện trong bảng nhưng không đóng được; quầy báo "Không đóng được một số ứng dụng đã chọn."

### Đóng tất cả ứng dụng trên nhiều máy

Chuột phải › **Đóng tất cả ứng dụng trên…** › **Các máy trạm được chọn**, **Tất cả các máy trạm** (cần quyền riêng) hoặc **Những máy trạm AVAILABLE**; quầy luôn hỏi lại. Mọi ứng dụng của khách bị đóng (trừ ứng dụng cho phép); phiên chạy tiếp, tiền không đổi. Muốn máy trống tự đóng ứng dụng sau một thời gian, xem mục [9.7](#97-hẹn-giờ-tắt-máy-đóng-ứng-dụng).

### Điều chỉnh âm lượng

Chọn một máy đang kết nối › Điều khiển máy trạm › **Điều chỉnh âm lượng**. Hộp hiện âm lượng hiện tại của máy (thanh trượt 0–100) và ô **Tắt** (tắt tiếng); chỉnh rồi bấm **Đồng ý**. Đây là âm lượng chung của Windows máy trạm. Máy không có loa, tai nghe thì quầy báo "Máy trạm không có thiết bị phát âm thanh."

### Ghi chú cho máy

Chọn một hay nhiều máy › **Ghi chú**. Nhập ghi chú (tối đa 255 ký tự, vd "Chuột hỏng, đã báo thợ"), bấm **Xác nhận**. Ghi chú hiện ở cột Ghi chú và được giữ qua mọi phiên, qua các lần khởi động lại và đổi máy. Muốn xóa: để trống ô rồi Xác nhận (quầy hỏi lại). Chọn nhiều máy thì mọi máy nhận cùng ghi chú.

## 9.5 Chụp màn hình, xem và điều khiển từ xa, gửi tệp

### Lấy màn hình máy trạm

Chọn một máy đang kết nối › Điều khiển máy trạm › **Lấy màn hình máy trạm**. Cửa sổ ảnh mở trên màn hình đang có con trỏ chuột, hiện màn hình chính của máy đúng độ phân giải; tiêu đề ghi tên máy và cỡ ảnh. Nút **Lưu ảnh** lưu ra tệp PNG; nút **Vừa cửa sổ** / **Đúng 1:1** đổi cách xem.

### Xem và điều khiển từ xa

Chọn một máy đang kết nối › Điều khiển máy trạm › **Điều khiển từ xa**. Cửa sổ xem mở ở chế độ **chỉ xem**; tiêu đề ghi "MAY05 — Chỉ xem" hoặc "MAY05 — Đang điều khiển". Cửa sổ mở trên màn hình đang có con trỏ chuột (quầy có nhiều màn hình thì đưa chuột sang màn muốn xem trước khi mở). Màn hình quầy đủ chỗ thì hình hiện đúng từng điểm ảnh của máy trạm; không đủ thì cửa sổ chiếm phần lớn màn hình, đúng tỉ lệ màn hình máy trạm.

<p align="center"><img src="anh/h9-03.png" alt="Cửa sổ xem và điều khiển từ xa"><br><sub>Hình 9.3 Cửa sổ xem và điều khiển từ xa</sub></p>

<table>
<tr><th>Nút trên thanh</th><th>Phím</th><th>Việc</th></tr>
<tr><td>Điều khiển</td><td><kbd>F9</kbd></td><td>Bật, tắt điều khiển. Khi tắt, chuột và phím không gửi tới máy trạm.</td></tr>
<tr><td>Vừa cửa sổ / Đúng 1:1 / Theo độ phân giải</td><td><kbd>F10</kbd></td><td>Chuyển vòng cách hiển thị: <b>Vừa cửa sổ</b> thu nhỏ hình cho vừa (cửa sổ lớn hơn hình thì giữ đúng từng điểm ảnh, không phóng to làm nhòe); <b>Đúng 1:1</b> đúng từng điểm ảnh, cuộn khi hình lớn hơn cửa sổ; <b>Theo độ phân giải</b> đúng từng điểm ảnh và cửa sổ đổi cỡ theo màn hình máy trạm.</td></tr>
<tr><td>Chụp</td><td></td><td>Chụp màn hình máy trạm đúng độ phân giải ra cửa sổ ảnh để lưu (như Lấy màn hình máy trạm).</td></tr>
<tr><td>Ctrl+Alt+Del</td><td></td><td>Gửi tổ hợp Ctrl+Alt+Del tới máy trạm (chỉ khi đang điều khiển).</td></tr>
<tr><td>Gửi tệp / Hủy gửi</td><td></td><td>Gửi một tệp từ quầy xuống máy trạm (chỉ Người Quản Lý), xem dưới.</td></tr>
</table>

- Chỉ xem được màn hình chính của máy trạm.
- Mỗi máy chỉ có một cửa sổ xem; mở cửa sổ mới thì cửa sổ cũ của máy đó đóng.
- Máy trạm không hiện dấu hiệu đang bị xem hay điều khiển. Mỗi lần mở, đóng phiên xem, bật điều khiển, gửi tệp đều được ghi vào nhật ký máy chủ.
- Khi máy trạm đang ở màn hình bảo mật của Windows (hộp UAC, màn hình Ctrl+Alt+Del, đăng nhập Windows) thì chỉ nên dùng chuột, vì phím gửi từ cửa sổ xem sẽ làm màn hình đó đóng lại.
- Mất kết nối giữa chừng thì cửa sổ giữ hình cuối và báo "Không kết nối được máy trạm."

### Chép, dán giữa quầy và máy trạm

Khi đang điều khiển, chữ chép ở bên này dán được ở bên kia, cả hai chiều. Chép chữ ở quầy (<kbd>Ctrl</kbd> <kbd>C</kbd>) rồi trong cửa sổ xem bấm <kbd>Ctrl</kbd> <kbd>V</kbd> hay chuột phải › Dán là chữ đó dán vào máy trạm; chép chữ ở máy trạm thì dán được ngay ở quầy.

- Chỉ chuyển chữ thuần. Ảnh, tệp, chữ có định dạng (đậm, màu, bảng) và chữ quá dài (trên 256.000 ký tự) không chuyển; muốn đưa tệp xuống máy trạm thì dùng Gửi tệp.
- Lúc chỉ xem thì không chuyển chiều nào.
- Khi bật điều khiển, chữ đang có trong clipboard của quầy thay chữ ở máy trạm; chữ khách đã chép từ trước không lên quầy.
- Tắt điều khiển hay đóng cửa sổ xem thì chữ quầy đã chuyển xuống được xóa khỏi máy trạm (nếu khách chưa chép đè lên), nên khách không dán ra được chữ của quầy, chẳng hạn mật khẩu.

### Gửi tệp xuống máy trạm

1. Trong cửa sổ xem, bấm **Gửi tệp**, chọn tệp trên máy quầy (tối đa 4 GB).
2. Thanh công cụ hiện tiến độ ("Đang tính mã băm…", rồi "Đang gửi … %"); bấm **Hủy gửi** nếu muốn dừng. Đóng cửa sổ xem cũng hủy gửi.
3. Tệp tới thư mục **Downloads** của Windows trên máy trạm (của người đang đăng nhập Windows). Máy đã có tệp cùng tên thì quầy hỏi có ghi đè không.
4. Xong, quầy báo "Đã gửi tệp '…' tới máy trạm."

Máy trạm phải có người đang đăng nhập Windows mới nhận được tệp; mỗi lúc một máy chỉ nhận một tệp. Nếu tệp nhận được bị sai mã kiểm tra, máy trạm bỏ tệp đó và quầy báo cần gửi lại.

### Khi không xem được

<table>
<tr><th>Câu báo</th><th>Cách xử lý</th></tr>
<tr><td>Máy trạm đang ở màn hình bảo mật của Windows, chưa xem được.</td><td>Chờ máy ra khỏi màn hình đó rồi thử lại.</td></tr>
<tr><td>Máy trạm không có màn hình nên không có hình để xem.</td><td>Kiểm tra màn hình, card hiển thị của máy trạm.</td></tr>
<tr><td>Chưa lấy được hình máy trạm. Hãy thử lại.</td><td>Thử lại sau vài giây.</td></tr>
<tr><td>Không kết nối được máy trạm.</td><td>Máy tắt hoặc mất liên lạc.</td></tr>
</table>

## 9.6 Nâng cấp phiên bản máy trạm

Bạn nâng cấp được phần mềm máy trạm ngay từ quầy, không cần ra từng máy. Chỉ Người Quản Lý thấy mục này.

1. Chép bộ cài máy trạm bản mới (tên dạng **KzoneBillingClient-Setup-&lt;phiên bản&gt;.exe**) vào thư mục **Updates** trong thư mục cài Kzone Billing Server trên máy chủ (mặc định C:\Program Files\Kzone Billing Server\Updates). Bộ cài máy chủ không tạo sẵn thư mục này và không kèm gói máy trạm, nên chưa có thì bạn tự tạo.
2. Ở tab Máy trạm, chọn các máy cần nâng cấp (máy phải đang trống) › **Nâng cấp phiên bản**.
3. Hộp **Nâng cấp phiên bản** hỏi "Bạn có chắc muốn nâng cấp các máy trạm đã chọn lên phiên bản …?"; bấm **Đồng ý**.
4. Quầy gửi gói xuống từng máy, máy tự kiểm gói rồi chạy bộ cài. Khi máy nối lại, cột Phiên bản hiện bản mới.

- Máy bị bỏ qua có câu báo: "Máy không kết nối.", "Máy không đúng tình trạng." (máy đang có khách), "Máy đã có phiên bản này.".
- Không có gói trong thư mục: quầy báo "Không có gói nâng cấp máy trạm trong thư mục Updates."
- Kết quả cuối của từng máy ghi vào Nhật ký máy chủ (Tình trạng "Nâng cấp máy trạm").
- Máy chạy bản quá cũ vẫn hiện trên lưới với ghi chú **Cần nâng cấp phiên bản**; máy đó không mở phiên tính tiền được (khách thấy "Máy trạm cần nâng cấp phiên bản.") cho tới khi nâng cấp. Máy trạm mới hơn máy chủ có ghi chú **Máy trạm mới hơn máy chủ**; khi đó nên nâng cấp máy chủ, hoặc đặt gói bản cũ vào Updates để hạ phiên bản máy trạm.

## 9.7 Hẹn giờ tắt máy, đóng ứng dụng

Cài đặt › Máy trạm › **Hẹn giờ** có ba khối. Sửa xong, bấm **Lưu** của khối đó (bấm **Hoàn tác** để bỏ thay đổi).

### Thiết lập thời gian tắt tất cả các máy trạm

Chọn một kiểu ở ô **Hẹn giờ**:

<table>
<tr><th>Kiểu</th><th>Ô nhập</th><th>Chạy khi nào</th></tr>
<tr><td>Tắt tính năng</td><td>—</td><td>Không hẹn giờ (mặc định).</td></tr>
<tr><td>Đếm ngược</td><td>Shutdown tất cả các máy trạm sau (1–1440 phút)</td><td>Một lần, sau N phút kể từ lúc Lưu; xong tự về Tắt tính năng.</td></tr>
<tr><td>Hằng ngày</td><td>Giờ, phút</td><td>Mỗi ngày đúng giờ đó (vd đóng cửa 23:00).</td></tr>
<tr><td>Một lần</td><td>Giờ, phút, Ngày</td><td>Một lần vào thời điểm đó (phải sau lúc hiện tại); xong tự về Tắt tính năng.</td></tr>
</table>

Tích **Gởi tin nhắn tới các máy trạm đang ở trạng thái 'ONLINE'** và nhập **Tin nhắn** để báo khách trước: máy đang có khách hiện tin và "Máy sẽ tự động tắt sau 10 giây." rồi tắt.

- Tới giờ, mọi máy đang bật (có khách và trống) bị tắt. Khách vãng lai giữ phiên (máy lên lại thì tự đăng nhập lại); hội viên và các loại tài khoản kết thúc phiên lúc tắt.
- Hẹn giờ do dịch vụ máy chủ chạy, nên đóng màn hình quầy không ảnh hưởng. Nếu tới giờ mà máy chủ không chạy (hoặc trễ quá 5 phút, vd máy chủ đang ngủ) thì lần đó bị bỏ qua, không chạy bù; máy chủ khởi động lại thì Đếm ngược đang chạy bị hủy.

<p align="center"><img src="anh/h9-04.png" alt="Hẹn giờ tắt tất cả máy"><br><sub>Hình 9.4 Hẹn giờ tắt tất cả máy</sub></p>

### Thời gian đóng tất cả ứng dụng

Ô **Đóng tất cả ứng dụng sau** N phút (0–1440; 0 là tắt): máy trống quá N phút thì mọi ứng dụng còn mở bị đóng (trừ ứng dụng cho phép), để khách sau không thấy cửa sổ của khách trước. Thời gian chờ tính lại từ đầu mỗi lần máy về trống. Chỉnh mục này cần quyền riêng.

### Thời gian tắt máy trạm AVAILABLE

Ô **Thời gian chờ** N phút: máy trống quá N phút thì tự tắt, tiết kiệm điện. Tối thiểu 2 phút, nhập 0 để tắt tính năng (mặc định 0). Giá trị mới áp dụng ngay cho cả máy đang trống, tính từ lúc máy đó về trống.

## 9.8 Mật khẩu ADMIN máy trạm, tiện ích, quảng cáo, hình nền khóa

Các mục dưới đây ở Cài đặt › Máy trạm. Thay đổi được gửi ngay xuống máy đang bật; máy đang tắt nhận khi bật lên.

### Các tiện ích điều khiển máy trạm

<table>
<tr><th>Khung</th><th>Tùy chọn</th><th>Mặc định</th></tr>
<tr><td>Đăng nhập lại</td><td>Tự động đăng nhập lại các máy trạm đang đăng nhập khách vãng lai bị khởi động lại. Tắt thì máy chờ quầy bấm Đăng nhập lại (mục 5.7), tránh khách cố tình khởi động lại máy.</td><td>Bật</td></tr>
<tr><td>Khóa màn hình</td><td>Tắt chức năng khóa màn hình máy trạm của người dùng (khách không tự khóa màn hình được). Áp ngay cả với khách đang chơi.</td><td>Tắt (khách được khóa)</td></tr>
<tr><td>Gọi dịch vụ</td><td>Tự mở hộp Gọi dịch vụ khi khách bắt đầu sử dụng máy (hội viên, khách vãng lai, Thẻ Combo), mỗi phiên một lần. Hộp mở sau hộp nhắc Mật khẩu yếu và hộp Thông tin phòng máy nếu có. Đổi ô thì áp từ phiên sau.</td><td>Tắt</td></tr>
<tr><td>Lịch sử giao tiếp các phiên sử dụng trước</td><td>Xóa: tin nhắn bị xóa khi phiên kết thúc. Lưu: giữ lại.</td><td>Xóa</td></tr>
</table>

### Thiết lập thông tin quảng cáo

Thông báo của chủ phòng máy hiện trên máy trạm:

- **Hiển thị thông báo tại máy trạm**: công tắc chung; tắt thì các ô dưới không có tác dụng.
- **Hiển thị thông tin khi bắt đầu phiên sử dụng**: mỗi phiên, lần đầu bảng điều khiển mở sẽ tự hiện hộp Thông tin phòng máy.
- Khung **Chính sách giá/ Khuyến mãi**: **Hiển thị bảng giá.**, **Hiển thị khuyến mãi nạp tiền hội viên.**
- Khung **Thông báo từ chủ phòng máy**: nội dung tự viết (giờ mở cửa, khuyến mãi, nội quy…).

Mặc định mọi ô tắt. Máy trạm nhận nội dung mới ở lần nhận cấu hình sau.

### Hình nền màn hình khóa

Chỉ Người Quản Lý chỉnh được mục này. Hình nền là một ảnh chung cho mọi máy trạm, lưu trong dữ liệu của quầy (sao lưu, khôi phục mang theo).

1. Bấm **Chọn ảnh…**, chọn ảnh JPG hoặc PNG, tối đa 15 MB, kích thước từ 1280 × 720 tới 7680 × 4320 điểm ảnh (nên dùng ảnh 1920 × 1080).
2. Khung xem trước hiện ảnh với logo và tên máy mẫu như trên máy trạm.
3. Bấm **Lưu**. Máy trạm đang bật tự tải và đổi nền.

Bấm **Dùng ảnh mặc định** để trở về nền có sẵn của Kzone.

<p align="center"><img src="anh/h9-05.png" alt="Hình nền màn hình khóa"><br><sub>Hình 9.5 Hình nền màn hình khóa</sub></p>

### Đổi mật khẩu ADMIN cho các máy trạm

Đổi tên và mật khẩu của tài khoản người quản lý máy trạm (mục [9.2](#92-khóa-máy-trạm-đăng-nhập-quyền-admin)) cho mọi máy cùng lúc: nhập **Tên đăng nhập**, **Mật khẩu mới**, **Xác nhận mật khẩu**, bấm **Đổi mật khẩu**. Máy đang bật đổi ngay, máy đang tắt đổi khi bật lên. Cần quyền đổi mật khẩu máy trạm; mỗi lần đổi ghi vào Nhật ký máy chủ.

> [!IMPORTANT]
> **Đổi mật khẩu mặc định**
>
> Tài khoản mặc định kzone / kzone ai cũng biết. Đổi ngay sau khi cài xong máy trạm, và không đặt mật khẩu dễ đoán: ai có mật khẩu này dùng được máy trạm miễn phí với toàn quyền Windows.

---

[← Chương 8. Thẻ nạp tiền và Thẻ Combo](08-the-nap-tien-va-the-combo.md) · [Mục lục](README.md) · [Chương 10. Khống chế ứng dụng, website, thời gian →](10-khong-che-ung-dung-website-thoi-gian.md)
