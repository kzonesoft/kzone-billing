# Chương 12. Cài đặt, dữ liệu và an toàn

Chương này nói về cách chỉnh màn hình quầy cho dễ nhìn, và quan trọng hơn, cách giữ an toàn dữ liệu và tiền của quán: sao lưu, khôi phục, làm gọn dữ liệu, mật khẩu Người Quản Lý. Phần lớn việc ở đây chỉ Người Quản Lý làm được.

Các mục nằm ở trang **Cài đặt**, nhóm **Quầy** và nhóm **Dữ liệu**. Mỗi khối chỉ hiện nút **Hoàn tác** và **Lưu** khi bạn đã sửa; rời mục khi còn khối chưa lưu, quầy hỏi "Có thay đổi chưa lưu. Bỏ các thay đổi này?". Khối nào bạn không có quyền thì vẫn hiện tiêu đề, phần thân ghi "Bạn không có quyền thực hiện chức năng này.".

## 12.1 Hiển thị quầy: giao diện, cỡ chữ, màu, âm báo

### Giao diện Sáng, Tối và cỡ chữ

Vào **Cài đặt › Quầy › Hiển thị quầy**, khối **Thay đổi giao diện, cỡ chữ**:

- **Giao diện**: Sáng (mặc định) hoặc Tối. Tối dễ chịu hơn khi quán tắt bớt đèn ban đêm.
- **Cỡ chữ**: Vừa (mặc định) hoặc Lớn, cho người trực cần chữ to.

Bấm **Lưu**, quầy đổi ngay. Cách nhanh hơn: ở chân cửa sổ quầy có hai nút đổi Sáng / Tối và chữ vừa / chữ lớn; bấm là lưu luôn. Mọi nhân viên đều đổi được.

<p align="center"><img src="anh/h12-01.png" alt="Đổi nhanh giao diện và cỡ chữ ở chân cửa sổ"><br><sub>Hình 12.1 Đổi nhanh giao diện và cỡ chữ ở chân cửa sổ</sub></p>

### Âm lượng âm báo

Vào **Cài đặt › Quầy › Hiển thị quầy**, khối **Âm lượng âm báo**. Kéo thanh **Âm lượng** (0–100), bấm **Nghe thử** để nghe chuông ở mức đang chọn, vừa ý thì bấm **Lưu**. Mức này áp cho chuông gọi dịch vụ, chuông yêu cầu nạp tiền, chuông tin nhắn đến, âm báo khách rời máy còn nợ và âm báo máy không phản hồi.

- **100** (mặc định) là mức to nhất của âm báo; muốn to hơn nữa thì tăng âm lượng Windows hay loa của máy quầy.
- **0** là tắt tiếng: quầy vẫn hiện ô thông báo và tô màu máy, chỉ không kêu.
- Mức lưu theo máy quầy, nhân viên nào trực cũng nghe cùng mức. Âm báo ở máy trạm không theo ô này.

### Điều chỉnh màu

Vào **Cài đặt › Quầy › Điều chỉnh màu** (cần quyền Điều chỉnh màu). Khối này là một bảng, mỗi dòng một mục; bạn chọn **Màu nền** và **Màu chữ** cho từng mục:

<table>
<tr><th>Mục</th><th>Tô ở đâu trên tab Máy trạm</th></tr>
<tr><td>ONLINE, AVAILABLE, DISCONNECTED</td><td>Ô Tình trạng của máy đang dùng, máy sẵn sàng, máy mất kết nối.</td></tr>
<tr><td>ADMIN</td><td>Ô Tình trạng của máy đang đăng nhập quyền ADMIN.</td></tr>
<tr><td>TG đã dùng, TG còn lại</td><td>Cột Đã dùng, cột Còn lại.</td></tr>
<tr><td>Dưới 18</td><td>Ô Tên người dùng của máy đang có khách dưới 18 tuổi (theo ngày sinh trong tài khoản).</td></tr>
<tr><td>Gọi dịch vụ (chỉ màu nền)</td><td>Ô Tên người dùng của máy có món khách gọi chưa được chấp nhận.</td></tr>
<tr><td>Nợ dịch vụ (chỉ màu nền)</td><td>Ô Tên người dùng của máy có món đã chấp nhận nhưng chưa thu tiền.</td></tr>
<tr><td>Chuyển thanh toán (chỉ màu nền)</td><td>Ô Tên người dùng của máy có phí chuyển đến từ máy khác chưa thu. Máy có nhiều cờ cùng lúc thì ô chia màu.</td></tr>
</table>

Mục nào để mặc định thì dùng màu của Kzone Billing và tự đổi theo giao diện Sáng, Tối. Nếu màu chữ khó đọc trên màu nền đã chọn, khối báo ngay dưới bảng. Bấm **Mặc định** để trả mọi mục về màu ban đầu, rồi **Lưu**.

> [!NOTE]
> **Màu cố định**
>
> Máy còn nợ luôn tô xanh lá và máy ở tình trạng Cảnh báo có màu riêng; hai màu này không chỉnh được.

## 12.2 Trạng thái máy trạm

Mục này chọn ngôn ngữ cho chữ hiện ở cột Tình trạng của tab Máy trạm và ở thanh trạng thái chân cửa sổ. Vào **Cài đặt › Quầy › Hiển thị quầy**, khối **Trạng thái máy trạm**, chọn **Ngôn ngữ** rồi bấm **Lưu**. Phần **Chữ mẫu** cho xem trước chữ sẽ hiện.

<table>
<tr><th>Tiếng Việt (mặc định)</th><th>Tiếng Anh</th><th>Nghĩa</th></tr>
<tr><td>Sẵn sàng</td><td>AVAILABLE</td><td>Máy bật, chưa có khách.</td></tr>
<tr><td>Đang sử dụng</td><td>ONLINE</td><td>Máy có phiên đang chạy.</td></tr>
<tr><td>Đang sử dụng (Khóa màn hình)</td><td>ONLINE (Khóa màn hình)</td><td>Khách tự khóa màn hình; máy vẫn tính giờ.</td></tr>
<tr><td>Mất kết nối</td><td>DISCONNECTED</td><td>Quầy không liên lạc được với máy.</td></tr>
<tr><td>Đã tắt máy</td><td>POWERED OFF</td><td>Máy đã tắt.</td></tr>
<tr><td>Không phản hồi</td><td>NOT RESPONDING</td><td>Máy còn trên mạng nhưng phần mềm máy trạm không trả lời.</td></tr>
<tr><td>Cảnh báo</td><td>WARNING</td><td>Máy vẫn đang được dùng nhưng không liên lạc được với máy chủ.</td></tr>
</table>

Mọi nhân viên đều đổi được mục này.

## 12.3 Sao lưu dữ liệu

Toàn bộ dữ liệu của quán (hội viên, số dư, sổ tiền, giá, kho, nhật ký) nằm trên máy chủ. Hỏng ổ cứng, nhiễm virus hay cài lại Windows mà không có bản sao lưu là mất hết. Kzone giữ dữ liệu bằng ba lớp:

<table>
<tr><th>Loại bản sao lưu</th><th>Khi nào</th><th>Lưu ở đâu, giữ bao lâu</th></tr>
<tr><td>Tự động</td><td>Mỗi giờ, tính từ lúc dịch vụ máy chủ khởi động. Luôn bật, không tắt được.</td><td>Thư mục <b>BackupDB</b> trong thư mục cài đặt. Giữ 6 bản gần nhất và một bản mỗi ngày của 7 ngày gần nhất; bản cũ hơn tự xóa.</td></tr>
<tr><td>Theo lịch</td><td>Theo Lịch lưu trữ dự phòng bạn đặt (mục 12.4).</td><td>Thư mục bạn chọn. Không tự xóa.</td></tr>
<tr><td>Lưu tay</td><td>Khi bạn bấm Sao lưu.</td><td>Thư mục bạn chọn. Không tự xóa.</td></tr>
</table>

Ngoài ra, Kzone tự sao lưu trước khi nâng cấp lên phiên bản có thay đổi cấu trúc dữ liệu, và giữ lại dữ liệu cũ mỗi lần khôi phục (mục [12.5](#125-khôi-phục-dữ-liệu)).

### Lưu dự phòng bằng tay

Nên làm trước những việc lớn: đổi bảng giá, nhập nhiều hội viên, nâng cấp, chuyển máy chủ.

1. Vào **Cài đặt › Dữ liệu › Sao lưu và khôi phục**, khối **Lưu dự phòng cơ sở dữ liệu**.
2. Ô **Chọn nơi lưu trữ** sẵn là thư mục BackupDB. Bấm **Chọn…** để chọn thư mục khác, tốt nhất ở ổ đĩa khác hoặc USB.
3. Ô **Tên thư mục**: để trống thì Kzone đặt tên theo giờ hiện tại, dạng Kzone20261205_21h30.
4. Bấm **Sao lưu**. Khi xong, góc màn hình báo "Sao lưu thành công vào thời điểm …".

Mỗi lần lưu tay được ghi vào Nhật ký máy chủ (ai sao lưu, vào thư mục nào). Bạn có thể sao lưu ngay khi máy trạm đang chạy; việc tính tiền không bị gián đoạn. Bản sao lưu vẫn được mã hóa như dữ liệu gốc.

<p align="center"><img src="anh/h12-02.png" alt="Lưu dự phòng cơ sở dữ liệu"><br><sub>Hình 12.2 Lưu dự phòng cơ sở dữ liệu</sub></p>

## 12.4 Lịch lưu trữ dự phòng

Bản tự động mỗi giờ nằm cùng ổ đĩa với dữ liệu. Hãy đặt thêm lịch sao lưu vào một ổ đĩa khác ngay từ ngày đầu. Vào **Cài đặt › Dữ liệu › Sao lưu và khôi phục**, khối **Lịch lưu trữ dự phòng**:

1. Chọn **Lịch**:  **Hằng giờ**: chọn giờ ở ô **Tính từ lúc**; Kzone sao lưu mỗi giờ tròn từ giờ đó tới 23 giờ, mỗi ngày. **Hằng ngày**: sao lưu một lần mỗi ngày vào giờ ở ô **Vào lúc**. **Hằng tuần**: sao lưu vào giờ ở ô **Vào lúc** của **Ngày** đã chọn (Chủ nhật … Thứ bảy).
2. Ô **Chọn thư mục đã lưu trữ**: bấm **Chọn…** để chọn thư mục ở ổ khác. Để trống thì lưu vào BackupDB.
3. Tích **Áp dụng**, bấm **Lưu**.

- Lịch chỉ chạy khi dịch vụ máy chủ đang chạy (máy chủ bật); không cần mở màn hình quầy. Lần nào bị lỡ (máy chủ tắt đúng giờ đó) thì không chạy bù.
- Sao lưu theo lịch không hiện thông báo. Nếu lỗi (ổ đầy, USB bị rút), Nhật ký máy chủ ghi một dòng "Sao lưu thất bại…". Người Quản Lý nên xem Nhật ký máy chủ định kỳ (mục [11.3](11-tra-cuu-nhat-ky-va-bao-cao.md#113-nhật-ký-hệ-thống-dòng-thời-gian-website-chặn-máy-chủ)).
- Gợi ý cho phần lớn các quán: chọn Hằng ngày, vào giờ quán vắng nhất mà máy chủ vẫn bật.

<p align="center"><img src="anh/h12-03.png" alt="Lịch lưu trữ dự phòng"><br><sub>Hình 12.3 Lịch lưu trữ dự phòng</sub></p>

> [!IMPORTANT]
> **Giữ bản sao ở nơi khác**
>
> Định kỳ chép thư mục sao lưu sang ổ khác, USB hoặc một máy khác; hỏng ổ cứng máy chủ thì chỉ còn bản sao này. Bản sao lưu theo lịch và lưu tay không tự xóa: hãy dọn bớt khi đầy ổ, hoặc dùng mục "dữ liệu dự phòng" của Làm gọn dữ liệu (mục [12.6](#126-làm-gọn-dữ-liệu)).

## 12.5 Khôi phục dữ liệu

Khôi phục là thay **toàn bộ** dữ liệu hiện tại bằng một bản sao lưu. Chỉ dùng khi dữ liệu hiện tại hỏng, mất, hoặc khi chuyển sang máy chủ mới. Chỉ Người Quản Lý làm được.

> [!IMPORTANT]
> **Mọi thứ sau thời điểm sao lưu sẽ mất**
>
> Tiền nạp, tiền thu, hội viên mới, món đã bán, phiên đã chơi… từ lúc sao lưu tới lúc khôi phục đều không còn trong dữ liệu sau khôi phục. Hãy chọn bản sao lưu mới nhất còn tốt, và ghi lại các khoản thu của khoảng thời gian đó trên giấy để nhập lại nếu cần.

### Các bước

1. Báo khách, tắt các máy trạm nếu có thể.
2. Vào **Cài đặt › Dữ liệu › Sao lưu và khôi phục**, khối **Khôi phục dữ liệu**. Khối ghi "Dữ liệu hiện tại sẽ bị thay bằng bản sao lưu. Tắt tất cả máy trạm trước khi khôi phục.". Bấm **Khôi phục dữ liệu…**.
3. Quầy hỏi "Thao tác này sẽ xóa cơ sở dữ liệu hiện tại và tạo lại cơ sở dữ liệu mới. Bạn có muốn thực hiện không?". Bấm **Có**.
4. Quầy hỏi tiếp "Bạn phải tắt tất cả các máy trạm trước khi khôi phục dữ liệu. Bạn có muốn thực hiện không?". Bấm **Có**. Trả lời Không ở một trong hai câu thì không có gì thay đổi.
5. Quầy hiện bảng các bản sao lưu tìm thấy, với cột Thư mục, Thời điểm, Loại (Tự động, Theo lịch, Lưu tay, Trước nâng cấp, Trước khôi phục), Dung lượng. Chọn một dòng, hoặc bấm **Chọn thư mục khác…** để chọn bản ở USB, ổ khác.
6. Bấm **Khôi phục**. Dịch vụ máy chủ khởi động lại; quầy quay về hộp đăng nhập, trên đó hiện câu "Khôi phục dữ liệu thành công vào thời điểm …". Đăng nhập lại để làm việc tiếp.

Nếu khôi phục lỗi (bản sao lưu hỏng, ổ đĩa máy chủ không đủ chỗ trống để chép bản sao lưu), dữ liệu cũ được giữ nguyên và quầy báo "Khôi phục dữ liệu thất bại(…)".

<p align="center"><img src="anh/h12-04.png" alt="Chọn bản sao lưu để khôi phục"><br><sub>Hình 12.4 Chọn bản sao lưu để khôi phục</sub></p>

### Sau khi khôi phục

- Mọi máy trạm về màn hình khóa, không máy nào tự đăng nhập lại. Các phiên đang chạy trên dữ liệu cũ bị bỏ cùng dữ liệu cũ.
- Phiên còn mở trong bản sao lưu được đóng tại thời điểm sao lưu: khách vãng lai trả sau vào **Danh sách máy chờ tính tiền**; khách trả trước thành **máy trạm còn nợ** để Xem hóa đơn và thanh toán; hội viên bị trừ tiền tới thời điểm đó. Nhân viên kiểm lại từng dòng rồi thu tiền hoặc bỏ.
- Dữ liệu vừa bị thay được giữ lại thành một bản loại **Trước khôi phục**: nếu chọn nhầm bản, bạn khôi phục lại bản đó để quay về.
- **Thẻ nạp tiền đã tạo, in sau thời điểm sao lưu phải hủy**: mã thẻ mới tạo sau khôi phục có thể trùng mã của các thẻ đó. Mã đơn chuyển khoản (DV…) cũng có thể lặp lại, nên khi đối chiếu sao kê, xem cả giờ chuyển.

## 12.6 Làm gọn dữ liệu

Nhật ký dày lên theo từng ngày. Chức năng Làm gọn dữ liệu tự xóa phần cũ để máy chủ nhẹ và sao lưu nhanh hơn. Vào **Cài đặt › Dữ liệu › Làm gọn dữ liệu** (chỉ Người Quản Lý). Đầu khối ghi: "Tự xóa dữ liệu cũ hơn thời gian đã chọn khi máy chủ khởi động và mỗi 24 giờ sau đó. Mục không tích: giữ mãi."

<table>
<tr><th>Mục</th><th>Mặc định sau cài</th><th>Ghi chú</th></tr>
<tr><td>Chỉ lưu trữ nhật ký hệ thống trong N ngày</td><td>Bật, 90 ngày</td><td>Đăng nhập, đăng xuất, đổi máy… của từng phiên.</td></tr>
<tr><td>Chỉ lưu trữ nhật ký giao dịch trong N ngày</td><td>Tắt (giữ mãi)</td><td>Sổ tiền. Xóa thì báo cáo của các ngày bị xóa không còn số liệu. Số dư hội viên, khoản chưa thu vẫn giữ đúng.</td></tr>
<tr><td>Chỉ lưu trữ nhật ký sử dụng trong N ngày</td><td>Bật, 90 ngày</td><td>Các dòng sử dụng máy của phiên đã kết thúc.</td></tr>
<tr><td>Chỉ lưu trữ nhật ký website và chặn trong N ngày</td><td>Bật, 90 ngày</td><td>Website khách truy cập, ứng dụng, website bị chặn.</td></tr>
<tr><td>Chỉ lưu trữ dữ liệu dự phòng trong N ngày</td><td>Tắt</td><td>Bản sao lưu cũ trong thư mục sao lưu của chương trình (BackupDB).</td></tr>
<tr><td>Chỉ lưu trữ nhật ký máy chủ trong N mẫu tin</td><td>Tắt</td><td>Giữ N dòng gần nhất.</td></tr>
</table>

Số ngày từ 1 tới 3.650; số mẫu tin từ 100 tới 1.000.000. Tích ô, sửa số, bấm **Lưu**. Khi bạn vừa tích thêm mục hoặc giảm số, quầy hỏi lại: "Lần làm gọn tới sẽ xóa dữ liệu cũ hơn mức mới của: … Không khôi phục được. Bạn có muốn lưu không?".

Mỗi lần làm gọn có xóa dữ liệu, Nhật ký máy chủ ghi một dòng "Làm gọn dữ liệu" kèm số dòng đã xóa của từng nhật ký. Việc làm gọn chạy nền theo từng phần, không làm chậm việc tính tiền.

> [!IMPORTANT]
> **Dữ liệu đã làm gọn không lấy lại được**
>
> Cách duy nhất là khôi phục một bản sao lưu cũ, và khi đó mất mọi thứ sau thời điểm sao lưu. Nếu cần giữ số liệu báo cáo nhiều năm, đừng bật mục nhật ký giao dịch. Nếu giờ máy chủ bị đặt nhầm về tương lai (sai năm), Kzone nhận ra và bỏ qua lần làm gọn đó để không xóa nhầm; Nhật ký máy chủ ghi lý do. Hãy sửa giờ máy chủ cho đúng.

## 12.7 Mật khẩu Người Quản Lý

### Đổi tên đăng nhập, mật khẩu

1. Bấm tên người trực ở góc phải hàng tab, chọn **Thay đổi mật khẩu người quản lý**.
2. Trong hộp cùng tên: **Tên đăng nhập** điền sẵn tên hiện tại (sửa được nếu muốn đổi tên); nhập **Mật khẩu cũ**, **Mật khẩu mới**, **Xác nhận mật khẩu**.
3. Bấm **Đồng ý**. Quầy báo "Mật khẩu của bạn đã được thay đổi.".

Mật khẩu cũ sai thì báo "Mật khẩu cũ nhập không đúng."; hai ô mật khẩu mới khác nhau thì báo "Mật khẩu mới và xác nhận mật khẩu không giống nhau. Xin hãy nhập lại.". Lần đổi được ghi vào Nhật ký máy chủ. Kzone chỉ có một Người Quản Lý.

### Quên mật khẩu Người Quản Lý

Hộp đăng nhập quầy cố ý không có đường "quên mật khẩu", để nhân viên ngồi quầy không tự đặt lại được. Cách làm tùy trường hợp:

- **Quán chưa có dữ liệu cần giữ** (vừa cài, chưa có hội viên): gỡ Kzone Billing Server, cài lại, trả lời **Không** ở câu "Cơ sở dữ liệu đang tồn tại, bạn có muốn giữ lại không?". Lần chạy đầu quầy yêu cầu tạo Người Quản Lý mới.
- **Đã có dữ liệu**: dùng công cụ đặt lại mật khẩu **KzoneBillingResetPassword.exe**, tải riêng cạnh bộ cài (không nằm trong thư mục chương trình):  Chép công cụ vào máy chủ, bấm chuột phải › Run as administrator. Công cụ hỏi (bằng tiếng Anh) có đặt lại mật khẩu không và báo dịch vụ Kzone Billing sẽ tạm dừng trong lúc đặt lại. Gõ <kbd>Y</kbd> rồi <kbd>Enter</kbd>. Công cụ in ra mật khẩu mới ngẫu nhiên ("New password: …") rồi chạy lại dịch vụ. Ghi mật khẩu này lại. Đăng nhập quầy bằng mật khẩu đó, rồi đổi ngay sang mật khẩu của bạn như trên.

Trong lúc đặt lại (vài giây), máy trạm tạm mất kết nối với máy chủ; thời gian chơi của khách vẫn được tính đủ khi dịch vụ chạy lại. Nên làm lúc quán vắng. Giữ công cụ này ở nơi nhân viên không lấy được.

<p align="center"><img src="anh/h12-05.png" alt="Thay đổi mật khẩu người quản lý"><br><sub>Hình 12.5 Thay đổi mật khẩu người quản lý</sub></p>

## 12.8 Nguyên tắc an toàn tiền và dữ liệu

Những điều chủ quán nên biết để tiền và dữ liệu luôn đúng:

### Máy chủ và dịch vụ nền

- Việc tính tiền do **dịch vụ Kzone Billing** chạy nền trên máy chủ đảm nhận, không phải màn hình quầy. Đóng màn hình quầy, khóa quầy hay quầy bị tắt ngang thì máy trạm vẫn chạy, vẫn tính tiền đúng; hội viên vẫn đăng nhập được.
- Khi máy chủ tắt, mất điện hay dịch vụ khởi động lại, máy trạm vẫn đếm tiếp; dịch vụ chạy lại thì phiên còn nguyên, thời gian được tính đủ, không trùng. Tuy vậy, khi dịch vụ dừng, hội viên mới không đăng nhập được và lịch sao lưu không chạy. Nên dùng UPS cho máy chủ và bộ chia mạng.
- Không tắt dịch vụ Kzone Billing trong Services của Windows khi quán đang mở.

### Giờ của máy chủ

- Mỗi lần khởi động, dịch vụ tự lấy giờ chuẩn từ Internet và chỉnh giờ Windows của máy chủ nếu lệch. Không có mạng thì dùng giờ Windows.
- **Không chỉnh giờ Windows của máy chủ** khi quán đang hoạt động. Báo cáo theo ngày giờ của máy chủ; giờ sai làm số liệu nhảy sang ngày khác. Khi giờ hệ thống lệch từ một giờ trở lên so với lúc dịch vụ khởi động, mỗi lần thu tiền, nạp tiền được ghi thêm vào Nhật ký máy chủ để Người Quản Lý phát hiện.

### Mọi khoản tiền đều có dấu vết

- Mỗi khoản thu, nạp, tặng, trả lại ghi một dòng vào nhật ký giao dịch kèm tên người trực lúc đó. Mỗi nhân viên phải có tài khoản riêng, không dùng chung, và bấm **KHÓA** khi rời quầy; người sau đăng nhập bằng tài khoản của mình.
- Sửa số tiền thực thu, sửa giá, đổi cách làm tròn, sao lưu, khôi phục, làm gọn dữ liệu… được ghi vào **Nhật ký máy chủ** (chỉ Người Quản Lý xem; mục [11.3](11-tra-cuu-nhat-ky-va-bao-cao.md#113-nhật-ký-hệ-thống-dòng-thời-gian-website-chặn-máy-chủ)). Hãy xem nhật ký này định kỳ, nhất là các dòng sửa số tiền thực thu.
- Tiền của hội viên không bị làm tròn; tiền của khách vãng lai được làm tròn theo cách bạn chọn (mục [4.6](04-thiet-lap-ban-dau-lam-mot-lan.md#46-giá-thấp-nhất-làm-tròn-trần-một-lần-nhập-mệnh-giá-cộng-nhanh)). Số máy tính và số thực thu đều được lưu, nên đối chiếu được chênh lệch.

### Dữ liệu

- Cơ sở dữ liệu và bản sao lưu luôn được mã hóa. Không mở, không sửa tệp dữ liệu bằng công cụ khác; chỉ dùng chức năng của Kzone.
- Gỡ Kzone Billing Server không xóa dữ liệu và bản sao lưu trong thư mục cài; cài lại (trả lời Có ở câu giữ dữ liệu) là dùng tiếp.
- Ba việc không làm lại được, hãy sao lưu tay trước khi làm: **khôi phục dữ liệu**, **bật hay giảm số ngày làm gọn** nhật ký giao dịch, **xóa nhật ký**.
- Luôn giữ ít nhất một bản sao lưu ở ngoài máy chủ (ổ khác, USB, máy khác), và xem thư mục sao lưu có bản mới hay không để biết lịch sao lưu vẫn chạy.

---

[← Chương 11. Tra cứu: nhật ký và báo cáo](11-tra-cuu-nhat-ky-va-bao-cao.md) · [Mục lục](README.md) · [Chương 13. Máy trạm nhìn từ phía khách →](13-may-tram-nhin-tu-phia-khach.md)
