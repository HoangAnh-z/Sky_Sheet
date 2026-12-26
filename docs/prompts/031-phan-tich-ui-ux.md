# 031 — Phân tích giao diện Phòng Nhạc Sky

- Ngày ghi: 2026-12-26 (`Asia/Saigon`).
- Trạng thái: Đã trả lời.
- Nguồn: Yêu cầu trong phiên hiện tại, kèm skill `ui-ux-pro-max`.
- Liên quan: [029](029-buoc-hien-tai-va-phat-tiep.md), [030](030-trang-thai-va-cong-tac-lap.md).

## 1. Prompt gốc

> Phân tích toàn bộ giao diện dự án hiện tại,
> đề xuất cải thiện UI/UX chuyên nghiệp, hiện đại,
> giữ nguyên logic và chức năng. Chưa sửa code.

## 2. Bối cảnh và kết quả mong muốn

- Đánh giá mã tại máy trên `upgrade3`. Git cho thấy thay đổi 029–030 đã nằm trong commit `92b6971`, dù nhật ký trước ghi tình trạng chưa commit ở thời điểm bàn giao.
- Đề xuất có thứ tự ưu tiên và bằng chứng thực tế. Chỉ cập nhật tài liệu theo AGENTS.md.

## 3. Thực hiện và quyết định

- Đọc HTML, CSS và JavaScript, đối chiếu hướng dẫn về khả năng tiếp cận, thao tác chạm và phân cấp thị giác. Kiểm tra bằng Chromium với SQLite tạm riêng.
- Giữ phong cách Sky, hai chế độ sáng/tối, bộ màu, phím 3 × 5 và các luồng nghiệp vụ.
- Lưu [báo cáo và ảnh minh chứng](../ui-031/README.md) trong `docs/ui-031/`. Cập nhật mục lục prompt và tiến độ. Không sửa mã ứng dụng.

## 4. Kiểm tra và bằng chứng

| Lệnh / thao tác | Kết quả | Nguồn / giới hạn |
|---|---|---|
| `git status --short`, `git show --stat -1` và đọc mã | Trước khi làm chỉ có `.agents/` chưa theo dõi. Xác nhận 029–030 đã có trong HEAD. | Bản tại máy trong phiên này |
| Playwright với Chromium, năm tab, chế độ phóng to, ghi, tập, nhiều lớp, MIDI, đăng ký, đăng thử và xem chi tiết | Kiểm tra bố cục từ 320 đến 1920 px. Ở 844 × 390 danh sách lớp cao 0 px. Ở 375 × 667 thanh phát che nút Đến khi Shift + Tab. | Phiên này, máy chủ và SQLite tạm, thiết bị mô phỏng |
| Sửa ô chữ, lưu ngay ở chế độ khách, mở lại | Bản cũ được lưu. Đề xuất làm rõ Áp dụng và Lưu. | Tái hiện tại máy, chưa sửa hành vi |
| So màu chữ và điểm nền trên hộp đăng ký | Ước tính hướng dẫn tên đăng nhập 2,97:1 ở chế độ sáng và 7,03:1 ở chế độ tối. | 390 × 844, màu mặc định. Không phải đánh giá toàn bộ khả năng tiếp cận |

## 5. Kết quả và bàn giao

- [Báo cáo 031](../ui-031/README.md) có đề xuất cho từng khu vực, mức ưu tiên và tiêu chí kiểm tra lại. Đã cập nhật `docs/STATUS.md` và mục lục.
- Chưa thay đổi giao diện, logic hoặc chức năng. Không chạy lại bộ test ứng dụng hay build vì chỉ thay đổi tài liệu. Không commit, push, deploy hoặc thử trên production.
- Khi có yêu cầu triển khai, ưu tiên xử lý các vùng bị che khuất và phân biệt rõ bản đang soạn với văn bản chưa áp dụng.
