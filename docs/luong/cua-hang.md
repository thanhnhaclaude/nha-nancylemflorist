# Sổ luồng Cửa hàng & giao diện

## Trạng thái hiện tại
- 22 sản phẩm, 6 bộ sưu tập trong `catalog.ts`. 33 ảnh `public/images/` đều rộng 1600px; site phát AVIF/WebP qua `next/image`.
- Trang chính sách cho xác minh quảng cáo (6b96d69). Mobile nhanh, accessibility 100 (245d055).
- Pháp nhân: Florencia Global LLC (Filing ID 2026-002110968, EIN 98-1983050). Thương hiệu NancyLem Florist giữ nguyên.
- Rà soát 2026-12-02: không có component hay thư viện thừa; mọi ảnh trong `catalog.ts` đều tồn tại.

## Quyết định đã chốt
- Chủ shop yêu cầu công khai EIN, chủ sở hữu duy nhất và đại lý đăng ký trên trang About (2026-11-02).
- Nat Smith là người nộp hồ sơ của đại lý đăng ký, không còn ghi là người liên hệ. Dòng Attn ở trang Contact dùng tên chủ sở hữu.

## Việc cần làm tiếp
- Chủ shop đổi tên pháp nhân và EIN ở Stripe, Google Merchant/Ads và các tài khoản ngoài site.
- [từ rà soát 02/12] Số viết cứng sẽ lệch khi đổi giá: `Header.tsx:14` ("$150"), `faq.ts:38` ("$15.99", "$150"). Dùng `DELIVERY_FEE`, `FREE_DELIVERY_OVER` của `catalog.ts`.
- [từ rà soát 02/12] `catalog.ts` `quote()`: 3 trường `subtotal`, `delivery`, `total` không ai dùng. Xoá.
- [từ rà soát 02/12] 7 file `public/` không được mã tham chiếu (1,1 MB): `brand/nancylem-logo-landscape-dark.png`, `brand/nancylem-logo-landscape-light.png`, `brand/nancylem-logo-square-dark.png`, `images/golden-poppies.jpg`, `images/pink-tulip.jpg`, `images/single-red-rose.jpg`, `images/white-vase-interior.jpg`. Hỏi chủ shop có dùng link từ ngoài site không rồi mới xoá.

## Nhật ký
- 2026-12-02 — Phân lại luồng: tách Đơn hàng & thanh toán, Vận hành & bảo mật; ghi việc từ rà soát toàn dự án — (commit này)
- 2026-11-02 — Thêm dòng "owned and operated by" kèm địa chỉ ở Footer, Contact, Terms cho xác minh Stripe — 1a707fa
- 2026-11-02 — Đổi thông tin doanh nghiệp sang Florencia Global LLC; bản cũ ở tag backup/truoc-florencia-global-2026-11-02 — 5d63c4f
- 2026-10-30 — Tạo sổ luồng từ CLAUDE.md và lịch sử commit — 00fdf06
