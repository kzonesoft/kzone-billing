# Chương 10. Khống chế ứng dụng, website, thời gian

Chương này giúp chủ quán giữ máy trạm sạch và đúng luật: cấm chương trình lạ, chặn website không phù hợp, giới hạn giờ chơi theo độ tuổi và khóa các chức năng Windows mà khách không nên đụng tới. Ba việc đầu ở **Quản lý › Khống chế** (Quản lý ứng dụng, Khống chế Website, Khống chế thời gian); việc thứ tư ở **Cài đặt › Máy trạm › Chức năng hệ thống máy trạm**.

> [!NOTE]
> **Ai không bị khống chế?**
>
> Khi đăng nhập máy trạm bằng quyền người quản lý máy trạm (tài khoản kỹ thuật của quán), máy không chặn ứng dụng, website hay chức năng Windows nào, để bạn cài đặt, sửa máy. Nhớ đăng xuất khi xong việc.

## 10.1 Quản lý ứng dụng

Mở **Quản lý › Khống chế › Quản lý ứng dụng**. Trang có hai danh sách đặt cạnh nhau, mỗi danh sách có nút **Thêm**, **Sửa**, **Xóa** riêng (cũng có ở menu chuột phải; phím tắt <kbd>Insert</kbd> thêm, <kbd>Enter</kbd> sửa, <kbd>Delete</kbd> xóa):

<table>
<tr><th>Danh sách</th><th>Dùng để</th><th>Cột</th></tr>
<tr><td>Ứng dụng khống chế</td><td>Chương trình bị cấm chạy trên máy trạm.</td><td>Ứng dụng khống chế, Kiểu khống chế (Tên file / Nội dung file), Mô tả, Ghi chú</td></tr>
<tr><td>Ứng dụng cho phép</td><td>Chương trình luôn được miễn: không bị đóng khi đóng tất cả ứng dụng, không bị cấm theo tên.</td><td>Ứng dụng cho phép, Mô tả</td></tr>
</table>

Sau khi cài, danh sách khống chế có sẵn 4 dòng chặn virus thường gặp (SysAnti, SafeSys); danh sách cho phép trống. Nhân viên cần được cấp quyền Thêm, Sửa, Xóa ứng dụng (nhánh Quản lý ứng dụng ở Phân quyền nhân viên).

<p align="center"><img src="anh/h10-01.png" alt="Quản lý ứng dụng"><br><sub>Hình 10.1 Quản lý ứng dụng</sub></p>

### Cấm một chương trình

1. Ở danh sách **Ứng dụng khống chế**, bấm **Thêm**. Hộp **Khống chế ứng dụng** mở ra.
2. Chọn **Kiểu khống chế**:  **Cấm ứng dụng theo tên** (mặc định): cấm mọi chương trình có tên tập tin này. Gõ tên (ví dụ **cheatengine.exe**) hoặc bấm **Chọn tập tin**. **Cấm ứng dụng theo nội dung file**: bấm **Chọn tập tin** để chọn đúng tập tin chương trình (lấy từ máy quầy hoặc USB). Chương trình bị cấm theo nội dung, nên khách đổi tên tập tin vẫn bị cấm.
3. Ghi **Mô tả** để nhớ lý do (ví dụ "Phần mềm hack game").
4. Nếu chỉ muốn cấm chương trình khi máy đang trống, chọn **Chỉ áp dụng đối với máy trạm AVAILABLE** (xem dưới).
5. Bấm **Thêm**.

Chương trình đang chạy trên một máy thì cấm nhanh được ở hộp Các ứng dụng trên máy, nút **Cấm ứng dụng này** (mục [9.4](09-dieu-khien-may-tram.md#94-ứng-dụng-đang-chạy-âm-lượng-ghi-chú)).

**Sửa** đổi được tên, mô tả và ô "Chỉ áp dụng đối với máy trạm AVAILABLE"; kiểu khống chế không đổi được (muốn đổi thì xóa rồi thêm lại).

> [!NOTE]
> **Chỉ áp dụng đối với máy trạm AVAILABLE**
>
> Chương trình chỉ bị cấm khi máy không có khách (đang ở màn hình khóa); khi có khách đăng nhập thì được chạy bình thường. Tùy chọn này đi cùng **Cài đặt › Máy trạm › Hẹn giờ › Thời gian đóng tất cả ứng dụng**: máy trống quá số phút đặt ở đó thì mọi ứng dụng bị đóng, trừ ứng dụng cho phép.

### Cho phép một chương trình

Ở danh sách **Ứng dụng cho phép**, bấm **Thêm**, gõ tên tập tin hoặc **Chọn tập tin**, ghi Mô tả, bấm Thêm. Dùng cho chương trình quán cần luôn chạy (phần mềm chơi nhạc, trình điều khiển tay cầm…): khi quầy hay khách bấm Đóng tất cả ứng dụng, chương trình này không bị đóng.

- Tên được so sánh không phân biệt chữ hoa, chữ thường. Tên trùng trong cùng danh sách sẽ bị báo "Ứng dụng '…' đã tồn tại."
- Danh sách cho phép chỉ miễn luật cấm **theo tên**. Chương trình bị cấm theo nội dung mà bị đổi tên thành tên một ứng dụng cho phép vẫn bị cấm.
- Các chương trình của Kzone Billing và của Windows luôn được miễn, không cần thêm vào danh sách.

> [!IMPORTANT]
> **Chương trình chạy từ ổ mạng**
>
> Nếu máy trạm không đọc được nội dung tập tin (chương trình chạy từ ổ mạng không cho đọc), luật theo nội dung không áp với chương trình đó; luật theo tên vẫn áp. Với game, công cụ chạy từ ổ mạng, nên cấm theo tên.

## 10.2 Khống chế website

Mở **Quản lý › Khống chế › Khống chế Website**. Bảng có các cột Địa chỉ, Tên website, Thời gian cập nhật, Cấm (Có / Không), Mô tả. Trên bảng, từ trái sang: ô tìm (gõ địa chỉ hoặc tên website), các nút **Thêm**, **Sửa**, **Xóa**, **Nhập từ tệp**; bên phải là **Làm mới**. Sau khi cài, danh sách trống.

<p align="center"><img src="anh/h10-02.png" alt="Khống chế Website"><br><sub>Hình 10.2 Khống chế Website</sub></p>

### Thêm một website

1. Bấm **Thêm**.
2. **Địa chỉ website (*)**: ghi tên miền, ví dụ **webden.com**. Có thể dán cả địa chỉ như **https://www.webden.com/**; phần mềm tự bỏ **https://**, **www.**, dấu **/** ở cuối và đổi về chữ thường.
3. **Tên website** (không bắt buộc): từ khóa có trong tiêu đề trang cần cấm.
4. **Mô tả**: ghi chú cho mình.
5. Giữ dấu chọn ở **Cấm trang này**, rồi bấm **Thêm**.

Máy trạm chặn trang khi địa chỉ đang mở **chứa** địa chỉ đã ghi, **hoặc** tiêu đề cửa sổ trình duyệt chứa Tên website đã ghi (không phân biệt chữ hoa, chữ thường).

> [!IMPORTANT]
> **Cẩn thận với từ khóa ngắn**
>
> Nếu chỉ ghi một từ (không phải tên miền) thì mọi trang có từ đó trong địa chỉ đều bị chặn. Đừng dùng từ quá ngắn như "ww", "h". Tương tự, Tên website chung chung như "Web đen" sẽ chặn mọi trang có cụm đó trong tiêu đề.

- **Sửa** (hộp "Sửa website"): đổi được địa chỉ, tên, mô tả và ô Cấm. Bỏ chọn **Cấm trang này** để tạm thôi chặn một trang mà không xóa nó khỏi danh sách.
- **Xóa**: chọn được nhiều dòng (giữ <kbd>Ctrl</kbd> hoặc <kbd>Shift</kbd>) rồi xóa một lần.
- Địa chỉ trùng bị báo "Địa chỉ website '…' đã tồn tại.". Danh sách tối đa 5.000 địa chỉ.

### Thêm nhanh

Thấy khách vào trang không phù hợp: chép địa chỉ trên trình duyệt, chuột phải vào bảng Khống chế Website (trên một dòng hay vùng trống) › **Thêm nhanh**, dán vào ô **Địa chỉ**. Quầy tự lấy tên miền và hiện dưới ô, ví dụ dán **https://www.webden.com/video/123?ref=abc** thì hiện "Sẽ cấm: webden.com". Bấm **Cấm**: trang được thêm vào danh sách với ô Cấm bật sẵn, áp ngay cho mọi máy. Tên miền con được giữ nguyên (**m.webden.com**); muốn cấm theo từ khóa hay chỉ một trang cụ thể thì dùng **Thêm**.

### Nhập nhiều website từ tệp

1. Bấm **Nhập từ tệp**. Hộp **Nhập danh sách website** mở ra.
2. Dán danh sách vào ô, mỗi dòng một địa chỉ; hoặc bấm **Chọn tệp .txt** để đổ nội dung một tệp văn bản vào ô (tệp tối đa 2 MB). Dòng trống và dòng bắt đầu bằng **#** được bỏ qua.
3. Xem lại rồi bấm **Nhập**.

Phần mềm báo số website đã thêm, số địa chỉ đã có bị bỏ qua và các dòng không hợp lệ (kèm số dòng để bạn sửa). Website nhập từ tệp không có Tên website, để tránh chặn nhầm theo tiêu đề.

Trình duyệt được giám sát: Edge, Chrome, Cốc Cốc, Firefox, Opera, Brave.

## 10.3 Khống chế thời gian (khung giờ, độ tuổi)

Khống chế thời gian giới hạn giờ dùng máy của hội viên, nhân viên theo độ tuổi, ví dụ không cho hội viên dưới 18 tuổi chơi sau 22 giờ. Khách vãng lai, Thẻ Combo, Người Quản Lý và phiên ADMIN không chịu luật này.

Mở **Quản lý › Khống chế › Khống chế thời gian**: danh sách tên luật, nút **Thêm**, **Sửa**, **Xóa**, **Làm mới**. Mọi nhân viên dùng được mục này, không cần cấp quyền.

### Tạo luật

1. Bấm **Thêm**. Hộp **Khống chế thời gian** mở ra.
2. Ô **Khống chế thời gian**: tên luật, ví dụ "Dưới 18 tuổi".
3. **Tuổi**: chọn phép so sánh (&lt;, &lt;=, =, &gt;, &gt;=) và số tuổi, ví dụ **&lt; 18**.
4. **Nhóm**: &lt;Tất cả&gt;, Hội viên hoặc Nhân viên.
5. **Lịch giờ được đăng nhập**: bảng 7 ngày (Chủ nhật tới Thứ bảy) × 24 giờ; mỗi ô là một giờ. Bấm một ô để đổi giữa "Được đăng nhập." và "Không được đăng nhập.". Luật mới có mọi ô được đăng nhập. Ví dụ: đổi các ô từ 22 tới 23 giờ và từ 0 tới 5 giờ của cả 7 ngày thành không được đăng nhập.
6. Bấm **Thêm** để lưu luật.
7. Bấm **Áp dụng** và xác nhận để gán luật cho các tài khoản.

<p align="center"><img src="anh/h10-03.png" alt="Khống chế thời gian"><br><sub>Hình 10.3 Khống chế thời gian</sub></p>

> [!IMPORTANT]
> **Thêm, Cập nhật chỉ lưu luật**
>
> Luật chỉ có tác dụng sau khi bấm **Áp dụng**: mọi tài khoản hiện có thỏa Tuổi và Nhóm được gán luật này ở ô **Khống chế TG**. Tài khoản tạo sau đó không được gán tự động; chọn luật ở ô Khống chế TG khi tạo, sửa hội viên ([chương 6](06-hoi-vien.md)). Tài khoản không có Ngày sinh không được gán khi Áp dụng (vẫn gán tay được).

- **Hủy áp dụng**: đưa mọi tài khoản đang mang luật này về &lt;None&gt; (không bị khống chế). Xóa luật cũng vậy.
- Một tài khoản chỉ mang một luật; bấm Áp dụng luật khác thì luật áp dụng sau cùng có hiệu lực.
- Tuổi tính theo Ngày sinh của tài khoản và ngày hiện tại của máy quầy; giờ cũng theo đồng hồ máy quầy.
- Sửa luật, Áp dụng, Hủy áp dụng có hiệu lực ngay, kể cả với khách đang chơi.

### Khi tới giờ cấm

- Hội viên đăng nhập vào giờ không được phép: không vào được, màn hình khóa báo "Bạn không được sử dụng máy vào lúc này!".
- Đang chơi mà tới đầu một giờ không được phép: phiên kết thúc đúng lúc đó như khi khách Đăng xuất (tiền tính tới mốc đó), máy về màn hình khóa với cùng câu báo. **Không có cảnh báo trước**, và thời gian Còn lại trên bảng điều khiển không tính tới mốc này, nên hãy nhắc khách trước giờ cấm.

## 10.4 Chức năng hệ thống máy trạm

Mở **Cài đặt › Máy trạm › Chức năng hệ thống máy trạm**. Khối có hai danh sách: **Chức năng** (được dùng) bên trái và **Chức năng cấm** bên phải. Chọn một hay nhiều mục rồi dùng các nút ở giữa:

<table>
<tr><th>Nút</th><th>Việc</th></tr>
<tr><td><kbd>&gt;&gt;</kbd></td><td>Cấm tất cả</td></tr>
<tr><td><kbd>&gt;</kbd></td><td>Cấm mục đã chọn</td></tr>
<tr><td><kbd>&lt;</kbd></td><td>Cho phép mục đã chọn</td></tr>
<tr><td><kbd>&lt;&lt;</kbd></td><td>Cho phép tất cả</td></tr>
</table>

Đổi xong, bấm **Lưu** (hoặc **Hoàn tác** để trả về như cũ). Hai nút này chỉ hiện khi bạn đã đổi.

<p align="center"><img src="anh/h10-04.png" alt="Chức năng hệ thống máy trạm"><br><sub>Hình 10.4 Chức năng hệ thống máy trạm</sub></p>

Có 26 mục. Mặc định sau cài:

<table>
<tr><th>Mặc định</th><th>Mục</th></tr>
<tr><td>Được dùng (9)</td><td>Biểu tượng trên Desktop, Control Panel, Nút Start, TaskBar, Khởi động Safe mode, Shutdown, Log off, Restart, Administrative Tools, TaskBar and Start Menu Properties, Folder Options.</td></tr>
<tr><td>Cấm (17)</td><td>DOS Command Prompt, Windows Task Manager, Registry Editor, Group Policy, System Configuration Utility, Computer Management, Display Properties, User Account, Add Or Remove Programs, Automatic Updates, Windows Security Center, Windows FireWall, System Properties, Đồng hồ hệ thống, Internet Options, Services, Power Option.</td></tr>
</table>

Một số điều cần biết:

- Cấm **DOS Command Prompt** chặn cả PowerShell, Windows Terminal. Cấm **Windows Task Manager** chặn cả <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Esc</kbd>. Cấm **Nút Start** tắt luôn phím Windows.
- Cấm **Đồng hồ hệ thống** là chặn chỉnh ngày giờ; đồng hồ trên thanh tác vụ vẫn hiện.
- Cấm **Biểu tượng trên Desktop** thì ẩn các biểu tượng trên màn hình nền.
- Muốn khách không tự tắt, khởi động lại máy (kể cả vào Safe mode qua màn hình khôi phục) thì cấm **Shutdown, Log off, Restart**.
- <kbd>Alt</kbd>+<kbd>Tab</kbd>, <kbd>Alt</kbd>+<kbd>F4</kbd> không bị chặn.
- Khi máy trạm không nối được máy chủ mà đang ở màn hình khóa, máy tự cấm cả 26 mục cho an toàn.

> [!IMPORTANT]
> **Giới hạn**
>
> Chặn chức năng Windows chỉ chặn các lối mở thông thường (Run, bấm đúp, menu Start, Control Panel, Settings). Một chương trình khác mở công cụ đó thì có thể không bị chặn; chương trình lạ nên cấm thêm ở Quản lý ứng dụng (mục [10.1](#101-quản-lý-ứng-dụng)).

## 10.5 Thay đổi được áp xuống máy trạm thế nào

<table>
<tr><th>Thay đổi</th><th>Bấm gì</th><th>Máy trạm nhận khi nào</th></tr>
<tr><td>Quản lý ứng dụng</td><td>Thêm, Sửa, Xóa (không có bước xác nhận riêng)</td><td>Ngay, với mọi máy đang kết nối.</td></tr>
<tr><td>Khống chế Website</td><td>Thêm, Sửa, Xóa, Nhập</td><td>Ngay, với mọi máy đang kết nối. Dòng có Cấm "Không" không áp.</td></tr>
<tr><td>Khống chế thời gian</td><td>Áp dụng, Hủy áp dụng (Thêm, Cập nhật chỉ lưu luật)</td><td>Ngay; máy chủ tự kiểm giờ mỗi phút, không cần gửi xuống máy trạm.</td></tr>
<tr><td>Chức năng hệ thống máy trạm</td><td>Lưu</td><td>Ngay, với mọi máy đang kết nối.</td></tr>
</table>

Máy đang tắt lúc bạn đổi (kể cả máy khởi động qua mạng) nhận danh sách mới khi bật lên và nối vào máy chủ. Không cần khởi động lại máy trạm.

## 10.6 Khách thấy gì khi bị chặn

<table>
<tr><th>Bị chặn</th><th>Máy trạm làm gì</th><th>Khách thấy</th></tr>
<tr><td>Ứng dụng</td><td>Đóng chương trình trong khoảng 1 giây.</td><td>"Ứng dụng này đã bị chặn bởi người quản lý." kèm tên tập tin.</td></tr>
<tr><td>Website</td><td>Đóng tab đang mở trang đó.</td><td>"Trang web này đã bị chặn bởi người quản lý." kèm tên miền.</td></tr>
<tr><td>Chức năng Windows</td><td>Không mở được, hoặc mục bị ẩn.</td><td>Mục bị ẩn, hoặc Windows báo thao tác bị hạn chế.</td></tr>
<tr><td>Giờ cấm</td><td>Không cho đăng nhập, hoặc kết thúc phiên.</td><td>"Bạn không được sử dụng máy vào lúc này!" trên màn hình khóa.</td></tr>
</table>

Câu báo chặn ứng dụng, website hiện trong một ô nhỏ ở **góc dưới phải màn hình**, không chiếm bàn phím, chuột của khách, không có âm báo, tự tắt sau 6 giây (khách bấm vào ô để tắt ngay). Khách cố mở lại cùng thứ đó thì ô hiện thêm số lần "×2", "×3"…

Máy trống (đang ở màn hình khóa) vẫn đóng ứng dụng bị cấm nhưng không hiện câu báo và không ghi nhật ký. Khách tự khóa máy thì ứng dụng cấm vẫn bị đóng, không hiện ô báo nhưng vẫn báo về quầy.

## 10.7 Nhật ký Chặn và Website

Mỗi lần máy đang có khách bị chặn một website hay một ứng dụng, quầy ghi một dòng vào **Nhật ký chặn** để bạn biết ai cố vào chỗ cấm. Cùng một thứ bị chặn lặp lại trong 60 giây chỉ ghi một dòng.

- Trên lưới máy, máy có lượt bị chặn trong phiên hiện **dấu chặn** kèm số lần sau tên máy. Bấm vào dấu này để mở Nhật ký chặn của máy đó. Quầy không phát âm báo, không bật hộp.
- Xem toàn bộ: **Tra cứu › Nhật ký › Chặn**. Cột Thời điểm, Máy, Người dùng, Loại (Website / Ứng dụng), Nội dung. Lọc theo Từ, Đến, Loại; tìm theo Tên máy, Người dùng hoặc Nội dung.
- Website khách đã vào (không chỉ trang bị chặn): **Tra cứu › Nhật ký › Website**, có tên đăng nhập, họ tên, máy, website và thời điểm truy cập. Khách vãng lai ghi tên máy.
- Xem nhanh cho một máy: chuột phải máy › **Hiển thị máy trạm** › **Nhật ký website máy trạm** hoặc **Nhật ký chặn**.
- **Xóa nhật ký** (xóa từ ngày chọn trở về trước) cần quyền Xóa nhật ký website.

Chi tiết các nhật ký: mục [11.3](11-tra-cuu-nhat-ky-va-bao-cao.md#113-nhật-ký-hệ-thống-dòng-thời-gian-website-chặn-máy-chủ).

---

[← Chương 9. Điều khiển máy trạm](09-dieu-khien-may-tram.md) · [Mục lục](README.md) · [Chương 11. Tra cứu: nhật ký và báo cáo →](11-tra-cuu-nhat-ky-va-bao-cao.md)
