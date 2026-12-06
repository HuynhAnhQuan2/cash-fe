1. Công nghệ nên dùng
Khuyến nghị chính: React + TypeScript + Vite


Thành phầnChọnLý doUI frameworkReact 18 + TypeScriptPhổ biến, dễ tuyển dev, khớp backend TSBuildViteNhanh, cấu hình nhẹ, đủ cho SPA + landingRoutingReact RouterAuth guard, dashboard routesData / APITanStack Query (React Query) + fetch hoặc axiosCache, loading, retry gọi RESTFormReact Hook Form + ZodKhớp validation backendStyleTailwind CSSLàm dashboard + landing nhanh, mobile-firstUI kit (tuỳ chọn)shadcn/ui hoặc RadixButton, dialog, table, toast — đỡ tự viếtState clientReact Query + ít global (Zustand nếu cần)Không cần ReduxAuth tokenMemory + httpOnly cookie hoặc access memory + refresh an toànTránh nhét access token lung tung vào localStorage nếu có thể; MVP có thể access + refresh trong storage có rủi ro XSS — document rõ
Khi nào dùng Next.js thay Vite SPA?
Dùng Next.js (App Router) nếu bạn rất cần SEO landing (Google ra “đổi link Shopee”, blog).

Dashboard vẫn coi như vùng app/(dashboard) client-side.
MVP: Vite SPA + landing trong cùng app đủ. SEO sâu để sau (Next hoặc blog riêng).
Không khuyến nghị lúc này

Angular (nặng so với team nhỏ)
Vue cũng ổn nhưng React dễ đồng bộ TS/fullstack hơn nếu team đã quen React
Mobile native trước khi web ổn

2. Hướng thiết kế UI/UX
Sản phẩm có tiền → ưu tiên tin cậy, rõ số, ít rối.

Nguyên tắcÁp dụngMobile-firstUser VN hay dùng điện thoại; form tạo link, số dư, rút tiền phải dùng một tayTin cậySố dư, hoa hồng, trạng thái rút rõ; màu trạng thái nhất quánÍt bướcĐăng nhập → dán link Shopee → copy link affiliateTrạng thái hệ thốngChưa cấu hình Shopee → banner “Hệ thống affiliate đang bảo trì/cấu hình”, không để user bấm tạo link rồi lỗi khó hiểuThương hiệuMàu riêng (có thể accent cam gần Shopee nhưng không copy logo/thương hiệu Shopee)
Màn hình tối thiểu (MVP FE)

Landing — giới thiệu, CTA đăng ký/đăng nhập, (tuỳ) stats public
Auth — login, register, quên mật khẩu, Google (nếu bật)
Dashboard home — số dư, tóm tắt click/hoa hồng, nút tạo link
Tạo / danh sách link — paste URL, copy short/tracking, stats từng link
Hoa hồng / đơn — bảng conversion, filter status
Rút tiền — form (số tiền, bank), lịch sử PENDING/APPROVED/REJECTED/PAID
Check-in — nút điểm danh + lịch sử ngắn
Referral — mã + link mời
Tài khoản — profile, bank info, đổi mật khẩu
Admin (role ADMIN) — danh sách rút tiền, duyệt/từ chối

3. Cấu trúc thư mục Frontend đề xuất
Văn bảnfrontend/
├── public/
├── src/
│   ├── app/                    # hoặc main.tsx + App.tsx
│   │   ├── main.tsx
│   │   ├── App.tsx             # providers: Query, Router, Auth
│   │   └── router.tsx
│   │
│   ├── api/                    # gọi backend, không chứa UI
│   │   ├── client.ts           # base URL, interceptor token, error envelope
│   │   ├── auth.api.ts
│   │   ├── links.api.ts
│   │   ├── commissions.api.ts
│   │   ├── withdrawals.api.ts
│   │   ├── users.api.ts
│   │   ├── checkin.api.ts
│   │   └── admin.api.ts
│   │
│   ├── features/               # theo nghiệp vụ (khuyến nghị)
│   │   ├── auth/
│   │   │   ├── pages/          # LoginPage, RegisterPage
│   │   │   ├── components/
│   │   │   └── hooks/
│   │   ├── links/
│   │   ├── commissions/
│   │   ├── withdrawals/
│   │   ├── checkin/
│   │   ├── referral/
│   │   ├── account/
│   │   ├── admin/
│   │   └── dashboard/
│   │
│   ├── components/             # UI dùng chung
│   │   ├── ui/                 # Button, Input, Card, Table...
│   │   ├── layout/             # AppShell, Sidebar, Header
│   │   └── feedback/           # Spinner, Empty, ErrorBanner
│   │
│   ├── lib/                    # utils, format money VND, date
│   ├── hooks/                  # useAuth, useMediaQuery
│   ├── stores/                 # auth store (nếu cần)
│   ├── types/                  # DTO khớp API backend
│   └── styles/
│
├── .env.example                # VITE_API_BASE_URL=http://localhost:3000/api
├── package.json
└── vite.config.ts
Vì sao features/ + api/:

Khớp module backend (auth, links, commissions…), dev FE/BE nói cùng ngôn ngữ, tránh một file services.ts khổng lồ.

4. Liên kết với Backend
Văn bảnVITE_API_BASE_URL=https://api.yourdomain.com/api


Việc FE phải thống nhất với BEEnvelope: { success, message, data } (đúng format backend đang dùng)401 → refresh token hoặc logout403 admin503 / message Shopee chưa config → UI bannerTiền: number, format vi-VN (₫)Phân trang: page, limit như API
Auth flow FE

Login → lưu access (và refresh theo cách team chốt)
Router guard: route private cần login
Route /admin/* thêm check role === 'ADMIN'
Tạo link chỉ nằm trong vùng đã login

5. Thứ tự làm Frontend

PhaseViệcPhụ thuộcF0Scaffold Vite+React+TS+Tailwind, api/client, layout, auth pagesBackend auth ổnF1Dashboard + Links (tạo, list, copy)P0 backend: login-only + lỗi ShopeeF2Commissions + số dư + balance historyAPI commissions/usersF3Withdrawals + bank infoRút tiền PENDING + admin sauF4Check-in + referral + accountF5Admin duyệt rútRole ADMINF6Landing + polish mobile + empty/error states
Không chờ Shopee key: FE vẫn làm full; môi trường dev hiện banner khi API trả “chưa cấu hình”.

6. Tóm tắt quyết định (PM)
Hạng mụcChọnStackReact + TypeScript + Vite + Tailwind + React Query + RHF/ZodKiểu appSPA; landing trong cùng app; Next chỉ khi sau này cần SEO mạnhCấu trúcapi/ + features/ theo domain backendDesignMobile-first, rõ tiền, trạng thái rút/hoa hồng dễ đọcAdminWeb cùng app, route riêng + ẩn menu nếu không phải ADMIN