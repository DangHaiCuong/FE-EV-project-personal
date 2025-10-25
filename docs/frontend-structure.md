# Frontend Structure Overview

## Aliases
- `@/` resolves to `frontend/src`. Use this alias for shared services, types, and components.

## Directory Layout (key folders)
```
src/
|- api/
|- auth/
|- components/
|  |- guards/
|  |  |- GuestOnlyGuard.tsx
|  |  |- RoleGuard.tsx
|  |  |- RoleHomeRedirect.tsx
|  |- layouts/
|  |  |- AdminLayout.tsx
|  |  |- AppLayout.tsx
|  |  |- CustomerLayout.tsx
|  |  |- DashboardLayout.tsx
|  |  |- RoleAwareLayout.tsx
|  |- widgets/
|     |- TopbarWalletBalance.tsx
|- mocks/
|  |- localStorageSeed.ts
|  |- mockUsers.ts
|- pages/
|  |- admin/
|  |- auth/
|  |- consumer/
|  |- moderator/
|  |- provider/
|- styles/
```

## Page Renames (old -> new)
| Old file | New path |
| --- | --- |
| pages/Home.tsx | pages/consumer/HomePage.tsx |
| pages/Catalog.tsx | pages/consumer/CatalogPage.tsx |
| pages/DatasetDetail.tsx | pages/consumer/DatasetDetailPage.tsx |
| pages/Checkout.tsx | pages/consumer/CheckoutPage.tsx |
| pages/Success.tsx | pages/consumer/OrderSuccessPage.tsx |
| pages/CustomerProfile.tsx | pages/consumer/CustomerProfilePage.tsx |
| pages/News.tsx | pages/consumer/NewsListPage.tsx |
| pages/NewsDetail.tsx | pages/consumer/NewsDetailPage.tsx |
| pages/Login.tsx | pages/auth/LoginPage.tsx |
| pages/ModeratorReview.tsx | pages/moderator/ReviewQueuePage.tsx |
| pages/AdminDashboard.tsx | pages/admin/DashboardPage.tsx |
| pages/AdminPricing.tsx | pages/admin/PricingPage.tsx |
| pages/AdminPayouts.tsx | pages/admin/PayoutsPage.tsx |
| pages/AdminWallets.tsx | pages/admin/WalletsPage.tsx |
| pages/AdminProviders.tsx | pages/admin/ProvidersPage.tsx |
| pages/AdminCustomers.tsx | pages/admin/CustomersPage.tsx |
| pages/ProviderDashboard.tsx | pages/provider/DashboardPage.tsx |
| pages/ProviderNew.tsx | pages/provider/NewDatasetPage.tsx |
| pages/ProviderDatasets.tsx | pages/provider/DatasetsPage.tsx |
| pages/ProviderEarnings.tsx | pages/provider/EarningsPage.tsx |
| pages/ProviderWallet.tsx | pages/provider/WalletPage.tsx |

## Component Renames (old -> new)
| Old component | New path |
| --- | --- |
| components/AdminShell.tsx | components/layouts/AdminLayout.tsx |
| components/ConsumerLayout.tsx | components/layouts/CustomerLayout.tsx |
| components/Layout.tsx | components/layouts/AppLayout.tsx |
| components/SmartLayout.tsx | components/layouts/RoleAwareLayout.tsx |
| components/GuestOnly.tsx | components/guards/GuestOnlyGuard.tsx |
| components/HomeRedirect.tsx | components/guards/RoleHomeRedirect.tsx |
| components/RoleGuard.tsx | components/guards/RoleGuard.tsx |
| components/TopbarWalletBalance.tsx | components/widgets/TopbarWalletBalance.tsx |

## Mock & Seed Utilities
- Development helpers now live in `src/mocks/`.
- `mockUsers.ts` exports `MOCK_USERS` (replaces `DEMO_USERS`).
- `localStorageSeed.ts` seeds localStorage for wallet/profile demos.

## Backend Handoff Notes
- All protected routes are defined in `src/routes.tsx`. Check each `RoleGuard` allow list when aligning API permissions.
- Customer-facing pages use `CustomerLayout`; admin and provider dashboards render through `DashboardLayout` on top of `AdminLayout`.
- Shared services (`api`, `services`, `types`) are imported via the `@/` alias to keep references stable across frontend/backend collaboration.
