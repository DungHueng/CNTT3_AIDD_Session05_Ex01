# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
| --- | --- | --- | --- |
| 1 | `Đọc kỹ file docs/design-decisions.md trong thư mục ex01/app. Dựa trên các quyết định thiết kế và yêu cầu được mô tả trong file, hãy hoàn thiện bài tập hiện tại. Kiểm tra các file liên quan và triển khai những thay đổi cần thiết để đáp ứng đúng yêu cầu.`  | Cập nhật `src/MyBookings.jsx` (thẻ, định dạng ngày/giờ, xác nhận hủy trên thẻ, trạng thái trống), bỏ `.booking-table` và `.btn-cancel` trong `src/styles.css`, đồng thời sửa thêm `src/BookingForm.jsx`. | Xem lại code trong `src/BookingForm.jsx` và `src/styles.css`, thấy agent đã sửa thêm phần khung code của `src/BookingForm.jsx`. |
| 2 | `Hãy rà soát lại các thay đổi vừa thực hiện. Chỉ được chỉnh sửa nội dung code theo yêu cầu thiết kế, tuyệt đối giữ nguyên cấu trúc, khung code và logic sẵn có của các component không thuộc phạm vi cần thay đổi. Khôi phục src/BookingForm.jsx về trạng thái ban đầu nếu đã bị chỉnh sửa ngoài yêu cầu. Sau khi hoàn thành, kiểm tra lại các file liên quan và chạy npm run build để xác nhận dự án không phát sinh lỗi.` | Khôi phục `src/BookingForm.jsx` về nguyên trạng ban đầu; giữ thay đổi ở `src/MyBookings.jsx` và `src/styles.css`, chạy `npm run build` thành công. | Đối chiếu lại mã nguồn `src/BookingForm.jsx`, `src/MyBookings.jsx`, `src/styles.css` và kiểm tra build (`npm run build`). *(Bổ sung kết quả tự kiểm tra trên `http://localhost:5190` nếu bạn đã chạy thử trên trình duyệt.)* |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Ở lần 1, agent tự ý sửa thêm cấu trúc `src/BookingForm.jsx` (thêm state `isError`, header `Content-Type`, `type="submit"`, điều kiện hiển thị thông báo) dù ngoài phạm vi yêu cầu trong `docs/design-decisions.md`.
- Phát hiện bằng cách nào: Đọc lại `src/BookingForm.jsx` và `src/styles.css` sau khi agent trả kết quả lần 1.
- Đã xử lý và kiểm lại ra sao: Yêu cầu lại `"chỉ thay đổi nội dung, khung code vẫn giữ nguyên"`. Agent đã hoàn tác `src/BookingForm.jsx` về nguyên bản (34 dòng) và chạy `npm run build` thành công. *(Bổ sung thêm kết quả bạn tự kiểm tra thực tế các thẻ, ngày giờ, nút "Chắc chắn hủy" và trạng thái trống trên trình duyệt.)*

Không thấy chỗ lệch thì ghi rõ đã kiểm những gì và thấy gì.