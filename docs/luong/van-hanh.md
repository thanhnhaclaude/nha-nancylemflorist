# Sổ luồng Vận hành & bảo mật

## Trạng thái hiện tại
- Hostinger Node.js App, gói Cloud Startup. Auto-deploy đang bật: mỗi lần `main` đổi là build và lên site thật, khoảng 1,5 phút. Kiểm tra sau deploy: `/api/health`.
- Hostinger chạy Node 20.x; CI chạy Node 22. Next.js 16.4.6, `npm audit` 0 lỗ hổng (2026-12-02).
- Dependabot chạy mỗi thứ Hai 06:00 giờ Denver (đổi từ hằng ngày 2026-12-03), tự merge bản patch/minor khi typecheck, build, audit đạt (0d15d2c). Chưa có test nào.
- Dung lượng phải giữ khoảng 25 MB: `.git` 12,6 MB và `public/images` 12,4 MB. `node_modules`, `.next` xoá được, tạo lại bằng `npm ci` và `npm run build`.
- Đo 2026-12-02: gộp lịch sử git tiết kiệm dưới 1 MB; nén lại ảnh làm `.git` to thêm. Chưa làm cả hai.
- Tag `backup/truoc-florencia-global-2026-11-02` chỉ có ở máy chủ shop, chưa push.
- Việc nhạy cảm nằm ở `deploy/viec-rieng.md` (không lên GitHub).

## Quyết định đã chốt
- (chưa có)

## Việc cần làm tiếp
Số trong ngoặc là số mục trong báo cáo rà soát 2026-12-02.
- (6) Chủ shop: đổi phiên bản Node trên hPanel từ 20.x (hết hỗ trợ 30/04/2026) sang 22.x. Sau đó sửa `engines` trong `package.json`.
- Chủ shop: kiểm tra GitHub → Settings → Advanced Security đã bật "Dependabot security updates", để bản vá bảo mật không phải chờ tới thứ Hai.
- (8) Thêm test cho `priceCart` trong `src/lib/catalog.ts`: giá theo cỡ, phụ kiện, phí giao 15,99, miễn phí từ 150. Chạy trong CI.
- [từ seo] (đề xuất 30/10) Thêm workflow `site-health.yml`.

## Nhật ký
- 2026-12-03 — Dependabot npm chạy hằng tuần thay vì hằng ngày; nâng nodemailer 10.6.1 lên 10.6.3 theo cảnh báo của trình quét Hostinger — (commit này)
- 2026-12-02 — Tạo sổ luồng khi phân lại luồng; ghi việc từ rà soát toàn dự án; sửa hướng dẫn deploy vì auto-deploy đã bật — (commit này)
