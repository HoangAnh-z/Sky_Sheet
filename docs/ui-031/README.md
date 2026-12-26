# Phòng Nhạc Sky · Đánh giá UI/UX

**2026-12-26 · Bản tại máy `upgrade3` · `92b6971`**

[Nhật ký yêu cầu 031](../prompts/031-phan-tich-ui-ux.md) · [Tiến độ](../STATUS.md)

**Đề xuất giữ bàn đàn và lưới nốt làm trung tâm.** Người chơi cần nhận ra ngay mình đang chơi lớp nào, đang ở bước nào và thao tác nào sẽ giữ lại phần vừa soạn. Ưu tiên xử lý các thao tác bị che và nguy cơ lưu nhầm trước khi tinh chỉnh màu sắc.

Các ảnh trong báo cáo chụp giao diện hiện tại. Các bố cục, câu chữ và thông số đề xuất bên dưới chưa được triển khai.

## 1. Bốn việc nên làm trước

| Mức | Tình huống kiểm tra | Điều quan sát được | Đề xuất giữ nguyên nghiệp vụ |
|---|---|---|---|
| P0 | Sửa ô bản nhạc dạng chữ rồi bấm **Lưu bài tại máy** ngay | Thông báo thành công, nội dung vừa sửa bị thay bằng bản đang soạn. Mở lại vẫn thấy bản cũ. | Ghi rõ đối tượng của từng nút. Đặt **Áp dụng vào lưới** cạnh ô chữ và **Lưu bản đang soạn** trong nhóm quản lý bài. |
| P0 | Mở trang ở 844 × 390, thêm lớp và cuộn xuống hết | **Dàn nhạc** hiện 2/8 nhưng danh sách lớp cao 0 px, không thể chạm để đổi lớp. | Để danh sách cao ít nhất một thẻ và cho vùng soạn cuộn dọc tới các lớp. Bỏ ràng buộc ép bảng nằm trong chiều cao còn thừa. |
| P0 | Ở 375 × 667, cuộn xuống cuối, chuyển tiêu điểm từ **Hiện tất cả lớp** về **Đến** bằng Shift + Tab | Nút đang được chọn nằm sau **Ghi tiếp**. Bấm vào vị trí này có thể kích hoạt ghi. | Chừa khoảng cuộn theo chiều cao thực của thanh phát. Khi ít chỗ, rút gọn phần tên bài và giữ các nút điều khiển rõ ràng. |
| P1 | Đăng ký ở 390 × 844 với bộ màu mặc định | Nhìn xuyên hộp thoại thấy phím đàn. Chữ hướng dẫn tên đăng nhập 11 px có độ tương phản ước tính 2,97:1 ở giao diện sáng và 7,03:1 ở giao diện tối. | Dùng nền đặc cho hộp thoại, tăng cỡ chữ hướng dẫn. Mục tiêu tối thiểu 4,5:1 cho chữ thường trên từng nền. |

**Hai vấn đề có thể bị nhầm với lỗi mất dữ liệu.** Thứ nhất, thao tác lưu lấy nội dung từ lưới. Thứ hai, ở 390 × 844, vùng nhìn thấy của lưới cao 208 px trên tổng 368 px. Với bài mẫu ban đầu, tất cả các nốt thuộc những cột đang thấy đều nằm dưới mép nhìn. Người dùng có thể tưởng bài trống ngay cả khi đã cuộn tới lưới.

### Bằng chứng trên điện thoại

| Cuộn đến cuối trang ở 375 × 667 | Đăng ký ở 390 × 844 |
|---|---|
| ![Thanh phát chồng lên công cụ chọn bước](thanh-phat.png) | ![Chữ trên bàn đàn hiện xuyên qua biểu mẫu đăng ký](dang-ky.png) |

**Màn hình ngang 844 × 390.** Khi cuộn đến cuối trang, bảng chỉ còn phần tiêu đề và nút thêm lớp. Chiều cao của danh sách vẫn bằng 0 sau khi thêm lớp.

![Dàn nhạc có hai lớp nhưng danh sách bị co lại](dan-nhac-ngang.png)

**Cũng ở 844 × 390, chế độ phóng to khi ghi là điểm nên giữ.** Cả 15 phím, trạng thái, Lặp, Nghỉ, Hợp âm và Thu nhỏ đều hiện trong một màn hình. Có thể dùng cách ưu tiên không gian này làm mẫu cho bố cục dọc.

![Bàn đàn phóng to khi ghi trên màn hình ngang](dan-phong-to.png)

## 2. Bố cục đề xuất

### Máy tính

Giữ ba vùng khi đủ chỗ. Đặt thanh phát trên toàn bộ không gian làm việc. Thu hẹp phần trống giữa tên bài và nhóm phát để hiển thị nơi lưu. Dùng đúng trạng thái hiện có của tài khoản.

| Trái · Bàn đàn | Giữa · Soạn nhạc | Phải · Dàn nhạc |
|---|---|---|
| 15 phím, Màu sắc, Phóng to | Tên lớp đang soạn, Bước hiện tại, Đến | Số lớp và Thêm lớp |
| Âm sắc, tên phím, chế độ chơi, BPM | Sửa nốt khi dùng cảm ứng, Hoàn tác, +8 bước, Hiện tất cả lớp | Tên, nhạc cụ, quãng, âm lượng, M và S của từng lớp |
| Hướng dẫn ghi cạnh đàn, tùy chọn ít dùng phía dưới | Lưới nốt chiếm phần lớn chiều cao. Tách thao tác xóa khỏi nhóm thêm và hoàn tác | Đánh dấu lớp đang chọn bằng chữ và viền. Giữ ô Chơi theo chế độ chồng lớp |

- Ở 1366 × 768, phần BPM hiện bị cắt một phần nếu chưa cuộn cột trái. Ưu tiên đưa BPM lên trên đoạn liệt kê phím QWERT đã có trên mặt phím. Giữ hướng dẫn **Space** và **Shift** ngay dưới đàn.
- Ở 1024 × 768, lưới rộng khoảng 374 px. Trừ cột nhãn 68 px chỉ còn chỗ cho bốn bước đầy đủ. Khi chiều ngang dành cho lưới xuống dưới khoảng 450 px, thử đặt Dàn nhạc dưới lưới. Giữ 64 px mỗi bước, cột phím cố định và nút Mở rộng lưới.
- Tránh ép ba cột chỉ theo chiều rộng màn hình. Ở 896 × 414, sau khi các nút xuống hàng, phần lưới nhìn được chỉ cao 83 px. Cho phép cuộn trang đến trọn vùng soạn ở màn hình thấp.

### Điện thoại dọc

1. **Đầu trang** gọn với tên ứng dụng, tài khoản và đổi sáng/tối. Giữ thanh phát, Lặp và trạng thái cạnh nhau.
2. **Chơi đàn** giữ 3 × 5 phím cùng Phóng to. Đưa phần giải thích bàn phím máy tính vào nhóm tùy chọn trên thiết bị cảm ứng. Trong lúc ghi, ưu tiên Nghỉ và Hợp âm sát bàn đàn.
3. **Năm tab công cụ** nằm ngay sau phần chơi chính. Hiện tại hàng tab bắt đầu ở y = 810 px tại 390 × 844. Tổng nội dung rộng 411 px trong khung 368 px. Thử nhãn ngắn **Soạn · Thư viện · Bản nhạc · Âm thanh · Cộng đồng** và giữ tên đầy đủ ở tiêu đề từng tab. Khi chữ lớn, để xuống hai hàng hoặc có dấu hiệu cuộn rõ ràng.
4. **Lưới và Dàn nhạc** dùng một luồng cuộn dọc chính. Ưu tiên hiện đủ 15 hàng bằng cách cho lưới cao theo nội dung trên điện thoại. Giữ cuộn ngang theo trục thời gian và chế độ Sửa nốt trên cảm ứng. Tránh làm nhỏ từng ô để ép vừa màn hình.

## 3. Rà soát từng luồng

### Soạn, ghi, tập và quản lý lớp

- Bài mẫu có sẵn nốt nên nút đầu tiên hiện **Ghi tiếp**. Gợi ý dưới nút hoặc cạnh trạng thái có thể ghi “Ghi tiếp vào cuối lớp đang chọn”. Giảm độ nổi của **Soạn nhạc mới** để người dùng phân biệt bắt đầu bài khác với phát bài hiện tại.
- Dùng nhãn **Xóa nốt trong lớp** cho nút hiện ghi “Xóa lớp này” ở lưới. Nút này làm trống các bước nhưng vẫn giữ lớp. Dùng **Xóa lớp** cho nút “Xóa” trong Dàn nhạc, vốn loại bỏ cả lớp. Đặt cả hai cách xa thao tác thường dùng và giữ rõ tên lớp đang chọn.
- Ô **Bước hiện tại** đếm từng bước, còn đầu cột hiển thị 1, 2, 3 tại các bước 1, 5, 9. Thêm chú thích “Mỗi nhóm gồm 4 bước” để tránh hiểu hai số này cùng đơn vị. Giữ mũi tên, nút Đến và hành vi phát tiếp.
- Đưa giải thích **M · Tắt tiếng** và **S · Nghe riêng** gần nút. Đặt tên truy cập kèm tên lớp. Khi nhấn Enter trên M trong bài ba lớp, tiêu điểm trở về thân trang. Nên giữ tiêu điểm ở đúng nút vừa đổi trạng thái.
- Giữ phản hồi màu của phím Đô, phím đang tập và phím vừa bấm. Giữ chỉ dẫn bằng chữ về phím tiếp theo. Với nhiều lớp, thêm dấu hoặc kiểu viền khác cho nốt lớp đang sửa, nhất là khi các lớp trùng nốt.

### Bản nhạc dạng chữ, MIDI và AI

Ở 1366 × 768, mép dưới vùng nội dung tab nằm tại y ≈ 730 px còn hàng nút **Áp dụng**, **Lưu** bắt đầu tại y ≈ 754 px. Người dùng phải cuộn bên trong tab mới thấy các nút. Đặt hành động sát tiêu đề ô nhập, cho ô chữ co giãn trong phần còn lại. Giữ thứ tự đọc và thứ tự Tab khớp với bố cục mới.

| Vị trí | Câu chữ gợi ý | Ý nghĩa |
|---|---|---|
| Dưới ô chữ | “Sửa xong, bấm Áp dụng vào lưới trước khi lưu.” | Luôn đọc được, kể cả khi thông báo tạm đã biến mất |
| Nhóm lưu bài | “Lưu bản trên lưới tại máy” hoặc “Lưu bản trên lưới vào tài khoản” | Nêu rõ bản nào được lưu và lưu ở đâu |
| Khối AI | “Tạo lời nhắc cho AI” | Người dùng sao chép lời nhắc, gửi cho công cụ AI bên ngoài rồi dán kết quả |
| MIDI đã chuyển thành công | “Đưa vào ô bản nhạc” nổi bật, “Tạo lại” là nút phụ | Trình nhập đã tự tạo kết quả sau khi chọn tệp hợp lệ |

**Giới hạn của chỉnh sửa giao diện.** Đổi nhãn có thể giảm nhầm lẫn nhưng vẫn có thể mất nội dung chưa áp dụng. Tự động áp dụng khi lưu, chặn lưu hoặc thêm bước xác nhận sẽ thay đổi hành vi và cần được xem xét riêng.

**Nhập MIDI trên điện thoại.** Ở 390 px, bảng cần 620 px trong vùng 292 px. Dù đã có hướng dẫn vuốt ngang, hai trường nhạc cụ và quãng tám nằm ngoài phần nhìn ban đầu. Đề xuất trình bày mỗi lớp thành hai hàng. Hàng đầu chứa ô chọn, tên và số nốt. Hàng sau chứa nhạc cụ và quãng tám. Trên máy tính giữ bảng. Giữ chuyển toàn bài mặc định, tùy chọn đoạn, nghe thử và bước đưa vào ô chữ.

[Ảnh bảng MIDI trên điện thoại](nhap-midi.png)

### Thư viện, tài khoản và Cộng đồng

- **Thư viện** hiện đặt bài mẫu trước bài đã lưu. Khi có bài cá nhân, ưu tiên nhóm này và giữ nhãn nguồn cho bản sao. Nếu chưa lưu bài nào, thêm hướng dẫn “Vào Bản nhạc & AI để lưu bài đầu tiên”. Tách Xóa khỏi Công khai.
- **Đăng nhập và đăng ký** giữ tên đăng nhập, mật khẩu, hỗ trợ tự điền và cảnh báo tài khoản không dùng email khôi phục. Đặt quy tắc mật khẩu ngay cạnh ô mật khẩu đầu tiên. Dùng nền đặc cho cả hộp đăng ký, đăng bài và xác nhận bỏ bản nháp.
- **Cộng đồng** đặt Nghe thử và Thêm vào thư viện ở hàng đầu. Hàng sau dành cho thích, theo dõi, chi tiết và bình luận. Đưa Cập nhật và Gỡ công khai vào nhóm riêng của chủ bài. Trên điện thoại, để ô tìm kiếm chiếm hàng đầu, bộ lọc và nút Tìm cùng hàng dưới.
- **Đăng công khai** giữ ô đồng ý và chỉ đăng bản đã lưu. Có thể dùng câu ngắn “Bạn đang chia sẻ bản đã lưu. Các chỉnh sửa sau đó chỉ xuất hiện khi bạn cập nhật bài đăng”. Nêu rõ “Thêm vào thư viện sẽ tạo bản sao riêng” gần nút thêm.

### Âm thanh và tùy chỉnh

- Khối **Lưu & chia sẻ bộ âm** dễ khiến người dùng nghĩ file mẫu đi kèm bài đăng. Đổi tiêu đề thành **Mẫu âm trên thiết bị này**, đặt tên mẫu đang dùng và nút nghe thử cạnh nhau. Giữ thông tin giới hạn file cạnh vùng chọn tệp. Tách Khôi phục mặc định khỏi hai nút nghe.
- Giữ bốn bộ phối màu, tùy chỉnh màu phím và màu nền độc lập. Đặt nhãn **Sáng / Tối** cho chế độ hiển thị và **Màu nền & phím** cho bảng phối màu để phân biệt hai phạm vi. Dùng vùng xem trước hiện có để thể hiện cả viền Đô và phím đang tập.

## 4. Hướng hình ảnh

Giữ nền trời chuyển sắc và điểm nhấn tím lavender. Giới hạn hiệu ứng kính ở khung ngoài và thanh điều khiển khi phía sau ít chữ. Dùng nền ổn định cho nội dung cần đọc lâu như lưới, ô chữ, thẻ lớp và biểu mẫu. Khi thanh phát ghim trên nội dung, tăng độ đặc để chữ phía sau không xen vào tên bài.

| Thành phần | Đề xuất thử nghiệm |
|---|---|
| Màu | Giữ tím chính hiện có `#7056C8` khi sáng và `#C4ACFF` khi tối. Thử nền hộp thoại `#FAF9FF` / `#191A31` với chữ phụ `#57546C` / `#B7B9D2`. Kiểm tra từng tổ hợp trên nền kết xuất thực tế. |
| Kiểu chữ | Giữ họ chữ hỗ trợ tiếng Việt đang khai báo. Dùng 18–20 px cho tiêu đề khu vực, 14–16 px cho nội dung, 12–13 px cho chú thích. Ô nhập trên điện thoại ưu tiên 16 px. Dùng chữ số có chiều rộng đều cho BPM và bước chạy. |
| Khoảng cách | 8 px giữa điều khiển liên quan, 12–16 px trong thẻ và 20–24 px giữa nhóm. Giảm các lớp bóng lồng nhau. Dành viền đậm cho phần đang chọn hoặc có tiêu điểm. |
| Nút và biểu tượng | Giữ một thao tác nổi bật trong mỗi nhóm. Dùng cùng một bộ biểu tượng nét cho phát, ghi, màu, phóng to và đóng. Giữ chữ cho thao tác dễ nhầm. |
| Cảm ứng | Mũi tên bước đang khoảng 25 × 27 px, Sửa nốt cao 27 px. Ưu tiên vùng chạm khoảng 44 × 44 px cho các nút thường dùng trên điện thoại. Đây là mục tiêu thiết kế, không áp đồng loạt cho từng ô nhạc. |
| Chuyển động | Giữ phản hồi bấm phím tức thì, chế độ giảm chuyển động và hiệu ứng có ý nghĩa khi ghi hoặc tập. Hạn chế phát sáng ở nút phụ. |

### Khả năng tiếp cận

Trang đã có nhãn cho nhiều nút, điều hướng tab bằng phím, hộp thoại gốc của trình duyệt và chế độ giảm chuyển động. Cần giữ các điểm này khi đổi bố cục. Các ô nốt trên lưới hiện là phần tử không nhận tiêu điểm, trong khi đầu cột và nhãn phím có thể nhận tiêu điểm. Nếu mở rộng phạm vi tương tác sau này, nên thiết kế cách sửa từng ô bằng bàn phím với một điểm vào lưới, tránh tạo hàng nghìn điểm dừng Tab. Phần này cần chốt riêng vì bổ sung cách thao tác.

## 5. Thứ tự thực hiện và tiêu chí kiểm tra lại

| Đợt | Phạm vi | Điều kiện đạt đề xuất |
|---|---|---|
| 1 | Lưu bài, thanh phát, danh sách lớp, hộp thoại | Người thử phân biệt được Áp dụng và Lưu. Ở 375 × 667, Đến có tiêu điểm và bấm được. Ở 844 × 390, chọn được lớp vừa thêm. Chữ hướng dẫn đủ tương phản ở cả hai chế độ. |
| 2 | Lưới, tab, nhập MIDI, Dàn nhạc | Ở 390 × 844, nhìn thấy nốt khi vào lưới bài mẫu. Tìm được cả năm tab, chỉnh được nhạc cụ và quãng mà không cần kéo ngang bảng MIDI. Thao tác M/S giữ đúng tiêu điểm. |
| 3 | Màu, chữ, biểu tượng, thư viện, âm thanh, cộng đồng | Kiểm tra sáng/tối, bốn bộ màu, nền tùy chỉnh, bài nhiều lớp, tên dài, trạng thái rỗng và thông báo lỗi. Phân biệt rõ lưu tại máy, lưu tài khoản và đăng công khai. |

Sau khi có thay đổi giao diện, kiểm tra lại ghi tiếp, Nghỉ/Hợp âm, phát tiếp, tập theo đèn, phóng to và thu nhỏ, nhập MIDI toàn bài và quyền riêng tư của bản sao. Đây là tiêu chí cho lần triển khai sau.

### Phạm vi và cách đo

- Đọc [HTML](../../index.html), [CSS](../../assets/css/styles.css), [luồng soạn và lưu](../../assets/js/app.js), [nhập MIDI](../../assets/js/midi-import.js). Đối chiếu hướng dẫn UI/UX Pro Max với đặc thù công cụ chơi và soạn nhạc.
- Dùng Chromium qua Playwright, máy chủ cục bộ và SQLite tạm. Đo các vùng hiển thị từ 320 đến 1920 px, gồm điện thoại dọc/ngang và máy tính bảng. Kiểm tra cả năm tab ở 390 × 844 và 1440 × 900. Các kích thước khác dùng cho những tình huống cụ thể. Dùng chế độ giảm chuyển động để đo bố cục ổn định.
- Tỷ lệ tương phản ước tính từ màu chữ CSS và một điểm nền gần đầu dòng hướng dẫn tên đăng nhập trên ảnh chụp. Tỷ lệ có thể thay đổi theo vị trí và bộ màu. Chưa đánh giá toàn bộ tiêu chuẩn tiếp cận, trình đọc màn hình, độ trễ âm thanh hoặc hiệu năng thiết bị thật.
- Kết quả phản ánh môi trường mô phỏng. Chưa thử trên thiết bị thật, Safari, Firefox, bản production hoặc với người dùng thực tế.
