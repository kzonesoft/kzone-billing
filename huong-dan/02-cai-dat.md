# Chương 2. Cài đặt

## 2.1 Chuẩn bị

### Yêu cầu máy

<table>
<tr><th>Máy</th><th>Hệ điều hành</th><th>Cấu hình, màn hình</th></tr>
<tr><td>Máy chủ (máy quầy)</td><td>Windows 10 hoặc 11, 64-bit</td><td>Tối thiểu 4 nhân, 8 GB RAM, ổ SSD. Màn hình từ 1600×900 trở lên; màn 1366×768 vẫn dùng tạm được nhưng chật.</td></tr>
<tr><td>Máy trạm</td><td>Windows 10 hoặc 11 bản Pro, LTSC hoặc Enterprise, 64-bit</td><td>Màn hình nên từ 1920×1080. Dùng được cho máy có ổ cứng và máy khởi động qua mạng (bootrom).</td></tr>
</table>

- Tất cả các máy cùng một mạng LAN. Kzone Billing không cần Internet để chạy. Chỉ cần Internet trong hai trường hợp: máy chưa có Microsoft Edge WebView2 Runtime (bộ cài sẽ tự tải về), và để máy chủ tự lấy giờ chuẩn mỗi lần khởi động (xem [chương 14](14-cau-hoi-thuong-gap-xu-ly-su-co.md)).
- Không cài phần mềm máy chủ và phần mềm máy trạm trên cùng một máy: bộ cài sẽ báo và dừng.
- Cần tài khoản Windows có quyền quản trị (Administrator) để chạy bộ cài.
- Mỗi máy trạm phải có **tên máy tính (Computer name) khác nhau**: quầy hiện máy theo tên này. Hai máy cùng tên mà cùng bật thì máy sau không vào được danh sách.

### Đặt địa chỉ IP tĩnh cho máy chủ

Máy trạm tìm máy chủ theo địa chỉ IP, nên IP của máy chủ không được đổi. Máy trạm dùng IP tĩnh hay tự động đều được.

1. Trên máy chủ, bấm <kbd>Windows</kbd> + <kbd>R</kbd>, gõ **ncpa.cpl**, bấm Enter.
2. Bấm chuột phải vào card mạng đang dùng › **Properties**.
3. Chọn **Internet Protocol Version 4 (TCP/IPv4)** › **Properties**.
4. Chọn **Use the following IP address**, nhập địa chỉ IP (vd 192.168.1.10), Subnet mask (thường 255.255.255.0), Default gateway (địa chỉ modem, vd 192.168.1.1) và DNS. Chọn một địa chỉ nằm ngoài dải modem tự cấp để không trùng máy khác.
5. Bấm **OK**. Ghi lại địa chỉ IP này: cần nhập khi cài máy trạm.

### Tường lửa

Máy trạm nối vào máy chủ qua cổng **25250** (TCP). Bộ cài máy chủ tự thêm luật cho phép cổng này vào Windows Firewall, bạn không phải làm gì. Nếu máy chủ có phần mềm diệt virus hay tường lửa khác, hãy cho phép chương trình **KzoneBillingService.exe** trong thư mục cài (hoặc cổng 25250) ở phần mềm đó.

### Bộ cài cần có

<table>
<tr><th>Tệp</th><th>Dùng để</th></tr>
<tr><td>KzoneBillingServer-Setup-<i>phiên bản</i>.exe</td><td>Cài trên máy chủ.</td></tr>
<tr><td>KzoneBillingClient-Setup-<i>phiên bản</i>.exe</td><td>Cài trên từng máy trạm (hoặc trên máy gốc của hệ thống bootrom).</td></tr>
<tr><td>KzoneBillingResetPassword.exe</td><td>Công cụ đặt lại mật khẩu Người Quản Lý. Không cần cài; hãy cất tệp này ở nơi an toàn (USB, ổ khác), chỉ dùng khi quên mật khẩu (mục 3.1).</td></tr>
</table>

## 2.2 Cài máy chủ (máy quầy)

1. Chạy **KzoneBillingServer-Setup-*phiên bản*.exe**, bấm **Yes** khi Windows hỏi quyền quản trị.
2. Bấm **Tiếp theo** qua các trang. Ở trang **Chọn vị trí cài đặt**, mặc định là **C:\Program Files\Kzone Billing Server**; nên để nguyên.
3. Ở trang **Các thiết lập bổ sung**, chọn các ô:  **Tự chạy chương trình khi đăng nhập Windows**: màn hình quầy tự mở khi đăng nhập Windows. Nên giữ. **Tạo lối tắt trên màn hình nền**: tạo biểu tượng "Kzone Billing" trên Desktop.
4. Bấm **Cài đặt**. Nếu máy chưa có Microsoft Edge WebView2 Runtime, bộ cài tự tải và cài (cần Internet lúc này). Không tải được thì bộ cài báo "Không cài được Microsoft Edge WebView2 Runtime… Hãy kết nối Internet rồi cài lại."
5. Nếu thư mục cài đã có dữ liệu từ lần cài trước, bộ cài hỏi **"Cơ sở dữ liệu đang tồn tại, bạn có muốn giữ lại không?"**. Chọn **Có** để giữ dữ liệu cũ (thường là vậy). Chọn **Không** để bắt đầu với dữ liệu trống; dữ liệu cũ không bị xóa mà được đổi tên thành thư mục **Data-cu-***ngày-giờ* trong thư mục cài.
6. Giữ dấu tích ở ô **Mở chương trình Kzone Billing** rồi bấm **Hoàn tất**. Màn hình quầy mở ra; tiếp tục ở mục [3.1](03-lam-quen-voi-man-hinh-quay.md#31-lần-đầu-mở-quầy-tạo-người-quản-lý).

<p align="center"><img src="anh/h2-01.png" alt="Bộ cài máy chủ"><br><sub>Hình 2.1 Bộ cài máy chủ</sub></p>

Cài xong, máy chủ có dịch vụ nền **Kzone Billing Service**: tự chạy mỗi khi bật Windows (kể cả khi chưa ai đăng nhập), tự chạy lại nếu bị lỗi. Bạn không cần mở nó bằng tay.

> [!IMPORTANT]
> **Bộ cài báo lỗi**
>
> "Máy này đã cài phần mềm máy trạm Kzone Billing…": bạn đang cài lên một máy trạm; hãy cài trên máy khác, hoặc gỡ phần mềm máy trạm trước.<br> "Không hoàn tất bước cài đặt: … (mã …)": một bước (tạo dịch vụ, mở tường lửa…) không chạy được; chạy lại bộ cài, vẫn lỗi thì gửi thư mục **Logs** trong thư mục cài cho người hỗ trợ.

### Dữ liệu nằm ở đâu

<table>
<tr><th>Thư mục (trong thư mục cài)</th><th>Chứa</th></tr>
<tr><td>Data</td><td>Dữ liệu của quán (đã mã hóa). Không xóa, không sửa bằng tay.</td></tr>
<tr><td>BackupDB</td><td>Các bản sao lưu: bản tự động mỗi giờ, bản theo lịch và bản lưu tay (nếu bạn không chọn nơi khác). Xem mục 12.3, 12.4.</td></tr>
<tr><td>Logs</td><td>Nhật ký kỹ thuật, dùng khi cần nhờ người hỗ trợ.</td></tr>
</table>

## 2.3 Cài máy trạm

1. Trên máy trạm, đăng nhập Windows bằng tài khoản có quyền quản trị, chạy **KzoneBillingClient-Setup-*phiên bản*.exe**.
2. Chọn thư mục cài (mặc định **C:\Program Files\Kzone Billing Client**), bấm **Tiếp theo**.
3. Ở trang **Địa chỉ IP của Server**, nhập địa chỉ IP tĩnh của máy chủ (mục [2.1](#21-chuẩn-bị)). Để trống thì bộ cài báo "Vui lòng nhập địa chỉ IP của Server." Cài lại lên máy đã cài thì ô này điền sẵn địa chỉ cũ.
4. Bấm **Cài đặt**, chờ xong, bấm **Hoàn tất**.
5. **Khởi động lại máy**. Trước khi giao máy cho khách, đăng nhập Windows một lần bằng đúng tài khoản khách sẽ dùng (trên Windows 11, lần đầu đăng nhập một tài khoản mới có thể bật menu Start đè lên màn hình khóa).

<p align="center"><img src="anh/h2-02.png" alt="Nhập địa chỉ IP máy chủ khi cài máy trạm"><br><sub>Hình 2.2 Nhập địa chỉ IP máy chủ khi cài máy trạm</sub></p>

Cài xong, máy trạm có dịch vụ nền **Kzone Billing Client Service** chạy từ lúc bật Windows; màn hình khóa tự hiện khi đăng nhập Windows. Máy xuất hiện trên lưới quầy theo tên máy tính: lúc đầu hiện **Cảnh báo** vài giây (màn hình khóa đang mở), rồi **Sẵn sàng**.

### Việc nên làm sau khi cài

- **Đổi mật khẩu người quản lý máy trạm.** Mặc định là **kzone** / **kzone**; ai biết mật khẩu này cũng gỡ được mọi chặn trên máy. Đổi cho mọi máy cùng lúc ở quầy: Cài đặt › Máy trạm › Đổi mật khẩu ADMIN cho các máy trạm (mục [9.8](09-dieu-khien-may-tram.md#98-mật-khẩu-admin-máy-trạm-tiện-ích-quảng-cáo-hình-nền-khóa)).
- **Tắt hỏi mật khẩu Windows khi máy thức dậy**: trên máy trạm vào Settings › Accounts › Sign-in options, mục "If you've been away, when should Windows require you to sign in again?" chọn **Never**. Nếu không, máy ngủ rồi thức sẽ đòi mật khẩu Windows trong khi phiên vẫn đang tính tiền.
- Không cần tạo tài khoản Windows riêng: phần mềm chạy với tài khoản đang đăng nhập Windows, tài khoản thường hay Administrator đều được.

> [!NOTE]
> **Máy khởi động qua mạng (bootrom)**
>
> Cài phần mềm máy trạm một lần vào image qua máy super của hệ bootrom; một image chạy đúng trên mọi máy. Mỗi máy vẫn phải có tên máy tính riêng (hệ bootrom cấp). Cấu hình (địa chỉ IP máy chủ, mật khẩu người quản lý máy trạm mặc định) nằm trong image. Thay đổi làm trên máy sau khi khởi động sẽ mất khi máy khởi động lại, nên hãy đổi trên image. Cài tự động, không hỏi (dùng trong tập lệnh): **KzoneBillingClient-Setup-*phiên bản*.exe /VERYSILENT /SERVER=***IP máy chủ*.

### Đổi địa chỉ máy chủ trên một máy trạm

1. Ở màn hình khóa của máy trạm, đăng nhập bằng tài khoản người quản lý máy trạm (mặc định kzone / kzone).
2. Trên bảng điều khiển, bấm **Cài đặt**.
3. Sửa ô **Địa chỉ IP của Server**, bấm **Thay đổi** cạnh ô. Máy nối ngay sang địa chỉ mới.

## 2.4 Nâng cấp, gỡ bỏ

### Nâng cấp máy chủ

1. Chọn lúc vắng khách. Trong lúc cài, dịch vụ nền tạm dừng và màn hình quầy đóng lại. Máy trạm mất liên lạc ít phút nhưng vẫn đếm giờ; khi máy chủ chạy lại, tiền được tính đủ, không mất, không trùng.
2. Chạy bộ cài bản mới trên máy chủ, làm như mục [2.2](#22-cài-máy-chủ-máy-quầy).
3. Ở câu "Cơ sở dữ liệu đang tồn tại, bạn có muốn giữ lại không?" chọn **Có**.

Khi bản mới cần đổi cấu trúc dữ liệu, dịch vụ tự sao lưu dữ liệu trước khi đổi. Bạn cũng có thể chạy lại bộ cài cùng phiên bản để sửa bản cài bị hỏng.

> [!IMPORTANT]
> **Chọn nhầm "Không" khi nâng cấp**
>
> Dữ liệu cũ vẫn còn, ở thư mục **Data-cu-***ngày-giờ* trong thư mục cài. Đừng làm việc tiếp trên dữ liệu trống; hãy nhờ người hỗ trợ đưa thư mục cũ về, hoặc khôi phục từ bản sao lưu mới nhất trong **BackupDB** (mục [12.5](12-cai-dat-du-lieu-va-an-toan.md#125-khôi-phục-dữ-liệu)).

### Nâng cấp máy trạm

- Từ quầy, nâng cấp nhiều máy cùng lúc qua mạng: xem mục [9.6](09-dieu-khien-may-tram.md#96-nâng-cấp-phiên-bản-máy-trạm).
- Hoặc chạy bộ cài máy trạm bản mới trên từng máy; ô địa chỉ máy chủ đã điền sẵn.
- Máy bootrom: cập nhật trên image (nâng cấp từ quầy chỉ có tác dụng tới lần khởi động lại).

### Gỡ bỏ

- **Máy chủ**: Settings › Apps › Installed apps (hoặc Apps & features), chọn **Kzone Billing Server** › Uninstall. Gỡ không xóa dữ liệu, bản sao lưu, nhật ký: thư mục Data, BackupDB, Logs vẫn ở thư mục cài. Cài lại vào cùng thư mục thì bộ cài hỏi có giữ dữ liệu không.
- **Máy trạm**: phải tắt màn hình khóa trước. Đăng nhập người quản lý máy trạm, bấm **Cài đặt** › **Thoát**, rồi gỡ **Kzone Billing Client** trong danh sách ứng dụng của Windows. Chưa Thoát thì bộ gỡ báo "Hãy đăng nhập người quản lý máy trạm và chọn Thoát trước khi gỡ Kzone Billing Client."

---

[← Chương 1. Giới thiệu](01-gioi-thieu.md) · [Mục lục](README.md) · [Chương 3. Làm quen với màn hình quầy →](03-lam-quen-voi-man-hinh-quay.md)
