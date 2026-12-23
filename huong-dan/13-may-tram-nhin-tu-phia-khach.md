# Chương 13. Máy trạm nhìn từ phía khách

Chương này mô tả những gì khách thấy và làm được ở máy trạm, để chủ phòng máy và nhân viên biết cách hướng dẫn khách, và hiểu các câu báo mà khách đọc lại cho quầy.

## 13.1 Màn hình khóa

Máy không có ai dùng (hoặc khách vừa hết giờ) thì màn hình khóa che toàn bộ màn hình. Màn hình khóa có hình nền chung của phòng máy (đặt ở quầy, mục [9.8](09-dieu-khien-may-tram.md#98-mật-khẩu-admin-máy-trạm-tiện-ích-quảng-cáo-hình-nền-khóa)), tên máy và dải báo ở dưới.

<p align="center"><img src="anh/h13-01.png" alt="Màn hình khóa và hộp Đăng nhập"><br><sub>Hình 13.1 Màn hình khóa và hộp Đăng nhập</sub></p>

- Nhấn phím bất kỳ hoặc nhấp chuột để mở hộp **Đăng nhập** ở giữa màn hình.
- Hộp có hai thẻ **Đăng nhập** · **Nạp thẻ**, ô Tên đăng nhập, Mật khẩu, các nút **Đăng nhập**, **Thông tin** (giới thiệu ngắn về hội viên và hai kiểu khách vãng lai), **Đóng**.
- Tin nhắn quầy gửi tới máy đang khóa hiện thành hộp **Giao tiếp** "Tin nhắn từ người quản lý:".
- Dải báo dưới màn hình cho biết tình trạng máy, ví dụ "Máy chủ không hoạt động!" khi máy không nối được với máy chủ, "Hết giờ!" khi phiên vừa đóng vì hết tiền.

Khách vãng lai không đăng nhập ở đây: quầy mở máy cho khách ([chương 5](05-van-hanh-may-tram-hang-ngay.md)). Tài khoản nhân viên, Người Quản Lý của quầy cũng không đăng nhập được ở máy trạm.

## 13.2 Đăng nhập: hội viên, Thẻ Combo

Hội viên gõ tên đăng nhập, mật khẩu của mình; khách Thẻ Combo gõ Tài khoản, Mật khẩu in trên phiếu. Cả hai dùng chung một hộp. Tên đăng nhập tự hiện chữ hoa khi gõ; mật khẩu có phân biệt chữ hoa, chữ thường. Bấm **Đăng nhập** hoặc <kbd>Enter</kbd>; trong lúc gửi nút hiện "Vui lòng đợi một chút!".

### Câu báo khi không vào được

<table>
<tr><th>Câu báo</th><th>Lý do, cách xử lý</th></tr>
<tr><td>Tên đăng nhập không đúng!</td><td>Không có tài khoản tên này. Kiểm lại tên.</td></tr>
<tr><td>Mật khẩu không đúng!</td><td>Sai mật khẩu. Hội viên quên mật khẩu: quầy đặt lại (mục 6.7). Khách combo mất phiếu: quầy cấp mật khẩu mới (mục 8.10).</td></tr>
<tr><td>Bạn hãy đi gặp người quản lý!</td><td>Tài khoản bị bỏ tích Cho phép sử dụng (mục 6.2).</td></tr>
<tr><td>Tài khoản này đã hết hạn sử dụng!</td><td>Hội viên đã quá Ngày hết hạn, hoặc Thẻ Combo đã quá thời hạn.</td></tr>
<tr><td>Bạn không còn đủ tiền để sử dụng máy!</td><td>Số dư nhỏ hơn giá tối thiểu. Khách nạp thêm tiền.</td></tr>
<tr><td>Số dư không đủ cho 1 phút sử dụng. Vui lòng nạp thêm tiền!</td><td>Số dư không đủ tiền một phút chơi.</td></tr>
<tr><td>Tài khoản này đang được sử dụng ở máy khác!</td><td>Tài khoản đang mở ở máy khác. Đăng xuất ở máy kia trước. (Máy kia đã tắt, mất mạng thì phần mềm tự đóng phiên cũ và cho vào.)</td></tr>
<tr><td>Máy đang có người sử dụng!</td><td>Máy này đang có phiên (ví dụ quầy vừa mở máy cho khách khác).</td></tr>
<tr><td>Bạn không được sử dụng máy vào lúc này!</td><td>Ngoài khung giờ được phép của khống chế thời gian (mục 10.3).</td></tr>
<tr><td>Thẻ Combo không dùng được ở máy này! · Thẻ Combo chưa tới thời hạn sử dụng! · Thẻ Combo chỉ dùng được từ %1 giờ đến %2 giờ!</td><td>Điều kiện của Thẻ Combo (mục 8.11).</td></tr>
<tr><td>Máy chủ không hoạt động!</td><td>Máy trạm không nối được tới máy chủ (xem chương 14).</td></tr>
</table>

### Ngôn ngữ

Màn hình khóa không có nút đổi ngôn ngữ. Khách đang chơi chọn ngôn ngữ ở bảng điều khiển (nút **English** / mục Ngôn ngữ ở khay): Tiếng Việt hoặc English. Ngôn ngữ đã chọn áp dụng cho bảng điều khiển, các hộp và màn hình khóa tới hết phiên; khi máy về chờ khách mới thì trở lại Tiếng Việt.

## 13.3 Nạp thẻ tại màn hình khóa

Hội viên hết tiền có thể nạp thẻ nạp tiền ngay ở màn hình khóa mà không cần ra quầy:

1. Mở hộp Đăng nhập, chọn thẻ **Nạp thẻ**. Hộp chuyển thành **Nạp tiền**, có câu nhắc "Nạp sai quá 5 lần chức năng nạp thẻ của máy này sẽ tạm thời bị khóa."
2. Gõ **Tên đăng nhập** (giữ từ hộp Đăng nhập nếu đã gõ) và **Mã thẻ** vào ba ô. Nếu dán cả mã dạng XXXX-XXXX-XXXX vào ô đầu, mã tự tách ra ba ô.
3. Bấm **Nạp tiền**. Thành công: "Nạp thẻ thành công: +50.000 vào tài khoản HV03."; sau đó khách đăng nhập để vào chơi.

Nếu mã gõ sai dạng (thường do bộ gõ tiếng Việt đang bật làm đổi chữ), máy báo "Mã thẻ nạp không đúng định dạng!" và không tính là một lần sai; khách tắt bộ gõ rồi gõ lại. Các câu báo khác: xem bảng ở mục [8.5](08-the-nap-tien-va-the-combo.md#85-hội-viên-nạp-thẻ-ở-máy-trạm).

## 13.4 Bảng điều khiển trong phiên

Khách vào máy thì màn hình khóa biến mất, bảng điều khiển nhỏ hiện ở góc trên bên phải màn hình (không kéo đi được). Nút **Giấu đi** thu bảng xuống khay hệ thống; nhấp đúp biểu tượng ở khay để hiện lại.

<p align="center"><img src="anh/h13-02.png" alt="Bảng điều khiển của khách"><br><sub>Hình 13.2 Bảng điều khiển của khách</sub></p>

### Thời gian và tiền

<table>
<tr><th>Loại khách</th><th>Bảng hiện</th></tr>
<tr><td>Hội viên</td><td>Thời gian còn lại (số lớn, đếm lùi), Số tiền còn lại, Thời gian sử dụng, Số tiền sử dụng, Phí dịch vụ, Tổng thanh toán.</td></tr>
<tr><td>Khách vãng lai trả sau</td><td>Thời gian sử dụng (đếm lên), Thời gian phí (tiền giờ đã làm tròn), Phí dịch vụ, Tổng thanh toán.</td></tr>
<tr><td>Khách vãng lai trả trước</td><td>Thời gian còn lại đếm lùi theo phút, Thời gian sử dụng, Phí dịch vụ, Tổng thanh toán (tiền giờ đã trả lúc vào nên không tính lại).</td></tr>
<tr><td>Thẻ Combo</td><td>Như trả trước: số lớn là Thời gian còn lại, không có ô tiền giờ; khác trả trước ở chỗ nút Đăng xuất dùng được.</td></tr>
</table>

**Phí dịch vụ** là tiền các món quầy đã nhận mà chưa thu (với hội viên: nợ dịch vụ của tài khoản, gồm cả từ lần chơi trước). **Tổng thanh toán** là số khách phải trả ở quầy; nút **Chi tiết** mở hộp Chi tiết thanh toán liệt kê từng khoản. Nếu quầy bật hiển thị giá tối thiểu, bảng có thêm dòng Giá tối thiểu.

### Sắp hết tiền (hội viên)

- Không có cửa sổ cảnh báo. Còn 5 phút trở xuống thì số còn lại chuyển đỏ và bảng hiện dải "Sắp hết tiền. Nạp thêm để không bị ngắt." kèm nút Nạp tiền.
- Máy đọc giọng nữ tiếng Việt khi còn 5, 3 và 1 phút: "Tài khoản của bạn còn N phút sử dụng. Vui lòng nạp thêm tiền." Âm lượng theo loa của Windows.
- Hết tiền thì máy khóa đúng lúc số dư về 0, màn hình khóa báo "Hết giờ!".

### Các nút

<table>
<tr><th>Nút</th><th>Việc</th><th>Ai có</th></tr>
<tr><td>Giao tiếp</td><td>Nhắn tin với quầy (mục 13.8).</td><td>Mọi khách</td></tr>
<tr><td>Khách hàng</td><td>Thông tin khách hàng, Đổi mật khẩu, Nạp thẻ (mục 13.5).</td><td>Hội viên, khách vãng lai</td></tr>
<tr><td>Dịch vụ</td><td>Gọi món (mục 13.6).</td><td>Hội viên, khách vãng lai</td></tr>
<tr><td>Nạp tiền</td><td>Gửi yêu cầu nạp tiền cho quầy (mục 13.7).</td><td>Hội viên</td></tr>
<tr><td>Chính sách giá</td><td>Bảng giá, khuyến mãi nạp tiền, thông báo của chủ phòng máy (mục 13.10).</td><td>Mọi khách</td></tr>
<tr><td>Tiện ích</td><td>Độ phân giải màn hình, chuột, bàn phím, giao diện sáng/tối, đóng tất cả ứng dụng (mục 13.10).</td><td>Mọi khách</td></tr>
<tr><td>Giới thiệu</td><td>Phiên bản phần mềm máy trạm.</td><td>Mọi khách</td></tr>
<tr><td>Khóa máy</td><td>Khóa màn hình tạm khi rời chỗ (mục 13.9). Không hiện nếu quầy đã tắt chức năng này.</td><td>Mọi khách</td></tr>
<tr><td>Đăng xuất</td><td>Kết thúc phiên (mục 13.9).</td><td>Hội viên, Thẻ Combo (khách vãng lai: mờ)</td></tr>
</table>

Các nút cần máy chủ (Giao tiếp, Dịch vụ, Nạp tiền) mờ khi máy trạm mất kết nối tới máy chủ. Bấm chuột phải vào biểu tượng ở khay sẽ thấy menu với các mục tương tự.

## 13.5 Mật khẩu yếu, đổi mật khẩu, hộp Khách hàng

### Hộp nhắc mật khẩu yếu

Hội viên đăng nhập bằng mật khẩu dễ đoán thì bảng điều khiển hiện hộp **Mật khẩu yếu**: "Mật khẩu của bạn dễ đoán, người khác có thể dùng tài khoản của bạn. Hãy đổi mật khẩu mới." với hai nút **Đổi mật khẩu** (mở thẳng tab Đổi mật khẩu) và **Để sau**. Hộp hiện một lần mỗi lần đăng nhập, tới khi hội viên đổi mật khẩu.

Mật khẩu bị coi là yếu khi: dưới 4 ký tự; trùng tên đăng nhập; chỉ một ký tự lặp lại (1111, aaaaaa); dãy liền nhau tăng hoặc giảm (1234, 654321, abcdef); hoặc là mật khẩu hay gặp (password, 123456a, qwerty, matkhau, anhyeuem…). Thẻ Combo không có hộp này.

### Hộp Khách hàng

Nút **Khách hàng** mở hộp có các tab:

<table>
<tr><th>Tab</th><th>Nội dung</th></tr>
<tr><td>Thông tin khách hàng</td><td>Số CCCD, Họ và tên, Địa chỉ. Khách vãng lai tự nhập rồi bấm <b>Lưu</b> ("Đã lưu thông tin khách hàng."), thông tin được đưa vào danh sách khách vãng lai của quầy. Hội viên chỉ xem được; muốn sửa thông tin thì nhờ quầy.</td></tr>
<tr><td>Đổi mật khẩu (chỉ hội viên)</td><td>Mật khẩu cũ, Mật khẩu mới, Nhập lại mật khẩu, nút <b>Đổi mật khẩu</b>. Mật khẩu mới không được trống. Mật khẩu mới dù yếu vẫn được nhận, nhưng lần đăng nhập sau sẽ được nhắc lại. Thành công: "Mật khẩu của bạn đã được thay đổi."</td></tr>
<tr><td>Nạp thẻ</td><td>Như nạp thẻ ở màn hình khóa (mục 13.3). Hội viên có sẵn tên đăng nhập.</td></tr>
</table>

Câu báo khi đổi mật khẩu: "Mật khẩu cũ nhập không đúng.", "Mật khẩu mới và xác nhận mật khẩu không giống nhau. Xin hãy nhập lại.". Hội viên không đổi được tên đăng nhập ở máy trạm.

## 13.6 Gọi dịch vụ

Nút **Dịch vụ** mở hộp **Gọi dịch vụ** (hội viên, khách vãng lai và khách Thẻ Combo). Quán bật ô "Tự mở hộp Gọi dịch vụ khi khách bắt đầu sử dụng máy." (mục [9.8](09-dieu-khien-may-tram.md#98-mật-khẩu-admin-máy-trạm-tiện-ích-quảng-cáo-hình-nền-khóa)) thì hộp tự mở một lần khi khách vào máy, sau hộp nhắc Mật khẩu yếu và hộp Thông tin phòng máy nếu có.

<p align="center"><img src="anh/h13-03.png" alt="Khách gọi dịch vụ"><br><sub>Hình 13.3 Khách gọi dịch vụ</sub></p>

1. Chọn tab nhóm, bấm thẻ món (hoặc nút + trên hình) để thêm một phần; dùng − và + để đổi số lượng, về 0 là bỏ món.
2. Ghi yêu cầu thêm cho quầy ở ô **Ghi chú** nếu cần (ví dụ "ít đá", "không hành"); tối đa 200 ký tự, không bắt buộc. Ghi chú áp cho cả đơn, hiện ở quầy và trên hóa đơn dịch vụ; đã gửi thì không sửa được.
3. Chọn **Hình thức** nếu có: **Tiền mặt** (mặc định) hoặc **Chuyển khoản**.
4. Bấm **Yêu cầu**. Máy báo "Đã gửi yêu cầu dịch vụ." Quầy nghe chuông và thấy đơn.

- Mỗi lần gọi là một đơn mã **DV** + số (ví dụ DV12), hiện ở phần **Đơn đã gọi** với tiến độ: "Chờ quầy nhận", "Quầy đã nhận", "Đã hủy". Bấm đơn để xem từng món và nhãn thanh toán ("Tính vào tiền máy", "Ghi nợ", "Đã thanh toán", "Đã trừ tài khoản").
- Đơn Tiền mặt còn "Chờ quầy nhận" thì khách tự hủy được bằng nút **Hủy đơn**. Quầy đã nhận thì báo "Quầy đã nhận đơn, không hủy được nữa."
- Khi quầy nhận đơn, hủy món hay món không đủ hàng, máy trạm báo ở góc dưới phải màn hình, ví dụ "Quầy đã nhận đơn DV12.", "Quầy đã hủy món: Sting × 2.".
- Bảng điều khiển có dòng "Đơn dịch vụ: N chờ quầy nhận" khi còn đơn chờ; bấm để mở hộp.
- Giới hạn: mỗi đơn tối đa 50 món khác nhau, tổng không quá 9.999.999 đ.

### Đơn chuyển khoản

Ô Hình thức chỉ có khi quán nhận đơn chuyển khoản và đã cài tài khoản ngân hàng (Cài đặt › Tính tiền › Chuyển khoản). Gửi đơn Chuyển khoản thì hộp **Chuyển khoản đơn DV…** hiện mã VietQR, Số tiền, Ngân hàng, Số tài khoản, Tên chủ tài khoản, Nội dung và câu "Chuyển khoản xong, quầy sẽ xác nhận.". Đơn chuyển khoản giữ cố định các món lúc gọi; khách không tự hủy được (vì có thể đã chuyển tiền), muốn đổi thì báo quầy. Quầy thu xong thì máy báo "Quầy đã nhận thanh toán đơn DV12.". Lỡ đóng hộp mã thì vẫn mở lại được bằng nút **Mở QR** ở đơn.

## 13.7 Yêu cầu nạp tiền, chuyển khoản bằng mã QR

Chỉ hội viên có nút **Nạp tiền**. Khách gửi yêu cầu, quầy nhận được tiền rồi mới cộng vào tài khoản (mục [6.3](06-hoi-vien.md#63-nạp-tiền)). Phần mềm không kết nối với ngân hàng.

<p align="center"><img src="anh/h13-04.png" alt="Yêu cầu nạp tiền bằng chuyển khoản"><br><sub>Hình 13.4 Yêu cầu nạp tiền bằng chuyển khoản</sub></p>

1. Chọn **Hình thức**: Chuyển khoản (mặc định) hoặc Tiền mặt. Quán không nhận chuyển khoản thì chỉ có Tiền mặt.
2. Bấm một nút mệnh giá hoặc gõ **Số tiền khác**.
3. Bấm **Yêu cầu nạp tiền**.
4. Chuyển khoản: quét mã VietQR trên màn hình bằng ứng dụng ngân hàng, giữ nguyên số tiền và nội dung. Tiền mặt: hộp hiện "Mời ra quầy thanh toán …" và "Đang chờ quầy xác nhận…".

- Quầy nạp xong thì máy báo "Đã cộng 50.000 ₫ vào tài khoản." (có khuyến mãi thì kèm số khuyến mãi); quầy từ chối thì báo "Quầy đã từ chối yêu cầu nạp tiền.".
- Đang có yêu cầu chờ thì bảng điều khiển hiện dòng "Đang chờ nạp … (Chuyển khoản)"; bấm để mở lại hộp. Mỗi hội viên chỉ có một yêu cầu chờ; yêu cầu không tự hết hạn.
- **Hủy yêu cầu**: yêu cầu Chuyển khoản hỏi "Bạn đã chuyển khoản chưa? Đã chuyển thì đừng hủy, quầy sẽ xác nhận.". Hủy xong chờ khoảng 10 giây mới gửi được yêu cầu mới.
- Lúc gửi mà quầy chưa mở, chưa đăng nhập hay đang khóa thì hộp báo thêm "Quầy hiện chưa mở, yêu cầu sẽ được xử lý khi quầy mở."

## 13.8 Nhắn tin cho quầy

Nút **Giao tiếp** mở hộp nhắn tin. Gõ vào ô "Nhập nội dung tin nhắn", bấm **Gởi** hoặc <kbd>Enter</kbd> (<kbd>Shift</kbd>+<kbd>Enter</kbd> để xuống dòng). Hộp lưu tin nhắn qua lại trong phiên hiện tại; tin của quầy ghi người gửi là "Quầy". Khách sau không thấy tin của khách trước.

Khi quầy nhắn tới lúc khách đang chơi, hộp tự mở kèm âm báo. Muốn gọi quầy tính tiền, khách dùng Giao tiếp (không có nút "Yêu cầu thanh toán").

## 13.9 Khóa máy tạm, đăng xuất

### Khóa máy tạm

Khách rời chỗ một lúc mà không muốn người khác dùng máy: bấm **Khóa máy**. Máy vẫn tính giờ bình thường trong lúc khóa.

- Khách vãng lai: đặt một mật khẩu tạm (Mật khẩu, Nhập lại mật khẩu) rồi bấm Khóa máy. Mở khóa bằng đúng mật khẩu này.
- Hội viên: xác nhận câu hỏi "Màn hình tạm thời bị khóa. … Bạn có chắc không?". Mở khóa bằng mật khẩu tài khoản đang dùng.

Khi quay lại, khách nhấn phím hay nhấp chuột vào màn hình khóa, nhập mật khẩu rồi bấm **Mở khóa**. Nhập sai thì máy báo "Mật khẩu không đúng!" và cho nhập lại. Nếu khách vãng lai quên mật khẩu tạm, quầy vẫn tính tiền máy đang khóa như thường ([chương 5](05-van-hanh-may-tram-hang-ngay.md)).

> [!NOTE]
> **Tắt chức năng khóa của khách**
>
> Quầy tắt được chức năng này cho cả phòng máy (Cài đặt › Máy trạm, mục [9.8](09-dieu-khien-may-tram.md#98-mật-khẩu-admin-máy-trạm-tiện-ích-quảng-cáo-hình-nền-khóa)); khi đó nút Khóa máy không hiện.

### Đăng xuất

Hội viên và khách Thẻ Combo bấm **Đăng xuất** để kết thúc phiên; máy về màn hình khóa ngay, không hỏi lại. Tiền hội viên còn lại giữ trong tài khoản cho lần sau. Khách vãng lai không tự đăng xuất (nút mờ): quầy tính tiền khi khách về.

## 13.10 Thông tin phòng máy, chính sách giá, tiện ích

- **Thông tin phòng máy**: nếu quầy bật "Hiển thị thông tin khi bắt đầu phiên" (mục [9.8](09-dieu-khien-may-tram.md#98-mật-khẩu-admin-máy-trạm-tiện-ích-quảng-cáo-hình-nền-khóa)), thì lần đầu bảng điều khiển mở trong phiên sẽ tự hiện hộp Thông tin phòng máy gồm Bảng giá, Khuyến mãi nạp tiền và Thông báo từ chủ phòng máy (quầy bật phần nào thì hiện phần đó). Mỗi phiên chỉ hiện một lần.
- **Chính sách giá**: khách mở bất kỳ lúc nào để xem Bảng giá (Giá mặc định, Giá theo thời điểm), giá khách vãng lai dùng nhiều và Khuyến mãi nạp tiền.
- **Tiện ích**: đổi độ phân giải, hệ số màu, tần số quét (chỉ có hiệu lực tới khi khởi động lại máy); mở cài đặt chuột, bàn phím của Windows; đổi giao diện bảng điều khiển Sáng / Tối; Đóng tất cả ứng dụng; Tìm kiếm keystroker (chương trình đang theo dõi bàn phím).
- **Giới thiệu**: "Kzone Billing phiên bản … - Máy trạm". Khi cần báo lỗi, đọc số phiên bản này cho người hỗ trợ.

Khi khách mở ứng dụng, website bị quầy cấm, máy trạm đóng lại và hiện ô báo nhỏ ở góc dưới phải màn hình ([chương 10](10-khong-che-ung-dung-website-thoi-gian.md)).

---

[← Chương 12. Cài đặt, dữ liệu và an toàn](12-cai-dat-du-lieu-va-an-toan.md) · [Mục lục](README.md) · [Chương 14. Câu hỏi thường gặp, xử lý sự cố →](14-cau-hoi-thuong-gap-xu-ly-su-co.md)
