# mhoney ERP - Architecture Plan

## Overview

mhoney ERP is the enterprise resource planning system for the mhoney ecosystem. It provides core business management capabilities including inventory, sales, purchasing, finance, and reporting.

This document defines the architecture, technology choices, and project structure for mhoney ERP, based on the proven patterns from [cloudflare-hono-react-skeleton](https://github.com/marfanwicaksono/cloudflare-hono-react-skeleton).

---

## Technology Stack

### Backend
- **Runtime**: Cloudflare Workers (edge computing)
- **Framework**: Hono
- **Database**: Cloudflare D1 (SQLite-compatible edge database)
- **ORM**: Drizzle ORM
- **API Documentation**: Scalar
- **Validation**: Zod (shared with frontend)
- **Authentication**: JWT with refresh tokens + Google OAuth 2.0
- **Password Hashing**: bcryptjs
- **ID Generation**: nanoid
- **Email Service**: Resend
- **File Storage**: Cloudflare R2

### Frontend
- **Framework**: React 18+
- **Build Tool**: Vite
- **Routing**: TanStack Router
- **State Management**: Zustand
- **Data Fetching**: TanStack Query
- **Styling**: TailwindCSS
- **UI Components**: Radix UI (custom-styled primitives)
- **Forms**: React Hook Form + Zod
- **Notifications**: Sonner
- **HTTP Client**: Axios with interceptors (auto token refresh)

### DevOps & Tooling
- **Monorepo**: npm workspaces
- **Language**: TypeScript (strict mode)
- **Deployment**: Cloudflare Workers (backend) + Cloudflare Pages (frontend)
- **CI/CD**: GitHub Actions

---

## Project Structure

```
mhoney-erp/
├── package.json                    # Root workspace config
├── .github/
│   └── workflows/
│       └── deploy.yml              # CI/CD pipeline
├── apps/
│   ├── backend/                    # Hono API on Cloudflare Workers
│   │   ├── src/
│   │   │   ├── modules/
│   │   │   │   ├── auth/           # Authentication (login, register, OAuth)
│   │   │   │   ├── user/           # User management & profile
│   │   │   │   ├── admin/          # Admin dashboard & user management
│   │   │   │   ├── inventory/      # Products, categories, stock
│   │   │   │   ├── sales/          # Orders, invoices, customers
│   │   │   │   ├── purchasing/     # Suppliers, purchase orders
│   │   │   │   ├── finance/        # Payments, expenses, reports
│   │   │   │   ├── reports/        # Business intelligence & analytics
│   │   │   │   └── health/         # Health check
│   │   │   ├── common/             # Middleware & utilities
│   │   │   │   ├── jwt.ts
│   │   │   │   ├── email.ts
│   │   │   │   ├── turnstile.ts
│   │   │   │   ├── rateLimit.ts
│   │   │   │   ├── cors.ts
│   │   │   │   └── error.ts
│   │   │   ├── db/                 # Drizzle schema and client
│   │   │   │   ├── schema/
│   │   │   │   │   ├── users.ts
│   │   │   │   │   ├── products.ts
│   │   │   │   │   ├── orders.ts
│   │   │   │   │   ├── suppliers.ts
│   │   │   │   │   ├── finance.ts
│   │   │   │   │   └── index.ts
│   │   │   │   └── index.ts
│   │   │   └── index.ts            # Entry point
│   │   ├── drizzle/                # Database migrations
│   │   ├── scripts/                # DB migration script
│   │   ├── wrangler.toml           # Cloudflare Workers config
│   │   ├── drizzle.config.ts
│   │   └── .dev.vars.example
│   └── frontend/                   # React + Vite frontend
│       ├── src/
│       │   ├── features/
│       │   │   ├── auth/           # Login, register, OAuth
│       │   │   ├── dashboard/      # ERP dashboard & KPIs
│       │   │   ├── inventory/      # Product & stock management
│       │   │   ├── sales/          # Order & invoice management
│       │   │   ├── purchasing/     # Supplier & PO management
│       │   │   ├── finance/        # Payment & expense tracking
│       │   │   ├── reports/        # Reports & analytics
│       │   │   ├── admin/          # User & system admin
│       │   │   └── settings/       # User preferences & config
│       │   ├── shared/
│       │   │   ├── ui/             # Radix UI + TailwindCSS components
│       │   │   ├── lib/            # API client, query client, utils
│       │   │   ├── stores/         # Zustand stores
│       │   │   └── types/          # Shared types
│       │   ├── routes/
│       │   │   ├── __root.tsx
│       │   │   ├── login.tsx
│       │   │   ├── register.tsx
│       │   │   ├── _authenticated/
│       │   │   │   ├── index.tsx           # Dashboard
│       │   │   │   ├── inventory/          # Inventory routes
│       │   │   │   ├── sales/              # Sales routes
│       │   │   │   ├── purchasing/         # Purchasing routes
│       │   │   │   ├── finance/            # Finance routes
│       │   │   │   ├── reports/            # Reports routes
│       │   │   │   ├── settings.tsx        # Settings page
│       │   │   │   └── admin/              # Admin routes
│       │   │   └── _public/                # Public pages
│       │   └── styles/
│       │       └── globals.css
│       └── public/
├── packages/
│   └── shared/                     # Shared TypeScript types & Zod schemas
│       ├── src/
│       │   ├── schemas/
│       │   │   ├── auth.ts
│       │   │   ├── product.ts
│       │   │   ├── order.ts
│       │   │   ├── supplier.ts
│       │   │   └── finance.ts
│       │   ├── types/
│       │   │   ├── auth.ts
│       │   │   ├── product.ts
│       │   │   ├── order.ts
│       │   │   └── finance.ts
│       │   └── index.ts
│       └── package.json
└── tooling/
    ├── eslint/
    ├── prettier/
    └── typescript/
```

---

## ERP Modules

### 1. Inventory Management
- Product catalog with categories and variants
- Stock tracking (quantity, warehouse location)
- Low stock alerts
- Batch/barcode tracking
- Stock adjustment (in/out/write-off)

### 2. Sales Management
- Customer management (CRM-lite)
- Sales orders and quotations
- Invoice generation
- Order status tracking
- Sales returns and refunds

### 3. Purchasing Management
- Supplier management
- Purchase orders
- Goods receipt
- Supplier invoice matching
- Return to supplier

### 4. Finance & Accounting
- Accounts receivable / payable
- Payment recording
- Expense tracking
- Chart of accounts
- Simple journal entries
- Tax calculation

### 5. Reporting & Analytics
- Sales reports (daily, weekly, monthly)
- Inventory reports (stock levels, movement)
- Financial reports (revenue, expenses, profit/loss)
- Top products / customers
- Dashboard KPIs

### 6. Admin & Settings
- User management (roles: admin, manager, staff, viewer)
- Company profile settings
- Tax configuration
- Payment method configuration
- Activity logs / audit trail
- Data export (CSV)

---

## Database Schema (Core Tables)

### Users & Auth (inherited from skeleton)
```
users, refresh_tokens, user_settings, activity_logs, admin_settings
```

### Products
```
products:
  id, sku, name, description, categoryId, unit, price, costPrice,
  stockQuantity, minStockLevel, isActive, imageUrl, createdAt, updatedAt

product_categories:
  id, name, description, parentId, createdAt, updatedAt

stock_movements:
  id, productId, type (in/out/adjustment/transfer), quantity,
  reason, referenceId, createdBy, createdAt
```

### Sales
```
customers:
  id, name, email, phone, address, city, notes, createdAt, updatedAt

sales_orders:
  id, orderNumber, customerId, status (draft/confirmed/shipped/delivered/cancelled),
  totalAmount, notes, createdBy, createdAt, updatedAt

sales_order_items:
  id, orderId, productId, quantity, unitPrice, totalPrice

invoices:
  id, invoiceNumber, orderId, customerId, status (draft/sent/paid/overdue),
  totalAmount, dueDate, paidAt, createdAt
```

### Purchasing
```
suppliers:
  id, name, email, phone, address, city, notes, createdAt, updatedAt

purchase_orders:
  id, poNumber, supplierId, status (draft/ordered/received/cancelled),
  totalAmount, notes, createdBy, createdAt, updatedAt

purchase_order_items:
  id, poId, productId, quantity, unitCost, totalCost
```

### Finance
```
payments:
  id, type (in/out), amount, method, referenceType, referenceId,
  customerId (nullable), supplierId (nullable), notes, createdBy, createdAt

expenses:
  id, category, amount, description, date, receiptUrl, createdBy, createdAt

chart_of_accounts:
  id, code, name, type (asset/liability/equity/revenue/expense),
  description, isActive, createdAt
```

---

## API Endpoints

### Auth & User (inherited from skeleton)
```
POST   /api/auth/register
POST   /api/auth/login
POST   /api/auth/verify-email
POST   /api/auth/forgot-password
POST   /api/auth/reset-password
POST   /api/auth/change-password
POST   /api/auth/refresh
POST   /api/auth/logout
GET    /api/oauth/google
GET    /api/oauth/google/callback
GET    /api/user/me
PATCH  /api/user/profile
POST   /api/user/avatar
GET    /api/user/settings
PATCH  /api/user/settings
DELETE /api/user/account
```

### Inventory
```
GET    /api/products              # List products (paginated, filterable)
GET    /api/products/:id          # Get product detail
POST   /api/products              # Create product
PATCH  /api/products/:id          # Update product
DELETE /api/products/:id          # Deactivate product
GET    /api/categories            # List categories
POST   /api/categories            # Create category
GET    /api/stock-movements       # Stock movement history
POST   /api/stock-movements       # Record stock movement
GET    /api/stock/alerts          # Low stock alerts
```

### Sales
```
GET    /api/customers             # List customers
GET    /api/customers/:id         # Get customer
POST   /api/customers             # Create customer
PATCH  /api/customers/:id         # Update customer
GET    /api/sales-orders          # List sales orders
GET    /api/sales-orders/:id      # Get order detail
POST   /api/sales-orders          # Create sales order
PATCH  /api/sales-orders/:id      # Update order status
GET    /api/invoices              # List invoices
GET    /api/invoices/:id          # Get invoice
POST   /api/invoices              # Create invoice from order
PATCH  /api/invoices/:id          # Update invoice status
```

### Purchasing
```
GET    /api/suppliers             # List suppliers
GET    /api/suppliers/:id         # Get supplier
POST   /api/suppliers             # Create supplier
PATCH  /api/suppliers/:id         # Update supplier
GET    /api/purchase-orders       # List POs
GET    /api/purchase-orders/:id   # Get PO detail
POST   /api/purchase-orders       # Create PO
PATCH  /api/purchase-orders/:id   # Update PO status
```

### Finance
```
GET    /api/payments              # List payments
POST   /api/payments              # Record payment
GET    /api/expenses              # List expenses
POST   /api/expenses              # Record expense
GET    /api/accounts              # Chart of accounts
```

### Reports
```
GET    /api/reports/sales         # Sales report (with date range)
GET    /api/reports/inventory     # Inventory report
GET    /api/reports/finance       # Financial summary
GET    /api/reports/dashboard     # Dashboard KPIs
```

### Admin (extended from skeleton)
```
GET    /api/admin/users
GET    /api/admin/users/:id
PATCH  /api/admin/users/:id/role
DELETE /api/admin/users/:id
POST   /api/admin/users/:id/verify
GET    /api/admin/stats
GET    /api/admin/activity
GET    /api/admin/settings
PATCH  /api/admin/settings
```

---

## User Roles & Permissions

| Role | Inventory | Sales | Purchasing | Finance | Reports | Admin |
|---|---|---|---|---|---|---|
| **Admin** | Full | Full | Full | Full | Full | Full |
| **Manager** | Full | Full | Full | Full | Full | Read |
| **Staff** | Read/Write | Read/Write | Read | Read | Limited | None |
| **Viewer** | Read | Read | Read | Read | Limited | None |

---

## Security (inherited from skeleton)

| Feature | Details |
|---|---|
| Password requirements | 8+ chars, uppercase, lowercase, number |
| JWT access tokens | 15-minute expiry |
| JWT refresh tokens | 7-day expiry, stored in DB |
| Rate limiting | Per-endpoint limits (KV in prod, in-memory in dev) |
| Bot protection | Cloudflare Turnstile on auth forms |
| CORS | Configured per environment |
| SQL injection | Drizzle ORM parameterized queries |
| XSS | React automatic escaping |
| CSRF | OAuth state parameter validation |
| Password hashing | bcryptjs, 10 salt rounds |

---

## Frontend Pages

### Public
- `/` - Landing page
- `/login` - Login
- `/register` - Register
- `/forgot-password` - Forgot password
- `/reset-password` - Reset password

### Authenticated
- `/dashboard` - ERP dashboard with KPIs
- `/inventory/products` - Product list
- `/inventory/products/new` - Add product
- `/inventory/products/:id` - Product detail
- `/inventory/categories` - Categories
- `/inventory/stock` - Stock movements
- `/sales/customers` - Customer list
- `/sales/orders` - Sales order list
- `/sales/orders/new` - Create order
- `/sales/orders/:id` - Order detail
- `/sales/invoices` - Invoice list
- `/sales/invoices/:id` - Invoice detail
- `/purchasing/suppliers` - Supplier list
- `/purchasing/orders` - PO list
- `/purchasing/orders/new` - Create PO
- `/purchasing/orders/:id` - PO detail
- `/finance/payments` - Payments
- `/finance/expenses` - Expenses
- `/finance/accounts` - Chart of accounts
- `/reports/sales` - Sales reports
- `/reports/inventory` - Inventory reports
- `/reports/finance` - Financial reports
- `/settings` - User settings (5 tabs)
- `/admin/*` - Admin pages

---

## Deployment

### Infrastructure (Cloudflare)

| Service | Resource | Purpose |
|---|---|---|
| Workers | `mhoney-erp-api` | Backend API |
| Pages | `mhoney-erp-app` | Frontend SPA |
| D1 | `mhoney-erp-db` | SQLite database |
| R2 | `mhoney-erp-storage` | File storage (receipts, images) |
| KV | `mhoney-erp-kv` | Rate limiting, caching |

### CI/CD
- Push to `main` triggers GitHub Actions
- Backend deployed via `wrangler deploy`
- Frontend deployed via `wrangler pages deploy`
- Database migrations run via `wrangler d1 execute`

### Environment Secrets
```
JWT_SECRET
JWT_REFRESH_SECRET
RESEND_API_KEY
GOOGLE_CLIENT_ID
GOOGLE_CLIENT_SECRET
GOOGLE_REDIRECT_URI
TURNSTILE_SECRET_KEY
STORAGE_PUBLIC_URL
```

---

## Implementation Phases

### Phase 1: Foundation (Week 1-2)
- Set up monorepo from skeleton
- Auth system (login, register, OAuth)
- User management
- Admin features
- Base UI shell (sidebar, navigation, dashboard layout)

### Phase 2: Inventory (Week 3-4)
- Product CRUD
- Category management
- Stock tracking & movements
- Low stock alerts

### Phase 3: Sales (Week 5-6)
- Customer management
- Sales orders
- Invoice generation
- Order status workflow

### Phase 4: Purchasing (Week 7-8)
- Supplier management
- Purchase orders
- Goods receipt

### Phase 5: Finance (Week 9-10)
- Payment recording
- Expense tracking
- Chart of accounts
- Basic journal entries

### Phase 6: Reports & Polish (Week 11-12)
- Dashboard KPIs
- Sales / inventory / finance reports
- Data export (CSV)
- UI polish & responsive design
- Testing & bug fixes
