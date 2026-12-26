# 032 — Làm mới Phòng Nhạc Sky và đẩy lên GitHub

- Ngày ghi: 2026-12-26 (`Asia/Saigon`).
- Trạng thái: Đã hoàn thành.
- Nguồn: Phiên hiện tại, kèm skill `ui-ux-pro-max`.
- Liên quan: [Báo cáo 031](../ui-031/README.md).

## 1. Prompt gốc

> ok sử dụng [$ui-ux-pro-max](<D:\ky 7 ptit\OPTION\Sky_Sheet\\.agents\skills\ui-ux-pro-max\SKILL.md>) đi làm mới full giao diện cũng được, thực hiện tất cả đề xuất trên đi rồi đẩy lên github để deploy

## 2. Bối cảnh và kết quả mong muốn

- Áp dụng đề xuất 031 cho giao diện và các luồng thao tác, kiểm tra trên thiết bị mô phỏng, đẩy GitHub để Vercel triển khai.
- Giữ HTML/CSS/JS, nghiệp vụ nhạc, dữ liệu và quyền riêng tư.

## 3. Thực hiện và quyết định

- Tạo nhánh `upgrade4` từ `origin/main` tại `9a68e89`. Nội dung trùng với `upgrade3`. Giữ báo cáo 031 và loại thư mục kỹ năng cục bộ khỏi commit.
- Làm mới năm tab, thanh phát, bàn đàn, bảng màu và hộp thoại. Dùng biểu tượng SVG ở các thao tác chính, nền đặc ở vùng đọc và bố cục thích ứng. Máy chủ dev nhận đúng MIME của SVG.
- Đổi cách trình bày bảng MIDI trên màn hẹp, giữ nguyên bộ chuyển đổi. Bổ sung sửa nốt bằng bàn phím, giữ tiêu điểm M/S, làm rõ xóa nốt và xóa lớp.
- Chặn lưu khi bản chữ chưa áp dụng để giữ nội dung vừa nhập. Không tự áp dụng, đăng công khai hoặc thay đổi cơ sở dữ liệu.
- Cập nhật README, kiểm thử hồi quy, nhật ký và tiến độ. Mã thay đổi ở `index.html`, `assets/css/styles.css`, `assets/js/app.js`, `assets/js/community.js`, `assets/sky.svg` và `scripts/dev.cjs`.

## 4. Kiểm tra và bằng chứng

| Thao tác | Kết quả trong phiên | Giới hạn |
|---|---|---|
| Chromium qua Playwright với SQLite tạm | Xem bố cục 320–1920 px, sáng/tối, nhiều lớp, MIDI, đăng ký và cộng đồng. Ở 390 px cả năm tab vừa hàng, bảng MIDI không cần cuộn ngang. Ở 844 × 390 danh sách lớp cao 180 px với một lớp. | Thiết bị mô phỏng |
| So màu chữ phụ với nền đặc hộp đăng ký | Tỷ lệ sáng 6,94:1 và tối 8,82:1. | Kiểm tra một cặp màu, chưa đánh giá toàn bộ trang theo WCAG |
| Ghi phóng to 568 × 320 | Đủ 15 phím và hai nút cảm ứng Nghỉ, Hợp âm cao 44 px. | Chromium |
| `npm test` | Qua 122 kiểm tra, gồm 15 kiểm tra giao diện. Đã bổ sung ca bản nháp và tiêu điểm M/S. | SQLite tạm và các môi trường giả lập theo bộ test |
| `npm run build` | Đã tạo `public/index.html` và `public/assets/`. | Chỉ kiểm tra build tại máy |
| `npm run test:e2e` | Qua Chromium 1440 × 1000, 390 × 844 và 844 × 390. Thêm kiểm tra tiêu điểm ở 375 × 667, chỉnh lưới bằng bàn phím và bảng MIDI. | Không dùng tài khoản hoặc DB production |
| GitHub và Vercel | `git ls-remote` xác nhận commit giao diện `0b9bc56` trên `main` và `upgrade4`. GitHub báo Vercel đã triển khai thành công. | Đối chiếu sau khi đẩy mã |
| [Domain production](https://musicsheet-azure.vercel.app/) | HTML, CSS, SVG và hai file JS thay đổi khớp bản tại máy sau khi cập nhật. API phiên và danh sách công khai trả 200. Chromium thấy đủ 15 phím, 5 tab, mở được Bản nhạc và không có lỗi JS ở 1366 × 768, 390 × 844, 844 × 390. | Chỉ đọc, không ghi dữ liệu hay đăng nhập trên production |

## 5. Kết quả và bàn giao

- Hoàn thành mã, kiểm thử, đẩy GitHub và xác minh Vercel. Đã cập nhật mục lục và tiến độ.
- Giới hạn còn lại là chưa thử trên điện thoại vật lý hoặc Safari. Các luồng có ghi dữ liệu được kiểm thử ở máy với DB riêng.
