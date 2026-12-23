# Chương 14. Câu hỏi thường gặp, xử lý sự cố

## 14.1 Máy trạm và kết nối

### Máy trạm không hiện trên lưới quầy?

Kiểm lần lượt:

1. **Máy có bị ẩn không.** Bấm chuột phải vào vùng trống của lưới: nếu có mục **Hiện lại N máy đã ẩn**, bấm để hiện hết. Mỗi lần mở, quầy tự ẩn các máy mất kết nối không có khách. Kiểm cả ô tìm trên thanh lệnh: đang có chữ thì lưới chỉ hiện máy khớp.
2. **Máy trạm có màn hình khóa không.** Nếu không có, phần mềm máy trạm chưa được cài, hoặc đã bị Ngưng hoạt động hay Thoát. Cài lại (mục [2.3](02-cai-dat.md#23-cài-máy-trạm)) hoặc chạy **KzoneBillingClient.exe** trong thư mục cài máy trạm.
3. **Địa chỉ máy chủ trên máy trạm có đúng không.** Nếu đăng nhập mà màn hình khóa báo "Máy chủ không hoạt động!" thì máy trạm không nối được tới máy chủ. Đăng nhập người quản lý máy trạm (kzone / kzone nếu chưa đổi), bấm **Cài đặt**, xem ô **Địa chỉ IP của Server**, sửa rồi bấm **Thay đổi**.
4. **Hai máy có thông mạng không.** Trên máy trạm mở Command Prompt, gõ **ping** *IP máy chủ*. Không trả lời thì kiểm dây mạng, switch, IP của hai máy (cùng dải, vd 192.168.1.x).
5. **Máy chủ có chặn cổng 25250 không.** Bộ cài đã mở cổng trong Windows Firewall; nếu có phần mềm diệt virus, tường lửa khác trên máy chủ, cho phép **KzoneBillingService.exe** hoặc cổng TCP 25250.
6. **Dịch vụ nền trên máy chủ có chạy không.** Màn hình quầy hiện "Đã kết nối" ở dải tiêu đề là dịch vụ đang chạy. Nếu không, xem câu "Màn hình quầy báo chưa nối được dịch vụ" dưới.
7. **Tên máy có trùng không.** Quầy hiện máy theo tên máy tính. Máy mới trùng tên với một máy đang bật sẽ không được nhận; đổi tên một trong hai máy. Đổi tên máy tính thì quầy coi là máy mới.

<p align="center"><img src="anh/h14-01.png" alt="Đổi địa chỉ máy chủ tại máy trạm"><br><sub>Hình 14.1 Đổi địa chỉ máy chủ tại máy trạm</sub></p>

### Máy hiện "Cảnh báo", cột Ghi chú ghi "Giao diện máy trạm không chạy"?

Dịch vụ nền của máy trạm vẫn nối với máy chủ nhưng màn hình khóa không chạy (bị tắt, hoặc người quản lý máy trạm vừa Thoát, Ngưng hoạt động). Phiên đang có vẫn tính tiền. Dịch vụ máy trạm tự mở lại màn hình khóa nếu bị tắt; sau Thoát thì đăng nhập lại Windows (hoặc chạy KzoneBillingClient.exe) là có lại. Máy vừa bật cũng hiện Cảnh báo vài giây trước khi màn hình khóa lên.

### Máy đang chơi chuyển "Cảnh báo" rồi "Mất kết nối"?

Máy trạm không liên lạc được với máy chủ (rút dây mạng, switch hỏng…): sau 15 giây không liên lạc được, máy hiện Cảnh báo, sau 60 giây hiện Mất kết nối. Trên máy trạm khách vẫn chơi, đồng hồ vẫn chạy, máy trả trước hay hội viên hết tiền vẫn tự khóa đúng lúc. Ở quầy, cột Đã dùng và số tiền đứng ở lần liên lạc cuối.

- Nối lại được: phiên tiếp tục, thời gian tính đúng theo thời gian thật. Ví dụ khách chơi 10 phút, trong đó mất liên lạc 5 phút 22 giây: vẫn tính 10 phút.
- Cần tính tiền ngay khi máy đang mất liên lạc: vẫn Tính tiền được, nhưng chỉ tính tới lần liên lạc cuối; ô Ghi chú tự điền lý do. Nếu khách xác nhận đã chơi thêm, người có quyền sửa số tiền thực thu.

### Hội viên đăng nhập báo "Máy chủ không hoạt động!" hoặc "Không liên lạc được với máy chủ. Hãy thử lại sau."?

Máy trạm không nối được dịch vụ nền trên máy chủ: máy chủ đang tắt, dịch vụ chưa chạy, hoặc mạng có vấn đề (xem câu đầu mục này). Trong lúc đó, các máy trống vẫn nằm ở màn hình khóa và chặn mọi chức năng Windows; máy đang có khách vẫn chạy bình thường. Riêng việc đóng màn hình quầy (Thoát) hay bấm KHÓA thì **không** gây ra lỗi này.

### Khách tự tắt hoặc khởi động lại máy giữa chừng?

- Khoảng thời gian máy tắt không tính tiền với mọi loại khách.
- **Khách vãng lai** (trả sau, trả trước): phiên được giữ. Máy bật lại thì tự đăng nhập lại và tính tiếp, nếu bật ô "Tự động đăng nhập lại các máy trạm đang đăng nhập khách vãng lai bị khởi động lại." ở Cài đặt › Máy trạm › Các tiện ích điều khiển máy trạm (mặc định bật). Tắt ô này thì máy chờ nhân viên bấm **Đăng nhập lại** trên máy đó (tránh khách lợi dụng khởi động lại máy). Ví dụ chơi 2 phút 10 giây, máy tắt 8 phút 15 giây, chơi thêm 1 phút 13 giây: tính 3 phút.
- **Hội viên, Thẻ Combo**: khi máy bật lại, phiên kết thúc ở lần liên lạc cuối, trừ tiền tới đó; hội viên đăng nhập lại là phiên mới.
- **Máy không bật lại được** (hỏng): khách vãng lai trả sau thu bằng **Tính tiền** trên dòng máy, trả trước bằng **Xem hóa đơn và thanh toán**, hoặc **Khóa máy trạm** khi không trả lại tiền; thời gian tính tới lần liên lạc cuối dù bạn thu muộn. Phiên hội viên giữ tới khi nhân viên Khóa máy trạm hoặc hội viên đăng nhập máy khác.

## 14.2 Mất điện, máy chủ tắt

### Mất điện giữa chừng thì tiền của khách có mất không?

Không. Mọi thao tác đã làm xong (tính tiền, nạp tiền, bán hàng…) được lưu ngay lúc làm. Khi có điện lại, dịch vụ nền trên máy chủ tự chạy cùng Windows, các phiên đang mở được giữ nguyên.

- **Chỉ máy chủ mất điện** (máy trạm vẫn chạy): khách vẫn chơi, máy trạm đếm tiếp. Máy chủ chạy lại thì máy hiện Đang sử dụng ngay, cùng giờ bắt đầu; khoảng máy chủ tắt được tính đủ, không thiếu, không trùng. Ví dụ hội viên chơi 9 phút 10 giây, máy chủ tắt giữa chừng: vẫn trừ 10 phút như bình thường.
- **Cả quán mất điện**: như máy trạm tắt đột ngột (mục [14.1](#141-máy-trạm-và-kết-nối), câu khách tự tắt máy): không tính khoảng mất điện; khách vãng lai giữ phiên, tự đăng nhập lại khi có điện; khách trả trước không mất thời gian còn lại; phiên hội viên kết thúc ở lúc mất điện.
- Nếu khách trả trước không chờ được và muốn lấy lại tiền chưa dùng, bật ô **Trả lại tiền khi máy trạm mất kết nối (mất điện)** ở Cài đặt › Tính tiền › Giá và làm tròn › Giá tiền thấp nhất | Thiết lập thanh toán, rồi tất toán máy bằng Xem hóa đơn và thanh toán (mục [5.3](05-van-hanh-may-tram-hang-ngay.md#53-khách-vãng-lai-trả-tiền-trước)).

> [!NOTE]
> **Nên có UPS cho máy chủ**
>
> UPS giữ máy chủ chạy qua lúc chập điện ngắn, tránh tắt ngang. Dữ liệu cũng được tự sao lưu mỗi giờ vào thư mục BackupDB (mục [12.4](12-cai-dat-du-lieu-va-an-toan.md#124-lịch-lưu-trữ-dự-phòng)).

### Màn hình quầy bị tắt ngang?

Không ảnh hưởng tới tiền, vì tiền do dịch vụ nền tính và dịch vụ vẫn chạy. Dịch vụ tự mở lại màn hình quầy ở hộp Đăng nhập; đăng nhập rồi làm tiếp. Nếu quầy không tự mở, mở bằng biểu tượng Kzone Billing.

### Màn hình quầy báo "Chưa nối được dịch vụ Kzone Billing, đang thử lại…"?

Dịch vụ nền trên máy chủ chưa chạy. Nếu máy vừa bật, thường chỉ cần chờ thêm một chút. Nếu kéo dài quá vài phút:

1. Bấm <kbd>Windows</kbd>+<kbd>R</kbd>, gõ **services.msc**, bấm Enter.
2. Tìm **Kzone Billing Service**. Cột Status không phải Running thì chuột phải › **Start**.
3. Không chạy được thì khởi động lại máy chủ. Vẫn lỗi: gửi thư mục **Logs** trong thư mục cài cho người hỗ trợ.

### Dữ liệu báo lỗi, dịch vụ không chạy được vì dữ liệu hỏng?

Cách nhanh nhất là khôi phục bản sao lưu gần nhất (mục [12.5](12-cai-dat-du-lieu-va-an-toan.md#125-khôi-phục-dữ-liệu)): dịch vụ tự sao lưu mỗi giờ, giữ 6 bản gần nhất và một bản mỗi ngày trong 7 ngày gần nhất. Người hỗ trợ có thể thử sửa dữ liệu trước: dừng dịch vụ Kzone Billing Service, mở Command Prompt bằng quyền quản trị, vào thư mục cài, chạy **KzoneBillingService.exe db repair**, rồi chạy lại dịch vụ.

## 14.3 Giờ của máy chủ

### Đổi giờ Windows của máy chủ có làm sai tiền không?

Kzone Billing lấy giờ của máy chủ làm giờ chuẩn cho cả quán:

- **Số phút khách đã chơi** được đo bằng đồng hồ riêng, không nhảy theo giờ Windows: chỉnh giờ máy chủ không làm số phút đã chơi tăng hay giảm.
- Nhưng **giờ trên đồng hồ** quyết định: giá theo khung giờ, khung giờ cấm chơi, hạn dùng tài khoản và Thẻ Combo, ngày giờ ghi trong nhật ký và báo cáo. Chỉnh giờ sai thì các phần này sai theo.
- Mỗi lần dịch vụ khởi động (bật máy chủ), nếu có Internet, máy chủ tự lấy giờ chuẩn; lệch từ 5 giây thì tự chỉnh lại giờ Windows và ghi Nhật ký máy chủ (vd "Đặt lại giờ hệ thống theo máy chủ thời gian time.google.com, giờ cũ lệch +1:05:20"). Không có Internet thì máy chủ dùng giờ Windows đang có.
- Máy trạm tự theo giờ máy chủ mỗi lần nối vào; đổi giờ máy trạm không làm đổi thời gian, tiền của khách.
- Nếu giờ máy chủ bị chỉnh lệch từ một giờ trở lên so với lúc dịch vụ khởi động, mỗi lần tính tiền, nạp tiền hội viên, đăng nhập trả trước, thanh toán dịch vụ, chuyển sang trả trước đều bị ghi vào **Nhật ký máy chủ** (Tra cứu › Nhật ký › Máy chủ, chỉ Người Quản Lý xem). Người Quản Lý nên xem nhật ký này định kỳ.

> [!IMPORTANT]
> **Không chỉnh giờ máy chủ khi quán đang mở**
>
> Nếu giờ sai, hãy chỉnh lúc vắng khách, hoặc nối Internet rồi khởi động lại máy chủ để máy tự lấy giờ chuẩn. Đặt mật khẩu tài khoản Windows của máy chủ để nhân viên không tự chỉnh giờ.

## 14.4 Mật khẩu, quyền

### Quên mật khẩu Người Quản Lý?

Dùng công cụ đặt lại mật khẩu, các bước ở mục [3.1](03-lam-quen-voi-man-hinh-quay.md#31-lần-đầu-mở-quầy-tạo-người-quản-lý) (phần "Quên mật khẩu Người Quản Lý").

### Quên mật khẩu người quản lý máy trạm (kzone)?

Người Quản Lý đặt lại cho mọi máy từ quầy: Cài đặt › Máy trạm › Đổi mật khẩu ADMIN cho các máy trạm (mục [9.8](09-dieu-khien-may-tram.md#98-mật-khẩu-admin-máy-trạm-tiện-ích-quảng-cáo-hình-nền-khóa)). Máy đang tắt nhận mật khẩu mới khi bật lên và nối vào máy chủ.

### Nhân viên nhập sai mật khẩu quầy nhiều lần có bị khóa không?

Không. Quầy chỉ báo "Tên đăng nhập hoặc mật khẩu sai." mỗi lần. Nhân viên quên mật khẩu: Người Quản Lý vào Quản lý › Người dùng › Nhân viên, sửa mật khẩu cho nhân viên đó.

### Nhân viên thấy mục bị mờ, hoặc báo "Bạn không có quyền thực hiện chức năng này."?

Tài khoản đó chưa được cấp quyền. Người Quản Lý cấp ở Quản lý › Người dùng › Phân quyền nhân viên (mục [4.8](04-thiet-lap-ban-dau-lam-mot-lan.md#48-nhân-viên-và-phân-quyền)). Một số mục chỉ Người Quản Lý dùng được, không cấp cho nhân viên: sao lưu và khôi phục, làm gọn dữ liệu, Nhật ký máy chủ, Phân quyền nhân viên, Thẻ nạp tiền, giá tiền thấp nhất, hình nền màn hình khóa… Ở menu chuột phải của máy trạm, một số mục thiếu quyền bị ẩn hẳn thay vì mờ (vd Ghi giờ Miễn phí, Đăng nhập quyền ADMIN, Chuyển nhóm máy).

## 14.5 Cài đặt lại, chuyển máy chủ

### Cài lại Kzone Billing Server thì dữ liệu có mất không?

Không, nếu bạn trả lời **Có** ở câu "Cơ sở dữ liệu đang tồn tại, bạn có muốn giữ lại không?". Gỡ phần mềm cũng không xóa dữ liệu. Trả lời **Không** thì dữ liệu cũ được cất ở thư mục Data-cu-*ngày-giờ* trong thư mục cài, không bị xóa (xem mục [2.4](02-cai-dat.md#24-nâng-cấp-gỡ-bỏ)).

### Chuyển máy chủ sang máy mới?

1. **Chọn lúc đóng quán**: tính tiền hết các máy, thu hết máy còn nợ, máy chờ tính tiền. Phiên còn mở trong bản sao lưu sẽ bị đóng khi khôi phục ở máy mới.
2. **Sao lưu trên máy cũ**: Cài đặt › Dữ liệu › Sao lưu và khôi phục › Lưu dự phòng cơ sở dữ liệu, chọn nơi lưu là USB (hoặc lưu vào BackupDB rồi chép thư mục **Kzone***ngàytháng_giờ* vừa tạo sang USB).
3. **Tắt máy chủ cũ**: gỡ Kzone Billing Server trên máy cũ (dữ liệu vẫn còn trên đó để dự phòng) hoặc tắt hẳn máy, để không có hai máy chủ cùng chạy.
4. **Đặt IP tĩnh cho máy mới**, nên dùng đúng địa chỉ IP của máy chủ cũ: máy trạm sẽ tự nối sang mà không phải sửa gì.
5. **Cài Kzone Billing Server trên máy mới** (mục [2.2](02-cai-dat.md#22-cài-máy-chủ-máy-quầy)). Lần đầu mở quầy, tạo một Người Quản Lý tạm (mật khẩu tùy ý).
6. **Khôi phục**: Cài đặt › Dữ liệu › Sao lưu và khôi phục › Khôi phục dữ liệu, bấm **Khôi phục dữ liệu…**, trả lời **Có** ở hai câu hỏi; ở hộp chọn bản sao lưu bấm **Chọn thư mục khác…**, trỏ tới thư mục sao lưu trên USB, bấm **Khôi phục**.
7. Quầy báo "Khôi phục dữ liệu thành công vào thời điểm …" và về hộp Đăng nhập. Đăng nhập bằng tài khoản của máy cũ (tài khoản tạm ở bước 5 không còn).
8. Nếu máy mới dùng IP khác máy cũ: đổi địa chỉ máy chủ trên từng máy trạm (mục [2.3](02-cai-dat.md#23-cài-máy-trạm), "Đổi địa chỉ máy chủ trên một máy trạm"), hoặc trên image với máy bootrom.
9. Kiểm lại những gì gắn với máy: cài máy in trên máy mới rồi chọn lại ở Cài đặt › Quầy › Máy in; xem lại thư mục lưu ở Lịch lưu trữ dự phòng. Muốn giữ các bản sao lưu cũ thì chép thư mục BackupDB từ máy cũ sang.

> [!IMPORTANT]
> **Thẻ nạp tiền in sau lúc sao lưu**
>
> Khôi phục đưa dữ liệu về đúng lúc sao lưu. Thẻ nạp tiền tạo, in sau thời điểm đó không còn trong dữ liệu và có thể trùng mã với thẻ tạo mới: hãy hủy các thẻ giấy đó. Vì vậy nên sao lưu ngay trước khi chuyển.

---

[← Chương 13. Máy trạm nhìn từ phía khách](13-may-tram-nhin-tu-phia-khach.md) · [Mục lục](README.md)
