# Chương 4. Thiết lập ban đầu (làm một lần)

Trước ngày mở cửa đầu tiên, Người Quản Lý làm lần lượt các việc trong chương này: điền thông tin phòng máy và chọn máy in, chia nhóm máy, đặt bảng giá, chọn cách làm tròn tiền, cài tài khoản nhận chuyển khoản, rồi tạo tài khoản cho nhân viên. Làm xong một lần là dùng được lâu dài; về sau chỉ sửa khi đổi giá hay đổi người.

> [!NOTE]
> **Thứ tự nên làm**
>
> Nên tạo nhóm máy (mục [4.2](#42-nhóm-máy)) trước khi đặt giá (mục [4.3](#43-nhóm-người-dùng-và-bảng-giá), 4.4), vì mỗi giá gắn với một cặp nhóm người dùng và nhóm máy. Nhân viên tạo sau cùng, khi đã biết ai làm việc gì.

## 4.1 Thông tin phòng máy, máy in hóa đơn

### Thông tin phòng máy

Vào **Cài đặt › Quầy › Thông tin phòng máy**. Điền các ô rồi bấm **Lưu** (nút Lưu và Hoàn tác chỉ hiện khi bạn đã sửa).

<table>
<tr><th>Ô</th><th>Ghi chú</th></tr>
<tr><td>Tên phòng máy</td><td>Tối đa 30 ký tự.</td></tr>
<tr><td>Địa chỉ, Điện thoại, Fax, Email</td><td>Mỗi ô tối đa 36 ký tự.</td></tr>
</table>

Các thông tin này được in lên giấy tờ đưa cho khách:

- **Hóa đơn tính tiền** của khách vãng lai: Tên phòng máy, Địa chỉ, Điện thoại.
- **Hóa đơn dịch vụ**: Tên phòng máy, Địa chỉ, Điện thoại.
- **Thẻ nạp tiền**, **thẻ tài khoản tự động** khi bạn chọn in kèm thông tin phòng máy, và **phiếu Thẻ Combo** khi bật ô "In thông tin phòng máy trên phiếu" (xem dưới).

Ô nào để trống thì dòng đó không in.

<p align="center"><img src="anh/h4-01.png" alt="Thông tin phòng máy"><br><sub>Hình 4.1 Thông tin phòng máy</sub></p>

### Khai báo máy in

Vào **Cài đặt › Quầy › Máy in**. Lần đầu vào, danh sách máy in còn trống và khối hiện câu "Chưa có máy in nào. Thêm máy in để in thẳng.". Làm như sau:

1. Bấm **Quản lý máy in**. Hộp **Quản lý máy in** mở ra.
2. Chọn dòng **+ Thêm máy in** trong bảng.
3. Ở ô **Tên máy in**, chọn máy in đã cài trong Windows của máy quầy.
4. Ở ô **Mẫu giấy**, chọn **A4**, **Máy in nhiệt (POS 58)** hoặc **Máy in nhiệt (POS 80)**.
5. Với máy in nhiệt, chỉnh thêm **Chiều rộng in** (POS 58: 40–58 mm, mặc định 48; POS 80: 60–80 mm, mặc định 72), **Lề trái**, **Lề trên** (0–20 mm) nếu chữ in bị lệch.
6. Bấm **In thử**: máy in ra phiếu "IN THỬ" có khung đúng chiều rộng in. Hai mép khung phải nằm trọn trên giấy; nếu bị cắt, giảm Chiều rộng in hoặc chỉnh lề rồi in thử lại.
7. Để **Trạng thái** là **Đang dùng**, bấm **Thêm**. Đóng hộp.

> [!IMPORTANT]
> **Máy in báo sai khổ giấy**
>
> Nếu dưới ô Mẫu giấy hiện cảnh báo khổ giấy mặc định của máy in không khớp (máy in nhiệt mà Windows đang để khổ lớn, hoặc ngược lại), hãy vào Cài đặt Windows › Máy in › Tùy chọn in và đặt đúng khổ giấy cuộn, hoặc chọn lại Mẫu giấy. Nếu ô Tên máy in báo không thấy máy in nào, kiểm tra máy in đã cài và dịch vụ Print Spooler của Windows đang chạy.

### Chọn máy in cho từng loại giấy

Quay lại khối **Máy in**, chọn máy in cho từng loại bản in rồi bấm **Lưu**:

<table>
<tr><th>Ô</th><th>Ý nghĩa</th></tr>
<tr><td>Hóa đơn tính tiền</td><td>Máy in hóa đơn cho khách vãng lai (lúc đăng nhập trả tiền trước, lúc Tính tiền, lúc Ghi giờ tính phí cho máy trả trước). Mặc định <b>&lt;Không in hóa đơn&gt;</b>: khi đó quầy không hỏi in. Đã chọn máy in thì sau mỗi lần thu, quầy hỏi "Bạn có muốn in hóa đơn?".</td></tr>
<tr><td>Hóa đơn dịch vụ</td><td>Máy in hóa đơn món ăn, đồ uống. Có thể chọn "Hộp in của Windows" để chọn máy in mỗi lần in.</td></tr>
<tr><td>Phiếu Thẻ Combo</td><td>Máy in phiếu khi bán Thẻ Combo. Kèm ô <b>In thông tin phòng máy trên phiếu</b>.</td></tr>
</table>

Máy in bị đặt Ngưng hoặc bị xóa thì coi như chưa chọn: hóa đơn tính tiền không hỏi in nữa, hóa đơn dịch vụ và phiếu Thẻ Combo in qua hộp in của Windows.

<p align="center"><img src="anh/h4-02.png" alt="Quản lý máy in"><br><sub>Hình 4.2 Quản lý máy in</sub></p>

## 4.2 Nhóm máy

Nhóm máy chia các máy trạm theo khu: máy thường, máy cấu hình mạnh, phòng VIP, khu thi đấu… Mỗi nhóm máy có giá giờ riêng cho từng nhóm người dùng. Sau khi cài, có sẵn nhóm **Mặc định**; mọi máy trạm mới kết nối đều vào nhóm này.

Vào **Quản lý › Giá › Nhóm máy**. Bảng có cột Tên nhóm máy, Mô tả, Số máy.

### Thêm nhóm máy

1. Bấm **Thêm** (phím <kbd>Insert</kbd>). Hộp **Thêm nhóm máy** mở ra.
2. Nhập **Tên nhóm máy** (bắt buộc, không trùng tên nhóm khác) và **Mô tả** nếu cần.
3. Ở phần **Giá tiền cho từng nhóm người dùng (VNĐ/giờ)**, nhập giá mỗi giờ cho từng nhóm (Khách vãng lai, Hội viên và các nhóm bạn tự thêm). Các ô được điền sẵn bằng giá của nhóm đó ở nhóm máy Mặc định.
4. Bấm **Thêm**.

Giá tối đa là 100.000 đ/giờ. Nếu để giá bằng 0, quầy hỏi lại cho chắc.

### Đưa máy vào nhóm

1. Bấm **Chuyển nhóm** (hoặc chuột phải › **Cập nhật danh sách máy**).
2. Trong hộp **Cập nhật danh sách máy**, chọn nhóm ở ô **Nhóm máy bên trái** và **Nhóm máy bên phải**.
3. Chọn máy, bấm **&gt;** (chuyển máy đã chọn) hoặc **&gt;&gt;** (chuyển hết) để đưa sang phải; **&lt;**, **&lt;&lt;** để đưa ngược lại.
4. Bấm **Đồng ý**.

Máy đang có khách vẫn chuyển được: phần thời gian từ lúc chuyển tính theo giá của nhóm mới, phần trước đó giữ giá cũ.

### Sửa, xóa nhóm máy

- **Sửa** đổi được tên, mô tả và bảng giá. Nhóm Mặc định đổi tên được nhưng không xóa được.
- **Xóa** chỉ được khi nhóm không còn máy nào và không có loại Thẻ Combo, Thẻ Combo còn hạn nào đang dùng nhóm đó. Muốn xóa, hãy chuyển hết máy sang nhóm khác trước.

<p align="center"><img src="anh/h4-03.png" alt="Nhóm máy"><br><sub>Hình 4.3 Nhóm máy</sub></p>

## 4.3 Nhóm người dùng và bảng giá

Nhóm người dùng cho biết khách thuộc loại nào để tính giá. Vào **Quản lý › Giá › Nhóm người dùng**. Mỗi dòng là một nhóm, có Tên nhóm, Loại nhóm và một cột giá cho mỗi nhóm máy.

### Các nhóm có sẵn

<table>
<tr><th>Nhóm</th><th>Giá sau khi cài</th><th>Dùng cho</th></tr>
<tr><td>Khách vãng lai</td><td>3.000 đ/giờ</td><td>Khách không có tài khoản; quầy mở máy trả tiền sau hoặc trả tiền trước.</td></tr>
<tr><td>Hội viên</td><td>3.000 đ/giờ</td><td>Khách có tài khoản, tự đăng nhập tại máy, trừ dần tiền trong tài khoản.</td></tr>
<tr><td>Thẻ Combo</td><td>0 (không sửa)</td><td>Khách dùng Thẻ Combo: đã trả tiền gói khi mua thẻ, giờ chơi không thu thêm (xem chương 8).</td></tr>
</table>

Khách vãng lai và Hội viên chỉ sửa được giá (bấm **Sửa**), không đổi tên, không xóa. Nhóm Thẻ Combo không sửa được. Ngoài ra còn hai nhóm Quản lý và Nhân viên dành cho tài khoản quầy; hai nhóm này không hiện trong danh sách và không có giá.

### Thêm nhóm riêng

Muốn có giá riêng cho một loại khách (ví dụ hội viên VIP, học sinh), hãy thêm nhóm:

1. Bấm **Thêm**. Hộp **Thêm nhóm người dùng** mở ra.
2. Chọn **Loại**: **Khách vãng lai** hoặc **Hội viên**. Loại không đổi được sau khi tạo.
3. Nhập **Tên nhóm** (bắt buộc, tối đa 50 ký tự, không trùng).
4. Nhập giá ở phần **Giá trên từng nhóm máy (VNĐ/giờ)**. Các ô được điền sẵn bằng giá của nhóm có sẵn cùng loại.
5. Bấm **Thêm**. Hộp vẫn mở để bạn thêm nhóm tiếp; bấm **Đóng** khi xong.

Hội viên được xếp vào nhóm loại Hội viên khi tạo hoặc sửa hội viên (xem [chương 6](06-hoi-vien.md)). Các nhóm loại Khách vãng lai do bạn tự thêm sẽ hiện ở ô **Chọn loại đăng nhập** để chọn khi quầy mở máy trả tiền trước (xem mục [5.3](05-van-hanh-may-tram-hang-ngay.md#53-khách-vãng-lai-trả-tiền-trước)).

Xóa nhóm chỉ được khi không còn hội viên nào thuộc nhóm và không còn máy nào đang dùng nhóm đó.

> [!NOTE]
> **Một bảng giá, hai chỗ sửa**
>
> Giá của một cặp nhóm người dùng và nhóm máy sửa được ở hộp nhóm người dùng hoặc ở hộp nhóm máy; hai chỗ sửa cùng một bảng giá. Mọi cặp luôn có giá: thêm nhóm máy thì phải có giá cho mọi nhóm người dùng, và ngược lại.

<p align="center"><img src="anh/h4-04.png" alt="Nhóm người dùng và bảng giá"><br><sub>Hình 4.4 Nhóm người dùng và bảng giá</sub></p>

## 4.4 Giá theo khung giờ và khuyến mãi

Ngoài giá giờ cố định, mỗi nhóm người dùng có thể có giá theo khung giờ và khuyến mãi. Chọn nhóm ở **Quản lý › Giá › Nhóm người dùng**, bấm **Chính sách giá/Khuyến mãi**. Hộp cùng tên có:

- Khung **Thông tin đối tượng khuyến mãi**: tên, loại nhóm, ô **Tên nhóm máy** (nhóm máy mà dòng sắp thêm sẽ áp dụng) và **Giá mặc định** (giá giờ của nhóm ở nhóm máy đó, chỉ để xem).
- Khung **Thời gian khuyến mãi**: ngày **Bắt đầu** và **Kết thúc**. Mỗi tab có khoảng ngày riêng, mặc định hôm nay tới 30 ngày sau.
- Các tab hình thức, tùy loại nhóm (bảng dưới).

<table>
<tr><th>Loại nhóm</th><th>Tab</th></tr>
<tr><td>Khách vãng lai</td><td>Giá theo thời điểm · Giảm giá theo thời gian sử dụng · Khuyến mãi dùng nhiều</td></tr>
<tr><td>Hội viên</td><td>Giá theo thời điểm · Khuyến mãi nạp tiền</td></tr>
<tr><td>Thẻ Combo</td><td>Giá theo thời điểm (chỉ ghi vào nhật ký để báo cáo giờ dùng, không thu tiền khách)</td></tr>
</table>

Cách làm chung ở mỗi tab:

1. Nhập các ô, bấm **Thêm** để đưa dòng vào bảng. Chọn một dòng trong bảng để đưa giá trị lên ô, sửa rồi bấm **Sửa**; bấm **Xóa** để bỏ dòng.
2. Chỉnh **Bắt đầu**, **Kết thúc** nếu cần.
3. Bấm **Cập nhật** để lưu. Thêm, Sửa, Xóa chỉ đổi bảng trên hộp; chưa bấm Cập nhật thì chưa có gì được lưu, và quầy sẽ hỏi trước khi bạn chuyển tab hoặc đóng hộp.

> [!IMPORTANT]
> **Hết Thời gian khuyến mãi là thôi áp**
>
> Mọi dòng của tab chỉ có hiệu lực trong khoảng Bắt đầu – Kết thúc (từ 00:00:00 ngày Bắt đầu tới 23:59:59 ngày Kết thúc). Khoảng mặc định chỉ 30 ngày. Nếu bạn muốn giá khung giờ dùng lâu dài, hãy đặt ngày Kết thúc thật xa; hết khoảng, máy tự quay về giá mặc định.

### Giá theo thời điểm (khung giờ)

Đặt giá khác cho một khung giờ trong ngày, ví dụ đêm đắt hơn. Mỗi dòng gồm: **Từ** (0–23 giờ), **Đến** (1–24 giờ), **Giá** (đ/giờ), **Ngày áp dụng trong tuần** (tích từng ngày Thứ 2 … CN, hoặc **Cả tuần**) và nhóm máy đang chọn ở trên.

- Khung chỉ theo giờ tròn và không vắt qua 0 giờ. Muốn đặt giá đêm 22 giờ tới 2 giờ sáng, thêm hai dòng: 22–24 và 0–2.
- Hai khung cùng nhóm máy và có chung ít nhất một ngày thì không được chồng giờ lên nhau.
- Ngoài các khung đã đặt, máy tính theo giá mặc định.

Ví dụ: Khách vãng lai, nhóm máy Mặc định: 7–8 giờ giá 2.500 đ/giờ (giờ vắng khách). Nhóm máy Máy cấu hình mạnh: 8–9 giờ giá 4.500 đ/giờ.

Với nhóm Hội viên có khung giờ, liên kết **Mô tả chính sách** mở hộp giải thích cho khách vì sao thời gian còn lại đổi theo giờ đăng nhập (tài khoản lưu tiền, không lưu giờ).

### Giảm giá theo thời gian sử dụng (khách vãng lai)

Khách chơi càng lâu thì phần sau càng rẻ. Mỗi dòng là một đoạn thời gian liên tiếp: **Với** N giờ, **Giá**. Dòng đầu ghi "Bắt đầu", các dòng sau ghi "Tiếp theo".

Ví dụ: Bắt đầu 1 giờ giá 3.600, Tiếp theo 2 giờ giá 1.800. Khách chơi 90 phút trả 60 phút đầu theo 3.600 (3.600 đ) cộng 30 phút sau theo 1.800 (900 đ) = **4.500 đ**. Chơi 30 phút: 1.800 đ. Quá đoạn cuối (sau 3 giờ), máy tính lại theo giá thường của nhóm.

### Khuyến mãi dùng nhiều (khách vãng lai)

Mỗi nhóm máy một dòng, gồm: "Nếu thời gian xài dưới 60 phút": **Giá tiền một phút**; "Nếu thời gian xài trên 60 phút": **Giá tiền một giờ** và **Giá tiền cho các phút lẻ**.

Ví dụ 100 đ/phút, 3.000 đ/giờ, phút lẻ 70 đ: 59 phút = 5.900 đ; 60 phút = 3.000 đ; 75 phút = 3.000 + 15 × 70 = 4.050 đ; 125 phút = 2 × 3.000 + 5 × 70 = 6.350 đ.

> [!IMPORTANT]
> **Coi chừng khách chơi ít trả nhiều hơn**
>
> Trong ví dụ trên, khách chơi 59 phút trả 5.900 đ, đắt hơn khách chơi 60 phút (3.000 đ). Đó là kết quả của giá bạn đặt, không phải lỗi tính. Khi 59 × giá một phút lớn hơn giá một giờ, quầy hỏi lại trước khi lưu; hãy cân nhắc hạ giá một phút.

### Mỗi lúc chỉ một hình thức cho khách vãng lai

Với nhóm loại Khách vãng lai, ba tab trên loại trừ nhau. Bấm Cập nhật ở một tab, quầy hỏi "Nếu áp dụng hình thức tính tiền này, các chính sách khuyến mãi khác sẽ bị bỏ qua. Bạn có muốn áp dụng không?". Chọn Có thì các dòng của hai hình thức kia trong nhóm đó bị xóa. Nhóm Hội viên không bị ảnh hưởng.

### Khuyến mãi nạp tiền (hội viên)

Tặng thêm tiền khi hội viên nạp. Chọn **một** trong ba hình thức, nhập mức, tích **Áp dụng** rồi bấm **Cập nhật**. Bỏ tích Áp dụng rồi Cập nhật là tắt khuyến mãi.

<table>
<tr><th>Hình thức</th><th>Cách tặng</th><th>Ví dụ</th></tr>
<tr><td>Chính sách tặng ngay – Tiền tặng theo số tiền nạp</td><td>Nhiều mức "Số tiền nạp → Tặng thêm". Số nạp được chia từ mức cao nhất xuống, mỗi mức dùng được nhiều lần.</td><td>Mức 20.000 tặng 2.000, mức 50.000 tặng 10.000. Nạp 60.000 tặng 10.000; nạp 70.000 tặng 12.000; nạp 120.000 tặng 22.000.</td></tr>
<tr><td>Chính sách tặng ngay – Phần trăm trên số tiền nạp</td><td>Nhiều mức "Tiền nạp đến (&gt;=) → Tặng thêm %"; dưới ô có ví dụ ra số tiền để bạn kiểm lại trước khi Thêm. Lấy mức cao nhất đạt được, nhân với toàn bộ số nạp. Nhập được quá 100%, ví dụ 150% là nạp 50.000 tặng 75.000.</td><td>Từ 20.000 tặng 10%, từ 50.000 tặng 20%. Nạp 70.000 tặng 14.000.</td></tr>
<tr><td>Chính sách tích lũy</td><td>"Tích lũy được" X, "Tặng thêm" Y: cứ tổng tiền nạp trong Thời gian khuyến mãi đủ thêm X thì tặng Y.</td><td>X = 50.000, Y = 5.000: nạp 30.000 (chưa tặng), nạp tiếp 30.000 (tổng 60.000, tặng 5.000), nạp tiếp 40.000 (tổng 100.000, tặng thêm 5.000).</td></tr>
</table>

- Được khuyến mãi: nạp tiền ở quầy, Ghi giờ tính phí cho hội viên, nạp thẻ nạp tiền.
- Không được khuyến mãi: tặng tiền, chuyển tiền giữa hội viên, tiền mượn, giá trị có sẵn của tài khoản tự động.
- Tiền khuyến mãi cộng vào tài khoản, ghi một dòng riêng và không tính vào doanh thu.

<p align="center"><img src="anh/h4-05.png" alt="Chính sách giá/Khuyến mãi"><br><sub>Hình 4.5 Chính sách giá/Khuyến mãi</sub></p>

## 4.5 Tiền giờ được tính như thế nào

Mục này giải thích bằng ví dụ để bạn tự kiểm lại số trên màn hình. Các ví dụ dùng giá 3.000 đ/giờ (50 đ mỗi phút) và cách làm tròn mặc định (làm tròn trung bình, đơn vị 500 đ), trừ khi có ghi khác.

### Quy tắc chung

- Tính theo **từng phút**, không theo khối giờ: tiền = số phút × giá giờ ÷ 60. Ví dụ 21 phút = 1.050 đ; 46 phút = 2.300 đ; 64 phút = 3.200 đ.
- Thời gian tính từ lúc đăng nhập tới lúc kết thúc. Không tính khoảng Ngưng sử dụng và khoảng máy bị tắt. Mất mạng mà máy trạm vẫn chạy thì vẫn tính.
- Mỗi phút lấy giá tại **đầu phút** đó (theo nhóm máy, khung giờ, bảng giá lúc đó).

### Khách vãng lai trả tiền sau

- **Phút dở bỏ đi**: chơi 5 phút 51 giây tính 5 phút; chơi 54 giây tính 0 đ.
- Tổng phí (tiền giờ cộng dịch vụ, phí chuyển đến) được **làm tròn một lần** khi Tính tiền. Hộp Tính tiền hiện "Số tiền máy tính" (chưa làm tròn) và "Số tiền thực thu" (đã làm tròn).

<table>
<tr><th>Khách chơi</th><th>Số tiền máy tính</th><th>Số tiền thực thu</th></tr>
<tr><td>1 phút 30 giây</td><td>50 đ (1 phút)</td><td>0 đ</td></tr>
<tr><td>6 phút</td><td>300 đ</td><td>500 đ</td></tr>
<tr><td>21 phút</td><td>1.050 đ</td><td>1.000 đ</td></tr>
<tr><td>25 phút</td><td>1.250 đ</td><td>1.500 đ</td></tr>
<tr><td>15 phút + dịch vụ 2.400 đ</td><td>750 + 2.400 = 3.150 đ</td><td>3.000 đ (làm tròn trên tổng, không làm tròn riêng từng phần)</td></tr>
</table>

Tính tiền chung nhiều máy (gom chung): mỗi máy làm tròn riêng rồi cộng lại, không làm tròn lại tổng.

### Khách vãng lai trả tiền trước

- Quầy nhập số tiền (hoặc thời gian), phần mềm đổi ra thời gian: thời gian = tiền × 60 ÷ giá giờ, bỏ phần lẻ phút. Ví dụ 10.000 đ ở 3.000 đ/giờ được 3 giờ 20 phút; ở 3.600 đ/giờ được 2 giờ 46 phút.
- Thu đúng số tiền khách đưa, không làm tròn. Hết giờ máy tự khóa. Mua thêm bằng Ghi giờ tính phí.
- Cả phiên giữ một giá: giá lúc đăng nhập (kể cả nếu lúc đó đang trong khung giờ), không đổi theo khung giờ sau đó, không áp giảm giá theo thời gian hay khuyến mãi dùng nhiều.
- Khách về sớm: chỉ trả lại tiền thừa khi bật ô "Trả lại tiền khi ngưng sử dụng" (mục [4.6](#46-giá-thấp-nhất-làm-tròn-trần-một-lần-nhập-mệnh-giá-cộng-nhanh)). Số trả lại = tiền trả trước − tiền của phần đã dùng (đã làm tròn). Ví dụ mua 1.800 đ, dùng 6 phút (300 đ, làm tròn thành 500 đ): trả lại 1.300 đ. Mua 2.000 đ, dùng 4 phút (200 đ, làm tròn thành 0 đ): trả lại 2.000 đ.

### Hội viên

- **Phút dở tính đủ**: chơi 5 giây tính 1 phút; 1 phút 31 giây tính 2 phút.
- Tiền **trừ dần mỗi phút** ngay trong lúc chơi, mỗi phút trừ giá giờ ÷ 60 (bỏ lẻ đồng): 3.000 đ/giờ trừ 50 đ mỗi phút; 3.100 đ/giờ trừ 51 đ mỗi phút, nên 7 phút trừ 357 đ (khách vãng lai 7 phút cùng giá là 361 đ).
- **Không làm tròn**: hội viên bị trừ đúng số tính ra.
- Hết tiền: máy tự khóa ở đầu phút mà số dư không đủ trả phút đó; không trừ quá số dư. Ví dụ còn 250 đ ở 3.000 đ/giờ: chơi được 5 phút, số dư về 0.

### Khung giờ và đổi giá giữa phiên

Phiên vắt qua hai khung giờ được tính theo từng phần, mỗi phút theo giá ở đầu phút. Ví dụ giá thường 3.000, khung từ 2 giờ sáng giá 6.000 đ/giờ (100 đ mỗi phút):

- Khách vãng lai trả sau chơi từ 01:57:04 tới 02:03:05 (6 phút): 3 phút đầu bắt đầu trước 2 giờ tính 50 đ, 3 phút sau tính 100 đ. Tổng 450 đ, thực thu 500 đ.

Đổi giá, đổi nhóm máy, đổi nhóm của hội viên khi khách đang chơi: giá mới áp từ phút bắt đầu sau lúc đổi, phần trước giữ giá cũ. Ví dụ khách vãng lai trả sau, quầy đổi giá 3.000 thành 6.000 lúc khách đã chơi 3 phút 50 giây, Tính tiền ở 6 phút: 4 × 50 + 2 × 100 = 400 đ. Khách trả trước không bị ảnh hưởng (giữ một giá).

> [!NOTE]
> **Chênh lệch vài đồng**
>
> Ở nhóm có giá theo khung giờ hoặc giảm giá theo thời gian sử dụng, phần lẻ dưới một đồng của tiền giờ được làm tròn tới đồng gần nhất thay vì bỏ đi (giá 3.100 đ/giờ, 7 phút: 362 đ thay vì 361 đ). Số thực thu của khách vãng lai sau khi làm tròn 500 đ thường không đổi.

<p align="center"><img src="anh/h4-06.png" alt="Số tiền máy tính và số tiền thực thu"><br><sub>Hình 4.6 Số tiền máy tính và số tiền thực thu</sub></p>

## 4.6 Giá thấp nhất, làm tròn, trần một lần nhập, mệnh giá cộng nhanh

Vào **Cài đặt › Tính tiền › Giá và làm tròn**. Mục có bốn khối, mỗi khối lưu riêng bằng nút **Lưu** của khối.

### Giá tiền thấp nhất | Thiết lập thanh toán

Chỉ Người Quản Lý sửa được.

<table>
<tr><th>Ô</th><th>Ý nghĩa</th></tr>
<tr><td>Số tiền tối thiểu sẽ tính cho khách vãng lai trong một lần sử dụng › Giá tiền</td><td>Khách vãng lai chơi chưa tới số này vẫn trả đủ số này (chỉ tính tiền giờ, không gồm dịch vụ). Mặc định 0 là tắt. Khách trả trước không được mua ít hơn số này.</td></tr>
<tr><td>Hiển thị trên máy trạm ngay khi đăng nhập</td><td>Bật thì bảng điều khiển của khách hiện thêm dòng "Giá tối thiểu (VNĐ)". Chỉ đổi phần hiển thị.</td></tr>
<tr><td>Số tiền tối thiểu sẽ bị trừ với hội viên trong một lần sử dụng › Giá tiền</td><td>Hội viên bị trừ số này <b>ngay khi đăng nhập, mỗi lần đăng nhập</b>; chơi vượt thì trừ tiếp phần vượt. Số dư nhỏ hơn số này thì không đăng nhập được.</td></tr>
<tr><td>Trả lại tiền khi ngưng sử dụng</td><td>Khách trả trước về sớm được trả lại tiền thừa (mục 4.5). Mặc định tắt: phần dư không hoàn.</td></tr>
<tr><td>Trả lại tiền khi máy trạm mất kết nối (mất điện)</td><td>Dùng khi phòng mất điện mà máy chủ có UPS: máy trả trước bị mất kết nối được trả lại phần tiền chưa dùng. Mặc định tắt.</td></tr>
</table>

Mỗi giá tối thiểu tối đa 1.000.000 đ. Ví dụ tối thiểu 1.000 đ: khách vãng lai chơi 2 phút (100 đ) vẫn trả 1.000 đ; khách gọi thêm dịch vụ 5.000 đ thì trả 6.000 đ. Hội viên đăng nhập bị trừ 1.000 đ ngay, chơi 3 phút không bị trừ thêm; đăng xuất rồi đăng nhập lại bị trừ 1.000 đ lần nữa. Sửa giá tối thiểu không ảnh hưởng phiên đang chạy.

### Cách làm tròn tiền

<table>
<tr><th>Ô</th><th>Lựa chọn</th></tr>
<tr><td>Cách làm tròn</td><td><b>Làm tròn trung bình</b> (mặc định): dưới nửa đơn vị thì bỏ, từ nửa đơn vị trở lên thì làm tròn lên. Với đơn vị 500: 1.001 đ → 1.000 đ, 1.250 đ → 1.500 đ.<br><b>Làm tròn lên</b>: mọi số lẻ đều làm tròn lên. Với đơn vị 500: 1.001 đ → 1.500 đ.</td></tr>
<tr><td>Đơn vị làm tròn (VNĐ)</td><td>500 (mặc định) hoặc 1.000.</td></tr>
</table>

Làm tròn chỉ áp cho số tiền thu của khách vãng lai trả sau và tiền phần đã dùng khi trả lại tiền cho khách trả trước. Hội viên không bị làm tròn. Đổi cách làm tròn áp ngay cả cho máy đang chơi.

### Trần một lần nhập

Chỉ Người Quản Lý sửa được. Ô **Số tiền tối đa một lần nhập**, mặc định 1.000.000 đ, chỉnh được từ 1.000 đ tới 99.000.000 đ. Đây là số tiền lớn nhất nhân viên được gõ trong một lần ở các hộp: Đăng nhập (trả tiền trước), Chuyển sang trả tiền trước, Ghi giờ (Tính phí và Miễn phí), Nạp tiền, Tặng tiền, giá trị mỗi tài khoản khi Tạo hội viên tự động. Khi nhập thời gian, trần được đổi ra giờ: trần 1.000.000 đ ở giá 3.000 đ/giờ là 333 giờ 20 phút.

Nếu gõ quá trần, ô báo "Số tiền một lần không được vượt quá …" và nút xác nhận bị tắt cho tới khi bạn sửa lại. Trần giúp tránh gõ thừa số 0 (100.000 thành 1.000.000). Tiền khuyến mãi nạp cộng sau, không tính vào trần.

### Mệnh giá cộng nhanh

Chỉ Người Quản Lý sửa được. Ô **Mệnh giá** là các nút cộng nhanh bên phải ô Số tiền ở các hộp Đăng nhập (trả tiền trước), Ghi giờ Tính phí và Nạp tiền hội viên. Ghi các mức cách nhau bằng dấu phẩy, ví dụ **1.000, 2.000, 5.000, 10.000, 20.000, 50.000, 100.000**. Tối đa 9 mức, mỗi mức từ 1.000 đ tới 500.000 đ và không quá trần một lần nhập (hạ trần xuống dưới một mức thì nút đó tắt). Mặc định 5.000, 10.000, 20.000, 50.000, 100.000, 200.000, 500.000. Lưu xong các nút đổi ngay ở mọi hộp, xếp từ nhỏ tới lớn; mức gõ trùng chỉ giữ một.

<p align="center"><img src="anh/h4-07.png" alt="Giá và làm tròn"><br><sub>Hình 4.7 Giá và làm tròn</sub></p>

## 4.7 Nhận chuyển khoản

Nếu quán nhận tiền chuyển khoản, hãy khai báo tài khoản ngân hàng để quầy hiện mã QR ở các hộp thu tiền (khách quét là chuyển đúng số). Vào **Cài đặt › Tính tiền › Chuyển khoản**. Người Quản Lý sửa được; nhân viên chỉ sửa được khi có quyền **Chuyển khoản** (mục [4.8](#48-nhân-viên-và-phân-quyền)). Sau khi cài, quán ở chế độ "Không nhận chuyển khoản".

### Bước 1: Tài khoản nhận tiền

1. Bấm **Thêm tài khoản**. Một dòng mới hiện trong bảng.
2. Chọn **Ngân hàng** (mỗi ngân hàng chỉ một tài khoản), nhập **Số tài khoản** (chữ số hoặc chữ cái không dấu, tối đa 19 ký tự) và **Tên chủ tài khoản** (tên này chỉ để hiện cạnh mã).
3. Bấm **Xem QR** để hiện mã thử với số tiền 10.000 đ. Dùng ứng dụng ngân hàng trên điện thoại quét thử, kiểm tra tên chủ tài khoản có đúng không rồi bấm **Ẩn QR**. Không cần chuyển thật.
4. Lặp lại nếu quán có nhiều tài khoản.

Ngân hàng có chữ "(chưa xác nhận)" sau tên là ngân hàng VietQR chưa xác nhận nhận tiền bằng mã: hãy bấm Xem QR và quét thử bằng ứng dụng trước khi dùng.

### Mã QR khác

Nếu đơn vị nhận tiền không có trong danh sách ngân hàng (mã QR cửa hàng của ví điện tử, đơn vị thanh toán ngoài NAPAS…), chọn **Mã QR khác** ở cuối ô Ngân hàng, bấm **Tải ảnh QR** rồi chọn ảnh mã nhận tiền (PNG, JPG, BMP, GIF, WebP). Quầy đọc mã ngay trên máy, ảnh không được gửi đi đâu. Dòng này không có tên chủ tài khoản. Muốn thay mã thì bấm **Đổi ảnh**.

- Dùng mã nhận tiền **không kèm số tiền**. Mã đã kèm số tiền hay mã chỉ dùng một lần sẽ bị từ chối.
- Khách quét mã này phải **tự nhập số tiền**, vì Kzone không sửa mã do đơn vị khác cấp. Hộp thu tiền hiện mã cùng số tiền chữ lớn để khách nhập theo.
- Cột Số tài khoản ghi "Mã thanh toán chuẩn" hoặc "Mã không theo chuẩn". Với mã không theo chuẩn, hãy bấm Xem QR và quét thử bằng ứng dụng trước khi dùng.

### Bước 2: Cách nhận

<table>
<tr><th>Cách nhận</th><th>Ý nghĩa</th></tr>
<tr><td>Không nhận chuyển khoản</td><td>Không hiện mã ở đâu. Quầy vẫn chọn được hình thức Chuyển khoản để ghi sổ khi khách đã chuyển theo cách khác.</td></tr>
<tr><td>Một tài khoản</td><td>Luôn dùng tài khoản chọn ở ô <b>Tài khoản</b>.</td></tr>
<tr><td>Đổi theo khung giờ</td><td>Mỗi khung giờ trong ngày dùng một tài khoản. Cần ít nhất hai tài khoản.</td></tr>
</table>

### Bước 3: Khung giờ (khi chọn Đổi theo khung giờ)

Ví dụ: ca ngày và ca đêm nhận tiền vào hai tài khoản khác nhau để dễ đối chiếu sao kê. Lần đầu chọn, quầy điền sẵn hai khung: 08:00 tài khoản thứ nhất, 22:00 tài khoản thứ hai.

- Mỗi khung chỉ có ô **Từ** (giờ bắt đầu) và ô tài khoản; cột **Đến** tự tính bằng giờ bắt đầu của khung kế tiếp, khung cuối kéo qua nửa đêm tới khung đầu của hôm sau.
- Có từ 2 tới 6 khung. Giờ bắt đầu không được trùng; hai khung liền nhau phải khác tài khoản.
- Bấm **Thêm khung** để thêm, **Xóa** trên dòng để bỏ.
- Đúng giờ bắt đầu là thuộc khung mới: với lịch 08:00 ngân hàng A, 22:00 ngân hàng B, lúc 21:59:59 dùng A, lúc 22:00:00 dùng B.

Dòng **Trạng thái** cho biết tài khoản đang nhận (vd "Đang nhận Vietcombank …6789") và giờ đổi tiếp theo. Cuối khối là ô **Mệnh giá nạp**: các mức khách chọn khi tự nạp tiền ở máy trạm, cách nhau bằng dấu phẩy (tối đa 8 mức, mỗi mức từ 1.000 đ tới trần một lần nhập). Bấm **Lưu** khi xong.

> [!NOTE]
> **Mã đã hiện là cam kết**
>
> Hộp thu tiền đang mở lúc tới giờ đổi tài khoản vẫn giữ mã đã hiện cho khách. Yêu cầu nạp tiền, đơn chuyển khoản giữ tài khoản lúc tạo, kể cả khi bạn đổi cài đặt sau đó. Nhân viên chỉ thấy tên ngân hàng và bốn số cuối; số tài khoản đầy đủ chỉ Người Quản Lý và nhân viên có quyền Chuyển khoản xem.

<p align="center"><img src="anh/h4-08.png" alt="Cài đặt chuyển khoản"><br><sub>Hình 4.8 Cài đặt chuyển khoản</sub></p>

## 4.8 Nhân viên và phân quyền

Kzone có một **Người Quản Lý** (chủ quán, toàn quyền, tạo lúc mở quầy lần đầu, xem mục [3.1](03-lam-quen-voi-man-hinh-quay.md#31-lần-đầu-mở-quầy-tạo-người-quản-lý)) và nhiều **nhân viên** (thu ngân). Mỗi người trực đăng nhập quầy bằng tài khoản riêng; mọi khoản thu ghi tên người thu, nên báo cáo lọc được theo từng nhân viên.

### Thêm nhân viên

1. Vào **Quản lý › Người dùng › Nhân viên**, bấm **Thêm**. Hộp **Chi tiết nhân viên** mở ra.
2. Điền thông tin cá nhân (họ tên, điện thoại…).
3. Ở phần **Tài khoản**: nhập **Tên đăng nhập** (chỉ chữ không dấu, chữ số và dấu "-", tối đa 30 ký tự; lưu chữ hoa, vd NV01) và **Mật khẩu**. Ô **Nhóm** luôn là Nhân viên.
4. Nếu cần: đặt **Ngày hết hạn** (sau ngày này nhân viên không đăng nhập quầy được), hoặc bỏ tích **Cho phép sử dụng** để tạm khóa tài khoản.
5. Bấm **Thêm**.

Nhân viên bị bỏ tích Cho phép sử dụng khi đăng nhập sẽ thấy "Bạn hãy đi gặp người quản lý!"; nhân viên đã hết hạn thì thấy "Tài khoản này đã hết hạn sử dụng!". Nhân viên và Người Quản Lý không dùng tài khoản của mình để chơi trên máy trạm.

### Sửa, xóa nhân viên

- **Sửa**: mở lại hộp Chi tiết nhân viên. Ô Mật khẩu để trống là giữ mật khẩu cũ. Muốn đổi tên đăng nhập, bấm nút **Sửa** cạnh ô Tên đăng nhập, gõ đúng mã 4 chữ ở hộp **Mã kiểm tra** rồi bấm **Đồng ý** (bước này để tránh đổi tên nhầm).
- **Xóa**: nhân viên bị xóa không đăng nhập quầy được nữa; nếu đang trực thì bị đăng xuất. Lịch sử thu tiền của người đó vẫn giữ trong báo cáo.
- Chỉ Người Quản Lý thêm, sửa, xóa nhân viên. Nhân viên tự sửa được thông tin cá nhân và mật khẩu của chính mình (phải nhập mật khẩu cũ), không đổi được tên đăng nhập, quyền, ngày hết hạn.

<p align="center"><img src="anh/h4-09.png" alt="Thêm nhân viên"><br><sub>Hình 4.9 Thêm nhân viên</sub></p>

### Phân quyền nhân viên

Vào **Quản lý › Người dùng › Phân quyền nhân viên** (chỉ Người Quản Lý). Trang là một bảng:

- Cột **Chức năng**: cây quyền chia 12 nhánh (Máy trạm, Hội viên, Nhật ký hệ thống, Nhật ký giao dịch, Nhóm máy, Nhóm người dùng, Dịch vụ, Quản lý ứng dụng, Khống chế website, Nhật ký website, Cài đặt, Báo cáo). Bấm mũi tên để mở, thu nhánh.
- Mỗi nhân viên một cột ô tích. Tích ô của nhánh là cấp cả nhánh; ô tô đặc nghĩa là nhánh chỉ được cấp một phần.
- Ô **Tìm quyền** ở đầu trang, bên trái: gõ một phần tên quyền (không cần dấu), bảng nhảy tới dòng khớp và tô dòng đó. Có nhiều dòng khớp thì bấm Enter để tới dòng sau, Shift+Enter để về dòng trước.
- Cột **Lưu ý** giải thích các quyền dễ hiểu nhầm, ví dụ quyền nào phải đi kèm quyền khác, quyền nào cũng mở chỗ khác. Hãy đọc cột này trước khi cấp.

Tích, bỏ tích xong, bấm **Lưu**; quầy hỏi "Bạn có chắc muốn cập nhật các quyền cho nhân viên hay không ?". Nếu lần lưu có cấp quyền **Chuyển khoản** cho nhân viên chưa có (kể cả do tích cả nhánh Cài đặt hay Tất cả), quầy hỏi câu khác, nêu tên những người vừa được cấp; bấm Enter là Không. Bấm **Hoàn tác** để bỏ các thay đổi chưa lưu.

### Quyền của nhân viên mới

Nhân viên mới tạo có sẵn sáu quyền: **Đăng nhập (trả tiền sau)**, **Đăng nhập (trả tiền trước)**, **Ngưng sử dụng**, **Đổi máy trạm ONLINE**, **Chuyển tiền khách vãng lai**, **Nhập tiền âm**. Ngoài ra, mọi nhân viên đều làm được các việc không cần quyền: Tính tiền, Ghi giờ tính phí, đổi máy sang máy trống, thêm hội viên, nạp tiền, gọi món, phục vụ, thanh toán dịch vụ, bán thẻ, xem nhật ký giao dịch của chính mình…

Một số việc **chỉ Người Quản Lý** làm được, không cấp cho nhân viên: phân quyền, nhân viên, sao lưu và khôi phục, làm gọn dữ liệu, giá tiền thấp nhất, trần một lần nhập, hình nền màn hình khóa, thẻ nạp tiền, tạo hội viên tự động, nhật ký máy chủ, nâng cấp phiên bản máy trạm.

<table>
<tr><th>Quyền nên cân nhắc</th><th>Mở việc gì</th></tr>
<tr><td>Sửa số tiền thực thu</td><td>Nút sửa số tiền ở hộp Tính tiền và nút sửa tiền trả lại ở hóa đơn khách trả trước. Cho phép thu ít hơn số máy tính.</td></tr>
<tr><td>Ghi giờ miễn phí</td><td>Tặng giờ, tặng tiền cho khách, thu hồi tiền đã tặng.</td></tr>
<tr><td>Cho mượn tiền hội viên</td><td>Cho hội viên mượn tiền (gồm hạn mức tín dụng và số tiền mượn).</td></tr>
<tr><td>Xóa nhật ký giao dịch, Xóa nhật ký hệ thống</td><td>Xóa dòng nhật ký, làm mất dấu vết; nên để Người Quản Lý giữ quyền này.</td></tr>
<tr><td>Nhóm người dùng, Nhóm máy, Cách làm tròn tiền</td><td>Đổi giá và cách tính tiền.</td></tr>
<tr><td>Chuyển khoản</td><td>Đổi được tài khoản nhận tiền của quán. Không nên cấp, trừ quán để nhân viên nhận chuyển khoản vào tài khoản riêng rồi cuối ca nộp lại; đầu ca nhân viên phải tự đổi sang tài khoản của mình. Lúc Lưu, quầy hỏi rõ tên người được cấp.</td></tr>
<tr><td>Các quyền Báo cáo</td><td>Mở từng cách xem ở Tra cứu. Quyền gốc chỉ cho thấy số do chính mình thu; muốn thấy của mọi nhân viên phải tích thêm quyền "(mọi nhân viên)" đi kèm.</td></tr>
</table>

> [!NOTE]
> **Khi nhân viên thiếu quyền**
>
> Mục cần quyền bị ẩn (ở menu chuột phải của máy trạm) hoặc mờ (ở chỗ khác); nếu vẫn tới được thao tác, quầy báo "Bạn không có quyền thực hiện chức năng này.". Kzone **không** hỏi tên, mật khẩu của người khác để làm thay. Việc cần quyền cao hơn thì Người Quản Lý tự làm: nhân viên bấm **KHÓA** (Khóa chương trình), Người Quản Lý đăng nhập, làm xong rồi khóa lại để nhân viên đăng nhập tiếp. Đổi người trực không ảnh hưởng máy đang chơi.

> [!NOTE]
> **Gợi ý**
>
> Chỉ cấp cho nhân viên ca những quyền cần cho ca làm việc; giữ các quyền sửa giá, sửa số tiền thực thu, xóa nhật ký cho Người Quản Lý.

<p align="center"><img src="anh/h4-10.png" alt="Phân quyền nhân viên"><br><sub>Hình 4.10 Phân quyền nhân viên</sub></p>

## 4.9 Mặt hàng dịch vụ

Khai báo món ăn, đồ uống, nhóm hàng, đơn vị tính trước khi bán: xem mục [7.1](07-ban-hang-dich-vu-va-kho.md#71-danh-mục-mặt-hàng).

## 4.10 Lịch sao lưu

Kzone tự sao lưu mỗi giờ, nhưng bạn nên bật thêm lịch sao lưu vào một thư mục ở ổ đĩa khác ngay từ ngày đầu: xem mục [12.4](12-cai-dat-du-lieu-va-an-toan.md#124-lịch-lưu-trữ-dự-phòng).

---

[← Chương 3. Làm quen với màn hình quầy](03-lam-quen-voi-man-hinh-quay.md) · [Mục lục](README.md) · [Chương 5. Vận hành máy trạm hằng ngày →](05-van-hanh-may-tram-hang-ngay.md)
