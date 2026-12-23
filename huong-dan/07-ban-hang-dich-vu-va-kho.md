# Chương 7. Bán hàng, dịch vụ và kho

Chương này hướng dẫn lập danh mục món (đồ ăn, nước uống, thuốc lá, thẻ điện thoại…), nhận món khách gọi, gọi món thay khách, thu tiền món và theo dõi kho. Các việc nằm ở hai nơi:

<table>
<tr><th>Nơi</th><th>Dùng để</th></tr>
<tr><td>Quản lý › Dịch vụ, kho</td><td>Quản lý mặt hàng, Nhập kho, Điều chỉnh, Chốt kho.</td></tr>
<tr><td>Tab Bán hàng (<kbd>F4</kbd>)</td><td>Gọi dịch vụ, Phục vụ, Thanh toán (cùng Bán thẻ Combo, Bán thẻ nạp tiền ở chương 8).</td></tr>
</table>

Báo cáo bán hàng và kho xem ở Tra cứu (mục [11.8](11-tra-cuu-nhat-ky-va-bao-cao.md#118-nhóm-doanh-thu) và 11.11).

## 7.1 Danh mục mặt hàng

Mở **Quản lý › Dịch vụ, kho › Quản lý mặt hàng**. Sau khi cài, danh mục trống; bạn tự thêm các món quán bán. Bảng có các cột:

<table>
<tr><th>Cột</th><th>Nghĩa</th></tr>
<tr><td>Tên dịch vụ</td><td>Tên món, hiện trên thực đơn máy trạm và hóa đơn.</td></tr>
<tr><td>Giá bán</td><td>Giá một đơn vị gốc.</td></tr>
<tr><td>Đơn vị gốc</td><td>Đơn vị bán lẻ: lon, ly, phần, gói…</td></tr>
<tr><td>Số lượng tồn</td><td>Chỉ có số khi món bật Quản lý tồn (mục 7.9); món không theo dõi tồn để trống.</td></tr>
<tr><td>Trạng thái</td><td>"Sử dụng" hoặc "Không sử dụng" (món tạm ngừng bán).</td></tr>
</table>

Bảng chia theo nhóm dịch vụ (Thức ăn, Thức uống…), mỗi nhóm có một dòng tiêu đề kèm số món.

Trên bảng, từ trái sang: ô **Tìm dịch vụ** (gõ một phần tên, không cần dấu), các nút **Thêm**, **Sửa**, **Xóa**, **Quản lý nhóm**, **Quản lý đơn vị**; bên phải có ô lọc theo nhóm và **Làm mới**. Bấm đúp một dòng để sửa. Nhân viên chỉ thấy các nút mà mình được cấp quyền (nhánh Dịch vụ ở Phân quyền nhân viên).

### Xếp thứ tự món

Đưa món bán chạy lên đầu để khách và nhân viên thấy trước. Thứ tự này dùng cho Gọi dịch vụ ở quầy, Quản lý kho và thực đơn trên máy trạm.

- Kéo dấu **⠿** ở đầu dòng tới chỗ mới rồi thả: lưu ngay. Nhấn <kbd>Esc</kbd> khi đang kéo để hủy.
- Hoặc bấm chuột phải vào món, chọn **Đưa lên đầu nhóm**, **Lên**, **Xuống**, **Đưa xuống cuối nhóm**.
- Chỉ xếp được trong cùng một nhóm: khi kéo, các nhóm khác mờ đi. Muốn chuyển món sang nhóm khác thì **Sửa** món rồi chọn nhóm. Thứ tự các nhóm đổi ở Quản lý nhóm (mục [7.2](#72-nhóm-đơn-vị-đơn-vị-quy-đổi)).
- Không thấy dấu ⠿: xóa chữ ở ô tìm, bấm tiêu đề cột đang sắp tới khi hết mũi tên, hoặc tài khoản chưa có quyền Sửa dịch vụ.
- Nhóm chưa xếp lần nào thì món theo thứ tự ABC. Nhóm đã xếp thì món mới thêm nằm cuối nhóm.

<p align="center"><img src="anh/h7-01.png" alt="Quản lý mặt hàng"><br><sub>Hình 7.1 Quản lý mặt hàng</sub></p>

### Thêm một món

1. Bấm **Thêm**. Hộp **Thêm dịch vụ** mở ra, gồm hai khối: bên trái là các ô nhập, bên phải là hình của món và bản xem trước thẻ món như khách thấy trên máy trạm.
2. **Tên dịch vụ**: gõ tên. Phần mềm gợi ý các tên thường gặp (Sting, Mì xào bò, Trà đá…), chọn gợi ý nếu đúng món.
3. **Giá**: giá bán một đơn vị gốc, từ 0 tới 9.999.999 đ.
4. **Nhóm**: chọn nhóm (mặc định Thức ăn). Chưa có nhóm cần dùng thì bấm **Nhóm mới** ngay cạnh ô, gõ tên rồi bấm **Thêm**.
5. **Đơn vị gốc**: chọn đơn vị bán lẻ (lon, ly, phần…). Chưa có thì bấm **Đơn vị mới** như trên.
6. **Cho phép sử dụng**: giữ dấu chọn thì món được bán.
7. Khối **Tồn kho**: chọn **Quản lý tồn** nếu muốn theo dõi số lượng của món (nước đóng chai, thuốc lá…); khi đó nhập thêm **Cảnh báo khi tồn ≤** (mục [7.9](#79-quản-lý-tồn-và-cảnh-báo-tồn-thấp)). Món pha chế, nấu tại chỗ thường không cần quản lý tồn.
8. Khối hình (bên phải): bấm **Chọn hình** để lấy ảnh món (tệp png, jpg, gif, bmp, webp). Phần mềm tự cắt ảnh thành hình vuông và thu nhỏ; chọn **Phủ kín** (cắt phần giữa cho đầy khung) hoặc **Vừa khung** (giữ trọn ảnh). Bấm **Bỏ hình** để xóa ảnh; món không có hình sẽ dùng một biểu tượng chung.
9. Bấm **Thêm**. Hộp không tự đóng để bạn thêm tiếp món khác; xong thì bấm **Đóng**.

<p align="center"><img src="anh/h7-02.png" alt="Hộp Thêm dịch vụ: ô nhập bên trái, hình và xem trước bên phải"><br><sub>Hình 7.2 Hộp Thêm dịch vụ: ô nhập bên trái, hình và xem trước bên phải</sub></p>

> [!NOTE]
> **Mẹo chọn ảnh**
>
> Dùng ảnh vuông, món ở giữa, nền đơn giản. Ảnh chụp bằng điện thoại dùng được ngay, phần mềm tự thu nhỏ.

Các câu báo thường gặp khi lưu: thiếu tên, giá, nhóm hay đơn vị ("Vui lòng nhập tên dịch vụ."…); tên đã có ("Dịch vụ 'Sting' đã tồn tại.", so không phân biệt chữ hoa, chữ thường); ảnh không đọc được ("Không đọc được tập tin.").

### Sửa món, đổi giá

Chọn món, bấm **Sửa** (hoặc bấm đúp), đổi các ô rồi bấm **Cập nhật**. Lưu ý:

- Đổi giá chỉ áp cho lần gọi sau. Món khách đã gọi từ máy trạm giữ giá lúc gọi; món quầy đã Chấp nhận giữ giá lúc Chấp nhận.
- **Đơn vị gốc** chỉ đổi được khi món chưa từng được bán hay nhập kho.

### Ngừng bán, xóa món

- **Tạm ngừng bán** (hết hàng lâu, món theo mùa): Sửa món, bỏ chọn **Cho phép sử dụng**. Món biến khỏi thực đơn máy trạm và danh sách gọi món ở quầy nhưng vẫn ở danh mục, bật lại lúc nào cũng được.
- **Xóa**: chọn một hay nhiều món (giữ <kbd>Ctrl</kbd> hoặc <kbd>Shift</kbd>), bấm **Xóa**, xác nhận. Không xóa được món đã có trong nhật ký giao dịch (đã từng bán) hay món đang là món tặng kèm của một loại Thẻ Combo; khi đó phần mềm báo lý do và không xóa món nào. Món đã bán thì dùng cách tạm ngừng bán ở trên.

## 7.2 Nhóm, đơn vị, đơn vị quy đổi

Sau khi cài, phần mềm có sẵn 4 nhóm (Thức ăn, Thức uống, Thuốc lá, Thẻ) và 12 đơn vị (phần, tô, dĩa, chai, lon, ly, két, thùng, điếu, gói, cây, thẻ).

- **Quản lý nhóm** (hộp "Quản lý nhóm dịch vụ"): gõ tên vào ô trên cùng rồi bấm **Thêm**; sửa, xóa bằng biểu tượng bút chì, thùng rác ở cuối dòng (hoặc nhấp đúp để sửa); kéo dấu **⠿** ở đầu dòng (hoặc bấm chuột phải) để đổi thứ tự. Thứ tự nhóm là thứ tự các tab trên thực đơn máy trạm, nên đưa nhóm bán chạy lên đầu. Chỉ xóa được nhóm không còn món nào.
- **Quản lý đơn vị**: thêm, sửa, xóa như Quản lý nhóm. Chỉ xóa được đơn vị không còn món nào dùng.
- **Đơn vị quy đổi**: dùng khi nhập hàng theo thùng, két mà bán lẻ theo lon, chai. Đơn vị quy đổi đặt riêng cho từng món, mở bằng nút **Đơn vị quy đổi** ở trang Nhập kho (mục [7.10](#710-nhập-kho)). Ví dụ món Sting (đơn vị gốc lon): ở hàng trên cùng chọn đơn vị nhập "thùng", gõ 24 cho đúng nghĩa "thùng = 24 lon", rồi bấm **Thêm**. Khi đó nhập 2 thùng thì kho tăng 48 lon. Sửa, xóa như Quản lý nhóm.

## 7.3 Khách gọi món tại máy trạm, quầy nhận ở Phục vụ

Khách vãng lai và hội viên đang dùng máy bấm **Dịch vụ** trên bảng điều khiển, chọn món theo tab nhóm, có thể ghi một dòng **Ghi chú** cho cả đơn (ví dụ "ít đá", "mang ra sau 10 phút"), rồi bấm **Yêu cầu**. Mỗi lần gọi là một **đơn** có mã dạng **DV12**. Khách chơi bằng Thẻ Combo cũng gọi món được, nhưng quầy chỉ Thanh toán hoặc Hủy bỏ món của khách combo (không Chấp nhận để thu sau). Phía khách xem ở mục [13.4](13-may-tram-nhin-tu-phia-khach.md#134-bảng-điều-khiển-trong-phiên).

Khi có đơn mới, quầy:

- Phát tiếng chuông một lần.
- Tô màu "Gọi dịch vụ" cho máy đó trên lưới máy (màu chỉnh ở Cài đặt › Quầy › Điều chỉnh màu).
- Thêm món vào **Bán hàng › Phục vụ** (danh sách "Danh sách dịch vụ chờ").

Trang **Phục vụ**: bên trái là danh sách tên máy có món chờ, bên phải là món của máy đang chọn, món mới nhất trên cùng, với các cột Tên dịch vụ, Ngày, Giờ, Tên máy, Mã đơn, Số lượng, Đơn vị gốc, Giá bán, Thành tiền, Ghi chú.

<p align="center"><img src="anh/h7-03.png" alt="Bán hàng › Phục vụ: danh sách dịch vụ chờ"><br><sub>Hình 7.3 Bán hàng › Phục vụ: danh sách dịch vụ chờ</sub></p>

Cách xử lý một đơn:

1. Chọn máy ở danh sách bên trái, tích các món (hoặc **Chọn tất cả**).
2. Bấm **Chấp nhận**: quán nhận làm món, tiền món được ghi lại để thu sau (mục [7.6](#76-thanh-toán-dịch-vụ)). Khách thấy "Quầy đã nhận đơn DV12." trên máy trạm.
3. Hoặc bấm **Hủy bỏ** nếu quán không phục vụ được; khách được báo món đã bị hủy.

Muốn thu tiền ngay khi mang món ra (không cần Chấp nhận trước), mở hộp Dịch vụ của máy (mục [7.4](#74-gọi-dịch-vụ-hộ-khách)) và bấm **Thanh toán**.

> [!IMPORTANT]
> **Món thiếu hàng**
>
> Máy trạm không hiện số tồn, nên khách có thể gọi quá số còn trong kho. Khi đó Chấp nhận (và Thanh toán, Cấn trừ) bị chặn, quầy thấy dòng như "+ Sting: tồn [5], gọi [10]." và khách được báo món không đủ hàng. Món vẫn nằm chờ tới khi bạn Hủy bỏ; muốn bán số còn lại thì hủy rồi gọi hộ lại đúng số lượng (mục [7.4](#74-gọi-dịch-vụ-hộ-khách)).

- Món khách gọi được giữ lại kể cả khi quầy đang không có người trực hay máy chủ khởi động lại; chỉ rời khỏi danh sách chờ khi quầy Chấp nhận, Thanh toán, Cấn trừ hay Hủy bỏ, hoặc khi phiên của khách kết thúc.
- Phiên kết thúc hay rời máy (Tính tiền, Xem hóa đơn và thanh toán, Ngưng sử dụng, Khóa máy trạm, khách đăng xuất, hết giờ, hết tiền, máy hội viên tắt…) mà còn món quầy chưa nhận thì các món đó **tự hủy**, như bấm Hủy bỏ. Máy khách vãng lai trả sau tắt rồi chờ Đăng nhập lại thì món vẫn giữ. Quầy luôn Chấp nhận (hoặc Thanh toán) rồi mới giao món, nên món tự hủy là món chưa giao. Đơn chuyển khoản tự hủy được ghi ở Nhật ký máy chủ ("Phiên kết thúc, tự hủy đơn chuyển khoản…") để dò khi khách báo đã chuyển tiền. Đổi máy không hủy: món đi theo khách sang máy mới.
- Khách được tự hủy đơn tiền mặt khi quầy chưa nhận món nào; quầy thấy thông báo "MAY05 đã hủy đơn DV12." Quầy đã nhận thì khách không tự hủy được nữa.
- Ghi chú của khách hiện ở dòng "Ghi chú: …" dưới đầu đơn, ở cột Ghi chú và trên hóa đơn dịch vụ. Ghi chú không sửa được sau khi gửi.

### Đơn chuyển khoản

Nếu quán đã khai báo tài khoản ngân hàng (Cài đặt › Tính tiền › Chuyển khoản, mục [4.7](04-thiet-lap-ban-dau-lam-mot-lan.md#47-nhận-chuyển-khoản)), khách được chọn trả bằng **Chuyển khoản** khi gọi món và quét mã VietQR trên máy trạm. Đơn chuyển khoản hiện thành một khối riêng có nhãn "Chuyển khoản" (mã đơn, món, Tổng tiền) ở Phục vụ, Gọi dịch vụ và hộp Dịch vụ của máy.

- Mở ứng dụng ngân hàng của quán, thấy tiền đã về **đủ** thì mới bấm **Thanh toán** của khối đó. Hộp xác nhận hiện số tiền, nội dung chuyển khoản và câu "Chỉ xác nhận khi đã về đủ số tiền."
- Đơn chuyển khoản chỉ thu hoặc hủy **cả đơn**, không Chấp nhận, không Cấn trừ, không đổi số lượng. Khách đổi ý (bớt món, muốn ghi nợ) thì Hủy bỏ đơn rồi gọi hộ lại.
- Hủy đơn chuyển khoản: phần mềm nhắc trả lại tiền nếu khách đã chuyển. Việc trả lại tiền làm ngoài phần mềm.

## 7.4 Gọi dịch vụ hộ khách

Khi khách gọi miệng ở quầy hoặc nhờ nhân viên, quầy thêm món cho máy của khách theo một trong hai cách:

- **Bán hàng › Gọi dịch vụ**: chọn máy ở ô **Chọn máy** phía trên.
- Trên lưới máy: bấm chuột phải máy › **Dịch vụ**. Hộp **Dịch vụ** của máy mở ra.

Hai nơi có cùng bố cục: bên trái là **phiếu món của máy**, bên phải là **danh sách dịch vụ** (Tên dịch vụ, Giá bán, Tồn; ô tìm theo tên và ô lọc nhóm). Bấm một món ở danh sách để thêm 1 phần vào phiếu; bấm tiếp để cộng thêm. Có thể gõ tên vào ô tìm rồi nhấn <kbd>Enter</kbd> để thêm món đầu danh sách.

<p align="center"><img src="anh/h7-04.png" alt="Hộp Dịch vụ của một máy"><br><sub>Hình 7.4 Hộp Dịch vụ của một máy</sub></p>

Phiếu món có hai nhóm:

<table>
<tr><th>Nhóm</th><th>Gồm</th></tr>
<tr><td>Chờ chấp nhận</td><td>Món khách gọi (chia theo đơn, mỗi đơn có dòng "DV12 · giờ gọi") và món quầy vừa thêm. Sửa số lượng được ngay trên dòng. Nút <b>Chấp nhận</b> nằm trên dòng của nhóm này.</td></tr>
<tr><td>Đã chấp nhận, chưa thu</td><td>Món quán đã nhận, đang chờ thu tiền. Không sửa số lượng được (muốn đổi thì hủy rồi gọi lại).</td></tr>
</table>

Thanh lệnh dưới phiếu áp cho các món đang tích ở cả hai nhóm: **Hủy bỏ**, **In**, **Cấn trừ** (chỉ máy hội viên), ô **Hình thức** và **Thanh toán**. Món mới hiện trên phiếu được tích sẵn.

> [!IMPORTANT]
> **Món gọi hộ chưa được lưu**
>
> Món quầy vừa thêm chỉ nằm trên màn hình cho tới khi bạn bấm **Chấp nhận**, **Thanh toán** hoặc **Cấn trừ**. Đóng hộp hay rời trang trước đó thì các món này mất.

- Chỉ gọi món được cho máy đang có khách vãng lai (trả sau, trả trước) hoặc hội viên. Máy dùng Thẻ Combo, nhân viên, đăng nhập ADMIN hay máy trống không gọi hộ được; máy Thẻ Combo chỉ có mục Dịch vụ khi khách combo đã gọi món, để quầy Thanh toán hoặc Hủy bỏ.
- Máy trả trước đã hết giờ mà còn món chưa thu: máy về trống nhưng cột Tên người dùng vẫn ghi tên máy, menu chuột phải vẫn có **Dịch vụ** để thu nốt (không gọi thêm món được).

### Món khách trước chưa trả

Khi máy đang có khách, hộp Dịch vụ của máy (và trang Gọi dịch vụ) chỉ có món của chính khách đó. Món khách đang ngồi gọi mà quầy chưa chấp nhận thì tự hủy khi họ rời máy. Món đã chấp nhận mà khách trước chưa trả là khoản chưa thu: lúc nào cũng thu hoặc hủy được ở **Bán hàng › Thanh toán** và **Xem tất cả công nợ**. Khi máy không có khách (máy trống hoặc đã tắt), cột Tên người dùng vẫn ghi tên, và hộp Dịch vụ của máy hiện mục **Món khách trước chưa trả** với bảng **Món đã chấp nhận chưa thu** (có ngày, giờ gọi): tích món rồi bấm **Thanh toán** để thu ngay, hoặc **Hủy bỏ**.

Hội viên đã rời máy mà còn nợ dịch vụ: mọi món nợ của tài khoản đó, kể cả món gọi ở máy khác, hiện ở mục Món khách trước chưa trả của máy hội viên ngồi sau cùng, khi máy chưa có khách nào khác ngồi vào. Muốn trừ vào tiền trong tài khoản thì dùng **Cấn trừ** ở hộp Trả nợ (mục [6.6](06-hoi-vien.md#66-cho-mượn-tiền-trả-nợ)); phí chuyển đến thì thu ở hộp Trả nợ hoặc Xem tất cả công nợ.

## 7.5 Khách không sử dụng máy

Khách chỉ mua nước, thuốc lá mang đi:

1. Mở **Bán hàng › Gọi dịch vụ**, bấm **Dịch vụ cho khách không sử dụng máy** (góc phải hàng tab). Ô máy chuyển sang **KHACHTAIQUAY**.
2. Bấm các món, sửa số lượng nếu cần.
3. Chọn Hình thức, bấm **Thanh toán**.

Với khách tại quầy chỉ dùng được Thanh toán (nút Chấp nhận bị mờ); phần mềm thu đúng tiền món, không làm tròn. Tiền vào doanh thu dịch vụ như món bán cho máy.

## 7.6 Thanh toán dịch vụ

Có ba cách thu tiền món:

<table>
<tr><th>Cách</th><th>Khi nào dùng</th><th>Tiền đi đâu</th></tr>
<tr><td><b>Thanh toán</b> ngay</td><td>Khách trả tiền lúc nhận món.</td><td>Thu đúng tiền món, không làm tròn (1 Trà đá 1.200 đ thu 1.200 đ).</td></tr>
<tr><td><b>Chấp nhận</b> rồi thu sau</td><td>Khách muốn trả cùng tiền giờ.</td><td>Khách vãng lai trả sau: món cộng vào Dịch vụ phí, thu khi Tính tiền (mục 5.2). Hội viên: thành <b>nợ dịch vụ</b> của tài khoản, thu ở hộp Trả nợ (mục 6.6) hoặc Cấn trừ.</td></tr>
<tr><td><b>Cấn trừ</b></td><td>Hội viên muốn trừ vào tiền trong tài khoản.</td><td>Trừ Số tiền còn lại của hội viên.</td></tr>
</table>

### Thanh toán bằng tiền mặt hoặc chuyển khoản

1. Tích các món cần thu ở phiếu món (hộp Dịch vụ, Gọi dịch vụ) hoặc ở **Bán hàng › Thanh toán**.
2. Ở ô **Hình thức** chọn **Tiền mặt** hoặc **Chuyển khoản**.
3. Bấm **Thanh toán**. Chọn Chuyển khoản thì hộp **Chuyển khoản** hiện mã VietQR theo số tiền để khách quét; thấy tiền về thì xác nhận.

Trang **Bán hàng › Thanh toán** ("Danh sách dịch vụ cần thanh toán") gom mọi món đã Chấp nhận mà chưa thu của mọi máy, cùng cột như Phục vụ. Trang có các nút Thanh toán, Cấn trừ, Hủy bỏ. Dùng trang này để thu dồn cuối buổi hoặc kiểm tra còn món nào chưa thu.

<p align="center"><img src="anh/h7-05.png" alt="Bán hàng › Thanh toán"><br><sub>Hình 7.5 Bán hàng › Thanh toán</sub></p>

### Cấn trừ vào tài khoản hội viên

Chức năng này chỉ có ở máy hội viên và chỉ dành cho nhân viên được cấp quyền Cấn trừ. Tích món, bấm **Cấn trừ**. Phần mềm hiện số tiền còn lại của hội viên, tổng phí dịch vụ và hỏi "Bạn có muốn cấn trừ vào tài khoản của hội viên này không?". Bấm Có thì tài khoản giảm đúng tiền món.

Không cấn trừ được (phần mềm báo "Không được phép cấn trừ.") khi:

- hội viên đang nợ tiền mượn;
- tổng tiền hội viên đã nạp nhỏ hơn tiền món (hội viên chỉ có tiền được tặng thì không cấn trừ được);
- số tiền còn lại trong tài khoản nhỏ hơn tiền món.

> [!NOTE]
> **Giá nào được tính?**
>
> Món khách gọi từ máy trạm tính theo giá lúc khách gọi. Món quầy gọi hộ tính theo giá lúc Chấp nhận hay Thanh toán. Ví dụ: gọi 2 Sting lúc giá 11.000 đ, Chấp nhận, sau đó sửa giá thành 12.000 đ: khi Tính tiền, Dịch vụ phí vẫn là 22.000 đ.

## 7.7 In hóa đơn dịch vụ

Tích các món trên phiếu rồi bấm **In** để in **Hóa đơn dịch vụ**: tên, địa chỉ, điện thoại phòng máy; **Máy** in đậm để người mang món tới đúng máy; tài khoản (khi món của một hội viên), giờ gọi, số hóa đơn (khi món đã chấp nhận), nhân viên in; từng món với số lượng × đơn giá và thành tiền; tổng cộng. Các món cùng một đơn thì hóa đơn có thêm dòng "Đơn DV12" và dòng Ghi chú của khách, nên nhiều quán dùng bản in này làm phiếu chuyển cho người pha chế, nấu món.

- Máy in dùng cho Hóa đơn dịch vụ chọn ở **Cài đặt › Quầy › Máy in**, ô **Hóa đơn dịch vụ** (máy in A4 hoặc máy in nhiệt POS 58, POS 80). Chọn "Hộp in của Windows" thì mỗi lần in sẽ hiện hộp chọn máy in.
- Nên in trước khi thu tiền, vì món đã thanh toán sẽ không còn trên phiếu.
- Ở trang Phục vụ không có nút In; in từ hộp Dịch vụ của máy hoặc trang Gọi dịch vụ.

## 7.8 Hủy dịch vụ

Tích món, bấm **Hủy bỏ**, xác nhận. Hủy được món ở cả hai nhóm:

- Món đang chờ chấp nhận: bỏ đi, không ghi gì vào sổ.
- Món đã chấp nhận, chưa thu: bỏ món khỏi số tiền khách phải trả, trả lại số lượng vào kho và ghi "Hủy dịch vụ" vào Nhật ký máy chủ (Người Quản Lý xem được ai đã hủy).

Không hủy được món đã thanh toán hay đã cấn trừ; ở máy nhận cũng không hủy được món chuyển từ máy khác sang. Khách đang ngồi máy được báo "Quầy đã hủy món: Sting × 2."

Muốn sửa số lượng món đã chấp nhận: hủy món đó rồi gọi lại đúng số lượng.

## 7.9 Quản lý tồn và cảnh báo tồn thấp

Chỉ món bật **Quản lý tồn** (mục [7.1](#71-danh-mục-mặt-hàng)) mới được theo dõi kho. Với các món này:

- Kho giảm khi món được Chấp nhận, Thanh toán ngay hoặc Cấn trừ; món chỉ mới gọi chưa trừ kho. Hủy món đã chấp nhận thì kho cộng lại.
- Kho không bao giờ xuống dưới 0: thiếu hàng thì quầy không Chấp nhận, Thanh toán được (mục [7.3](#73-khách-gọi-món-tại-máy-trạm-quầy-nhận-ở-phục-vụ)).
- Món tặng kèm Thẻ Combo cũng trừ kho (giá 0 đ).

**Cảnh báo tồn thấp**: món có tồn nhỏ hơn hoặc bằng ngưỡng "Cảnh báo khi tồn ≤" được tô chữ màu cảnh báo, đậm, ở mọi danh sách dịch vụ của quầy (Quản lý mặt hàng, Gọi dịch vụ, hộp Dịch vụ, Nhập kho, Điều chỉnh). Không có hộp báo bật lên, vì vậy nhân viên nên để ý cột tồn khi gọi món và báo chủ quán đi nhập hàng.

Trang Nhập kho, Điều chỉnh có hai cột số lượng: **SL thực tế** là số đang có trong kho, **SL dự kiến** là số lẽ ra phải có theo sổ (chỉ đổi khi nhập, bán). Hai số lệch nhau là do đã Điều chỉnh (hư, vỡ, thất thoát) kể từ lần chốt kho trước.

## 7.10 Nhập kho

Mở **Quản lý › Dịch vụ, kho › Nhập kho**. Bên trái là các món có Quản lý tồn (Tên dịch vụ, SL dự kiến, SL thực tế, Đơn vị gốc); gõ vào ô **Tìm dịch vụ** hoặc lọc theo nhóm để tìm nhanh.

1. Chọn món ở danh sách bên trái.
2. Ở khối **Thông tin nhập kho** nhập **Số lượng nhập**, chọn **Đơn vị nhập** (đơn vị gốc hoặc đơn vị quy đổi đã đặt; chưa có thì bấm **Đơn vị quy đổi** để thêm), nhập **Giá nhập** theo đơn vị nhập (phải lớn hơn 0).
3. Bấm **Thêm** để đưa dòng vào **Danh sách nhập kho** (cột Tên dịch vụ, Số lượng, Đơn vị gốc, Giá nhập, Thành tiền; dưới cùng là Tổng thành tiền). **Bỏ qua** để xóa các ô đang nhập.
4. Lặp lại cho các món khác của cùng lô hàng.
5. Bấm **Cập nhật**, xác nhận "Bạn có chắc muốn nhập kho 3 dòng, tổng …?". Cả danh sách được ghi cùng lúc.

<p align="center"><img src="anh/h7-06.png" alt="Nhập kho"><br><sub>Hình 7.6 Nhập kho</sub></p>

Ví dụ: Sting đơn vị gốc lon, quy đổi 1 thùng = 24 lon. Nhập 2 thùng, giá nhập 240.000 đ/thùng: Thành tiền 480.000 đ, kho Sting tăng 48 lon (cả SL thực tế và SL dự kiến).

- **In**: in "DANH SÁCH NHẬP KHO" của danh sách đang có (để đối chiếu với hóa đơn nhà cung cấp).
- **Xóa**: bỏ cả danh sách chưa cập nhật.
- Danh sách chưa bấm Cập nhật chỉ nằm trên màn hình; nếu bạn rời trang, phần mềm sẽ hỏi lại trước khi bỏ danh sách.

## 7.11 Điều chỉnh tồn

Dùng khi số đếm thật khác số trên phần mềm: hàng hư, vỡ, hết hạn, mất, hoặc nhập nhầm. Mở **Quản lý › Dịch vụ, kho › Điều chỉnh**.

1. Chọn món ở danh sách bên trái.
2. Ở khối **Thông tin điều chỉnh** chọn **Loại** Giảm hoặc Tăng, rồi nhập **SL điều chỉnh** hoặc **SL thực tế** (số đếm được); ô kia tự tính. Ghi **Ghi chú** lý do (ví dụ "vỡ 2 chai").
3. Bấm **Thêm** để đưa vào Danh sách điều chỉnh; làm tiếp các món khác.
4. Bấm **Cập nhật**, xác nhận.

Điều chỉnh chỉ đổi SL thực tế, SL dự kiến giữ nguyên để lần chốt kho thấy rõ phần chênh lệch. Giảm quá số đang có thì phần mềm báo và không thêm dòng. Nút **In**, **Xóa** như ở Nhập kho.

## 7.12 Chốt kho

Chốt kho là khép lại một kỳ kho: phần mềm ghi lại cho từng món số đầu kỳ, số nhập, số bán, số điều chỉnh, số dự kiến và số thực tế, rồi mở kỳ mới. Kết quả xem ở báo cáo Tổng hợp tồn kho (mục [11.11](11-tra-cuu-nhat-ky-va-bao-cao.md#1111-báo-cáo-kho)).

1. Đếm hàng thật, dùng Điều chỉnh (mục [7.11](#711-điều-chỉnh-tồn)) để SL thực tế khớp số đếm.
2. Mở **Quản lý › Dịch vụ, kho › Chốt kho**. Bảng là bản xem trước của lần chốt: Tên dịch vụ, SL chênh lệch, SL dự kiến, SL thực tế, Đơn vị gốc.
3. Ghi **Ghi chú** nếu cần (ví dụ "Kiểm kho cuối tháng 11"), bấm **Chốt kho**, xác nhận "Bạn có chắc muốn thực hiện thao tác chốt kho?".

Chốt kho áp cho mọi món có Quản lý tồn cùng lúc. Sau khi chốt, SL dự kiến được đặt bằng SL thực tế; kỳ đã chốt không sửa được.

> [!NOTE]
> **Khi nào nên chốt kho?**
>
> Chốt theo nhịp cố định để báo cáo kho dễ so sánh: cuối tuần hoặc cuối tháng, sau khi đã đếm hàng và điều chỉnh. Nên chốt vào lúc vắng khách (đầu ca sáng) để hàng bán ra trong lúc đếm không làm lẫn số. Nên chốt thêm một lần khi bàn giao kho giữa hai người phụ trách.

---

[← Chương 6. Hội viên](06-hoi-vien.md) · [Mục lục](README.md) · [Chương 8. Thẻ nạp tiền và Thẻ Combo →](08-the-nap-tien-va-the-combo.md)
