# Sổ luồng Đơn hàng & thanh toán

## Trạng thái hiện tại
- Giỏ hàng lưu ở trình duyệt. `/api/checkout` tính lại giá ở server bằng `priceCart`, lưu đơn rồi mở Stripe Checkout (6b96d69). Không có khoá Stripe thì chạy chế độ "order request".
- Webhook Stripe đánh dấu paid, cancelled, refunded. Trang `/order/success` cũng đánh dấu paid; gọi hai lần vẫn chỉ gửi email một lần.
- Đơn và tin nhắn lưu JSON ở `~/nancylemflorist-data` trên Hostinger (493a063). Ghi tuần tự chỉ đúng trong MỘT tiến trình Node.
- `/admin`: tìm, lọc, đổi trạng thái, ghi chú nội bộ. Phiên đăng nhập 12 giờ.
- Việc nhạy cảm của luồng này nằm ở `deploy/viec-rieng.md` (không lên GitHub). Đọc file đó trước khi làm.

## Quyết định đã chốt
- (chưa có)

## Việc cần làm tiếp
Số trong ngoặc là số mục trong báo cáo rà soát 2026-12-02.
- (3) `payments.ts:38-41` ghi `emailedAt` cả khi gửi email lỗi, vì `send()` trong `mailer.ts` nuốt lỗi; `/admin` không hiện trường này. Chỉ ghi khi email shop gửi được, và cho admin cảnh báo đơn paid thiếu `emailedAt`.
- (4) `mailer.ts:15-20` không đặt timeout SMTP, trong khi `/order/success` và webhook chờ gửi email xong. Thêm `connectionTimeout`, `greetingTimeout`, `socketTimeout`.
- (5) `schemas.ts:15-17` nhận ngày giao "hôm nay" suốt 24 giờ dù site ghi hạn 1 PM. Sau 1 PM Pacific thì ngày sớm nhất là ngày mai.
- (10) `store.ts:101-106` mã đơn chỉ có 4 ký tự hex mỗi ngày, có thể trùng. Kiểm tra trùng trong `insert`.
- (11) `schemas.ts`: 3 type export không dùng (`CartItemInput`, `CheckoutInput`, `InquiryInput`). Xoá.
- (12) `CheckoutForm.tsx:109` viết cứng "1 PM". Dùng `site.sameDayCutoff`.

## Nhật ký
- 2026-12-02 — Tạo sổ luồng khi phân lại luồng; ghi việc từ rà soát toàn dự án — (commit này)
