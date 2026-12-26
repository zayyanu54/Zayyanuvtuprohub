# SSAHMAD — VTU & Digital Services Platform

A Laravel-based VTU and digital services platform for customers, agents, and administrators.

The platform is designed to provide services such as airtime, mobile data, cable TV, electricity, ePINs, wallet funding, transactions, referrals, and other digital services through a centralized web application.

---

## 🚀 Project Overview

SSAHMAD is being developed as a role-based digital services platform with three main account types:

* **Customer** — Purchase digital services and manage their wallet.
* **Agent** — Access agent/reseller features.
* **Administrator** — Manage users, data plans, transactions, and platform operations.

The application uses Laravel with Blade views, Tailwind CSS, MySQL, and role-based authentication.

---

## 🛠️ Technology Stack

* **Framework:** Laravel 11
* **Language:** PHP
* **Database:** MySQL
* **Frontend:** Blade + Tailwind CSS
* **JavaScript:** Vanilla JavaScript
* **Icons:** Lucide Icons
* **Authentication:** Laravel Authentication + Google OAuth
* **Database ORM:** Laravel Eloquent
* **Local Development:** XAMPP / PHP Artisan Server

---

## ✨ Main Features

### 👤 User Management

Administrators can manage registered users.

Current functionality includes:

* View users
* Search users
* Filter users by role
* Create customer accounts
* Create agent accounts
* Edit users
* Change customer/agent roles
* View complete user information
* Delete customer/agent accounts
* Pagination
* Responsive desktop/mobile interface

### 🔐 Role Management

The platform currently supports:

customer
agent
admin

The administrator account is protected.

Rules currently implemented:

* Only one existing administrator account is maintained.
* Administrators cannot create another administrator through User Management.
* The administrator role cannot be changed from the Users module.
* The administrator account cannot be deleted from the Users module.
* Customers and agents can be changed between those two roles.

---

## 🔑 Google Login

Google authentication is supported through Laravel Socialite.

The intended login flow supports different entry points:

```text
/admin
    ↓
Google Login
    ↓
Admin Dashboard

/agent
    ↓
Google Login
    ↓
Agent Dashboard

Customer
    ↓
Google Login
    ↓
Customer Dashboard
```

New Google accounts can be assigned a role according to the intended registration flow, while an existing account keeps its stored database role.

---

## 📱 Airtime

Customers can purchase airtime from supported Nigerian networks.

Current customer functionality includes:

* Network selection
* Phone number validation
* Airtime amount
* Minimum and maximum purchase limits
* Network-specific discount
* Discount calculation
* Wallet debit
* Transaction reference generation
* Transaction status
* Local testing mode

Supported networks currently configured in the purchase controller:

MTN
Airtel
Glo
9mobile




### Airtime Transaction Data

Airtime transactions contain information such as:

* Customer
* Reference
* Network
* Phone number
* Airtime amount
* Discount
* Charged amount
* Commission
* Platform profit
* Provider
* Provider reference
* Provider response
* Status
* Created/updated timestamps

Transaction statuses currently include:

```text
pending
successful
failed
reversed
```

---

## 📊 Data Plans

The Data Plans module provides administration for mobile data products.

Administrators can:

* View data plans
* Search data plans
* Filter by network
* Filter by status
* Add plans
* View plans
* Edit plans
* Delete plans
* Update selling prices
* Update commission rates
* Activate/deactivate plans
* Manage availability

### Data Plan Fields

The current `data_plans` table includes:

```text
provider
variation_id
network
network_code
plan_name
provider_price
selling_price
commission_rate
commission_amount
status
availability
```

Commission is calculated automatically using:

```text
selling_price × commission_rate ÷ 100
```

Example:

```text
Selling Price:    ₦500
Commission Rate:  5%

Commission:
₦500 × 5 / 100 = ₦25
```

---

## 💰 Wallet

The platform uses a wallet system for customer service purchases.

Wallet-related functionality currently includes routes for:

* Wallet dashboard
* Wallet funding
* Funding initialization
* Funding callback

Service purchases debit the customer's wallet through the application's wallet service.

---

## 💳 Transactions

Customers have access to transaction history.

The platform is designed to keep transaction records for purchased services and wallet activity.

Administrative transaction monitoring is being expanded module by module.

---

## 📺 Cable TV

Cable TV purchasing functionality is part of the platform.

Current project structure includes customer and administrator routes for cable-related operations.

Supported cable transaction processing will be integrated with the relevant provider/API workflow.

---

## ⚡ Electricity

Electricity bill payment functionality is part of the platform.

Current project structure includes:

* Customer electricity purchase
* Administrator electricity transaction monitoring
* Approval/rejection workflow where applicable

Provider integration will be completed according to the selected VTU/bill-payment API.

---

## 🎟️ ePIN

ePIN services are part of the application.

Current structure includes:

* Customer ePIN purchase
* Administrator ePIN transaction monitoring
* Transaction approval/rejection workflow where applicable

---

## 🔄 Airtime to Cash

The platform contains an Airtime-to-Cash feature.

Current administrator routes include:

```text
/admin/airtime-to-cash
/admin/airtime-to-cash/{transaction}/approve
/admin/airtime-to-cash/{transaction}/reject
```

This allows administrators to review submitted conversion transactions.

---

# 🏗️ Project Structure

The application follows Laravel's standard project structure.

Important directories include:

```text
app/
├── Http/
│   └── Controllers/
│       ├── Admin/
│       ├── Agent/
│       └── Auth/
│
├── Models/
└── Services/

database/
├── migrations/
└── seeders/

resources/
└── views/
    ├── admin/
    │   ├── users/
    │   ├── data-plans/
    │   └── airtime/
    │
    ├── layouts/
    ├── airtime/
    └── ...
    
routes/
├── web.php
├── customer.php
├── admin.php
├── agent.php
└── auth.php
```

---

# 🔀 Route Organization

The project separates routes by application area.

### Public Routes

```text
routes/web.php
```

Contains public pages and shared authentication-related entry points.

### Customer Routes

```text
routes/customer.php
```

Contains customer services such as:

```text
/dashboard
/wallet
/wallet/fund
/transactions
/profile
/notifications
/earnings
/referrals
```

### Administrator Routes

```text
routes/admin.php
```

Protected with:

```text
auth
role:admin
```

### Agent Routes

```text
routes/agent.php
```

Protected with:

```text
auth
role:agent
```

---

# 🔒 Security

Security considerations currently implemented include:

* Authentication middleware
* Role-based middleware
* CSRF protection
* Form request validation
* Password hashing
* Unique email validation
* Protected administrator account
* Prevention of administrator self-deletion
* Prevention of unauthorized administrator role changes
* Eloquent model mass-assignment protection

Sensitive configuration should always be stored in `.env`.

Do not commit:

```text
.env
API keys
OAuth secrets
database passwords
payment provider secrets
private credentials
```

---

# ⚙️ Installation

## 1. Clone the repository

```bash
git clone <YOUR-GITHUB-REPOSITORY-URL>
cd <YOUR-PROJECT-FOLDER>
```

## 2. Install PHP dependencies

```bash
composer install
```

## 3. Create environment file

```bash
copy .env.example .env
```

On Linux/macOS:

```bash
cp .env.example .env
```

## 4. Generate application key

```bash
php artisan key:generate
```

## 5. Configure database

Open `.env` and configure MySQL.

Example:

```env
APP_NAME=SSAHMAD
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_URL=http://127.0.0.1:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=bhk
DB_USERNAME=root
DB_PASSWORD=
```

Adjust the database credentials to match your local environment.

## 6. Run migrations

```bash
php artisan migrate
```

If the project contains seeders:

```bash
php artisan db:seed
```

or:

```bash
php artisan migrate --seed
```

## 7. Clear application caches

```bash
php artisan optimize:clear
```

## 8. Start the application

```bash
php artisan serve
```

Then open:

```text
http://127.0.0.1:8000
```

---

# 🔐 Google OAuth Configuration

Google login requires OAuth credentials configured in `.env`.

The exact environment variable names should match the Socialite configuration used by the project.

Typical values include:

```env
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_REDIRECT_URI=http://127.0.0.1:8000/auth/google/callback
```

Google OAuth credentials must never be committed to GitHub.

---

# 🧪 Development

During development, useful commands include:

### Clear caches

```bash
php artisan optimize:clear
```

### Check routes

```bash
php artisan route:list
```

### Check migration status

```bash
php artisan migrate:status
```

### Run migrations

```bash
php artisan migrate
```

### Roll back the latest migration

```bash
php artisan migrate:rollback
```

### Start local server

```bash
php artisan serve
```

---

# 📱 Responsive Design

Administrative and customer interfaces are being designed for:

* Desktop
* Laptop
* Tablet
* Mobile phones

The application uses responsive Tailwind CSS layouts.

Large tables use horizontal scrolling or transform into mobile-friendly cards where appropriate.

---

# 🎨 UI Design

The project uses a clean dashboard-oriented interface with:

* Tailwind CSS
* Responsive cards
* Form validation messages
* Status badges
* Lucide icons
* Mobile-friendly navigation
* Consistent admin layouts
* Full-width content areas where appropriate

Existing interfaces are preserved while modules are expanded so that backend functionality does not unnecessarily change the established UI.

---

# 🧩 Current Modules

| Module                       | Status               |
| ---------------------------- | -------------------- |
| Authentication               | ✅ In development     |
| Google Login                 | ✅ Implemented        |
| Customer Dashboard           | ✅                    |
| Agent Dashboard              | ✅                    |
| Admin Dashboard              | ✅                    |
| User Management              | ✅ CRUD               |
| Data Plans                   | ✅ CRUD               |
| Airtime Purchase             | ✅                    |
| Airtime Admin Transactions   | ✅ Initial management |
| Wallet                       | ✅ In development     |
| Transactions                 | ✅                    |
| Cable TV                     | 🚧                   |
| Electricity                  | 🚧                   |
| ePIN                         | 🚧                   |
| Airtime to Cash              | 🚧 / expanding       |
| Payment Provider Integration | 🚧                   |
| VTU Provider Integration     | 🚧                   |

---

# 🗺️ Development Roadmap

The project is being developed module by module.

Planned development order includes:

```text
1. Authentication
2. Customer / Agent / Admin roles
3. User Management
4. Data Plans Management
5. Airtime Transactions
6. Cable TV Transactions
7. Electricity Transactions
8. ePIN Transactions
9. Airtime-to-Cash
10. Wallet & Funding
11. Provider API Integration
12. Payment Integration
13. Notifications
14. Reporting
15. Security hardening
16. Testing
17. Production deployment
```

The roadmap may change as the application's business requirements evolve.

---

# 🧑‍💻 Local Development Environment

Recommended local environment:

```text
PHP
MySQL
Composer
Node.js / npm
XAMPP (optional)
VS Code
Git
```

Laravel can also be run using:

```bash
php artisan serve
```

---

# 🌐 Deployment

Before deploying to production:

```bash
composer install --optimize-autoloader --no-dev
php artisan migrate --force
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

Production `.env` values must be configured separately.

Set:

```env
APP_ENV=production
APP_DEBUG=false
```

Do not expose application secrets in source control.

---

# 🔄 Git Workflow

A recommended workflow for this project is:

```text
Local Development
        ↓
Test Module
        ↓
Git Add
        ↓
Git Commit
        ↓
Git Push
        ↓
GitHub
```

Example:

```bash
git status
git add .
git commit -m "Complete Data Plans CRUD"
git push origin main
```

For larger changes, development branches can be used:

```bash
git checkout -b feature/data-plans-crud
```

---

# 💾 Backup Recommendation

Before major database or structural changes:

```text
1. Backup database
2. Backup important files
3. Make the change
4. Test locally
5. Commit the working version
```

Database backups should be stored separately from Git source code.

---

# 📄 License

This project is currently a private/custom software project.

License terms should be defined by the project owner before public distribution.

---

# 👨‍💻 Development Notes

This application is under active development.

Features may change as:

* Provider APIs are integrated
* Payment systems are connected
* Wallet rules are finalized
* Agent commission rules evolve
* Additional digital services are introduced
* Production security requirements are implemented

Always test financial and provider-related functionality in a safe test environment before production use.

---

## 📌 Project Status

**Current focus:** completing the administrator management modules and integrating digital-service transaction workflows.

**Framework:** Laravel 11

**Database:** MySQL

**Application type:** VTU / Digital Services / Wallet Platform

## Identity Services admin module

See `docs/IDENTITY_SERVICES_SETUP.md` for the added admin settings for NIN, BVN, SIM, and bank verification providers. These settings are a configuration foundation only; provider-specific API adapters must be implemented from the official provider documentation before transactions can run.
