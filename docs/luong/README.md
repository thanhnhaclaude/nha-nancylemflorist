# Luồng làm việc – nancylemflorist.com

| Luồng | Lệnh mở | Phụ trách | Liên quan |
|---|---|---|---|
| Cửa hàng & giao diện | `/cua-hang` | `src/lib/` (site.ts, catalog.ts, faq.ts), `src/components/`, `src/app/` (trừ phần của luồng Đơn hàng), `public/`, `next.config.ts` | `don-hang`, `seo` |
| Đơn hàng & thanh toán | `/don-hang` | `src/app/(site)/checkout/`, `src/app/(site)/order/`, `src/app/api/`, `src/app/admin/`, `src/lib/` (schemas.ts, store.ts, payments.ts, mailer.ts, auth.ts, rate-limit.ts); Stripe, SMTP, dữ liệu đơn trong `DATA_DIR` | `cua-hang`, `van-hanh` |
| Vận hành & bảo mật | `/van-hanh` | `.github/`, `package.json`, `package-lock.json`, `tsconfig.json`, `.env.example`, `deploy/`, `README.md`, `HUONG-DAN-DEPLOY-HOSTINGER.md`, file test `*.test.ts`; hPanel Hostinger (phiên bản Node, biến môi trường, deploy), Dependabot, CI | `don-hang`, `cua-hang` |
| SEO & số liệu | `/seo` | Phân tích Search Console, GA4, từ khóa; đọc vị trí theo TỪNG trang. Chỉ đề xuất, việc sửa ghi sang sổ luồng phụ trách. | `cua-hang` |

Luồng không tự nhớ nhau; chúng nối với nhau qua sổ `docs/luong/<luồng>.md`. Nếu sổ và CLAUDE.md mâu thuẫn, CLAUDE.md là đúng.

- Tiền khách trả được tính từ `catalog.ts`. Đổi giá, cỡ, phụ kiện hay phí giao ở luồng Cửa hàng thì ghi 1 dòng sang sổ `don-hang`.
- Repo này công khai trên GitHub. Lỗ hổng chưa sửa và mọi thứ liên quan mật khẩu, khoá chỉ ghi ở `deploy/viec-rieng.md` (không lên GitHub), không ghi vào sổ.
