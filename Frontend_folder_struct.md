# React Frontend Architecture – Data Quality Driven Auction Platform

## Routing Strategy
- Public routes for landing
- Auth routes for login/register
- User routes for application features
- Admin routes for data quality monitoring

---

## Folder Structure

src/
├── routes/
│   ├── PublicRoutes.tsx
│   ├── AuthRoutes.tsx
│   ├── UserRoutes.tsx
│   └── AdminRoutes.tsx
│
├── layouts/
│   ├── PublicLayout.tsx
│   ├── AuthLayout.tsx
│   ├── UserLayout.tsx
│   └── AdminLayout.tsx
│
├── pages/
│   ├── public/
│   │   └── LandingPage.tsx
│   ├── auth/
│   │   ├── LoginPage.tsx
│   │   └── RegisterPage.tsx
│   ├── user/
│   │   ├── DashboardPage.tsx
│   │   ├── ProfilePage.tsx
│   │   ├── UpdateProfilePage.tsx
│   │   └── KYCPage.tsx
│   ├── auction/
│   │   ├── AuctionListPage.tsx
│   │   ├── AuctionDetailPage.tsx
│   │   ├── CreateAuctionPage.tsx
│   │   ├── MyAuctionsPage.tsx
│   │   └── MyBidsPage.tsx
│   └── admin/
│       ├── DataQualityDashboardPage.tsx
│       └── ValidationErrorsPage.tsx
│
├── components/
│   ├── common/
│   │   ├── Navbar.tsx
│   │   ├── Sidebar.tsx
│   │   ├── Loader.tsx
│   │   └── ErrorBanner.tsx
│   ├── auction/
│   │   ├── AuctionCard.tsx
│   │   └── BidForm.tsx
│   └── data-quality/
│       ├── DQMetricCard.tsx
│       └── ErrorTable.tsx
│
├── services/
│   ├── api.ts
│   ├── auth.service.ts
│   ├── auction.service.ts
│   ├── bid.service.ts
│   └── dq.service.ts
│
├── hooks/
│   ├── useAuth.ts
│   ├── useUser.ts
│   └── useAuction.ts
│
├── utils/
│   ├── validators.ts
│   └── constants.ts
