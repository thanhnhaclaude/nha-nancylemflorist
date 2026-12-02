---
description: Mở luồng Đơn hàng & thanh toán của nancylemflorist.com
---
Bạn đang ở luồng **Đơn hàng & thanh toán**. Phụ trách: `src/app/(site)/checkout/`, `src/app/(site)/order/`, `src/app/api/`, `src/app/admin/`, `src/lib/` (schemas.ts, store.ts, payments.ts, mailer.ts, auth.ts, rate-limit.ts); Stripe, SMTP, dữ liệu đơn trong `DATA_DIR`.

1. `git pull --ff-only` trên nhánh `main`. Lỗi thì báo chủ shop, không tự merge.
2. Đọc `docs/luong/don-hang.md` và `deploy/viec-rieng.md` (file riêng, không lên GitHub; không có thì bỏ qua).
3. Đọc mục "Quyết định đã chốt" và "Việc cần làm tiếp" của: `docs/luong/cua-hang.md`, `docs/luong/van-hanh.md`.
4. Chạy `git log --oneline -15` để xem việc gần đây.
5. Tóm tắt 3–5 dòng: luồng đang ở đâu, việc tiếp theo.
6. Việc được giao: $ARGUMENTS. Có việc thì làm luôn; trống thì hỏi chủ shop.

Chỉ sửa file trong phạm vi luồng này. Repo công khai: không ghi lỗ hổng chưa sửa vào sổ hay commit message. Xong việc làm theo mục "Ship" trong CLAUDE.md.
