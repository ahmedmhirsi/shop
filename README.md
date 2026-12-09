# 🛒 Shop — POS & Inventory Management System

**Complete Point-of-Sale & Inventory Management System** — Full-stack PHP/MySQL application with real-time stock synchronization, sales analytics, role-based access control, and comprehensive security hardening (CSRF, XSS, SQLi protection). Built with technical specification and security documentation.

---

## 📌 Overview

**Shop** is a complete **Point-of-Sale (POS) & Inventory Management System** designed for retail businesses. Built as a full-stack PHP/MySQL application with a focus on **security, reliability, and real-time inventory synchronization**.

**Key Highlights:**
- ✅ Real-time stock synchronization across POS terminals
- ✅ Role-Based Access Control (RBAC) — Admin, Manager, Cashier, Viewer
- ✅ Security hardened: CSRF tokens, XSS prevention, SQL injection protection
- ✅ Technical specification document included (`TECHNICAL_SPECIFICATION.md`)
- ✅ Quick start guide (`QUICKSTART.md`) and installation summary
- ✅ Demo accounts for immediate testing

---

## 🎯 Features

### 🛒 Point of Sale
| Feature | Description |
|---------|-------------|
| **Cart Management** | Add/remove items, quantity adjustment, discounts |
| **Payment Methods** | Cash, Card, Mobile Money, Split payments |
| **Receipt Generation** | Thermal printer support (ESC/POS), PDF fallback |
| **Refunds/Returns** | Full/partial refunds with reason codes |
| **Offline Mode** | Local storage sync when connectivity restored |
| **Barcode Scanning** | USB/Bluetooth scanner support (Code 128, EAN-13) |
| **Receipt History** | Searchable transaction log with filters |

### 📦 Inventory & Catalog
| Feature | Description |
|---------|-------------|
| **Product Management** | CRUD: name, SKU, barcode, category, price, cost, tax |
| **Variants/Attributes** | Size, color, weight, custom attributes |
| **Stock Tracking** | Real-time levels, low-stock alerts, reorder points |
| **Stock Movements** | In/Out/Transfer/Adjustment with audit trail |
| **Categories/Hierarchy** | Nested categories (unlimited depth) |
| **Bulk Import/Export** | CSV/Excel with validation |
| **Supplier Management** | PO generation, receiving, returns |

### 📊 Dashboard & Administration
| Feature | Description |
|---------|-------------|
| **Sales Analytics** | Revenue, units, AOV, conversion rate (daily/weekly/monthly) |
| **Top Products** | Best sellers, slow movers, dead stock |
| **Staff Performance** | Sales by cashier, shift reports |
| **Inventory Value** | COGS, margin, turnover rate |
| **Low Stock Alerts** | Email/In-app notifications |
| **Audit Trail** | Immutable action log (who, what, when, IP) |

### 🔌 Third-Party Integration (POS API)
- **API Keys**: Scoped keys per terminal/integration
- **Webhooks**: `sale.created`, `stock.updated`, `product.created`
- **Signature Verification**: HMAC-SHA256 webhook validation
- **Rate Limiting**: Configurable per API key

---

## 🏗️ Architecture

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   POS Terminal  │────►│   PHP Backend   │◄───►│   MySQL 8.0+    │
│   (Bootstrap 5) │     │  (MVC, PHP 8+)  │     │   (InnoDB)      │
└─────────────────┘     └─────────────────┘     └─────────────────┘
                               │
                               ▼
                       ┌─────────────────┐
                       │   MySQL Replica │
                       │  (Read Replica) │
                       └─────────────────┘
```

### Tech Stack

| Layer | Technology | Version |
|-------|------------|---------|
| **Backend** | PHP | 8.1+ |
| **Framework** | Custom MVC | — |
| **Database** | MySQL / MariaDB | 8.0+ / 10.6+ |
| **Frontend** | Bootstrap 5, Vanilla JS (ES6+) | 5.3+ |
| **Authentication** | Session + JWT (API) | — |
| **Session** | PHP Native + Redis (optional) | — |
| **Cache** | APCu / Redis (optional) | — |
| **Queue** | Database / Redis (optional) | — |
| **Search** | Full-text (MySQL) / Meilisearch (opt) | — |

---

## 📂 Project Structure

```
shop/
├── app/
│   ├── Controllers/        # HTTP controllers (POS, API, Admin)
│   ├── Models/             # Eloquent-like models (PDO-based)
│   ├── Views/              # Blade-like templates (PHP)
│   ├── Middleware/         # Auth, RBAC, CSRF, RateLimit
│   ├── Services/           # Business logic (POS, Inventory, Reports)
│   ├── Repositories/       # Data access layer
│   ├── Middleware/         # Auth, CSRF, RBAC, RateLimit
│   ├── Helpers/            # Formatters, Validators, Utilities
│   ├── Config/             # Configuration files
│   └── Bootstrap.php       # Application bootstrap
├── public/
│   ├── index.php           # Front controller
│   ├── assets/             # CSS, JS, images
│   ├── pos/                # POS interface (SPA-like)
│   ├── admin/              # Admin panel
│   └── api/                # API endpoints
├── database/
│   ├── migrations/         # SQL migrations
│   ├── seeds/              # Demo data seeders
│   └── schema.sql          # Full schema dump
├── resources/
│   ├── lang/               # i18n (EN/FR/AR)
│   └── views/              # Email templates, PDFs
├── tests/
│   ├── Unit/               # PHPUnit tests
│   ├── Feature/            # Feature tests
│   └── phpunit.xml
├── docs/
│   ├── TECHNICAL_SPECIFICATION.md
│   ├── QUICKSTART.md
│   ├── INSTALLATION_SUMMARY.txt
│   └── API.md
├── config.php              # Environment configuration
├── .htaccess               # Apache rewrite rules
├── composer.json           # PHP dependencies
├── phpunit.xml
├── .htaccess
├── config.php
├── init-db.php
├── health-check.php
├── QUICKSTART.md
├── TECHNICAL_SPECIFICATION.md
├── INSTALLATION_SUMMARY.txt
├── .htaccess
└── README.md
```

---

## 🚀 Getting Started

### 📋 Requirements

| Component | Minimum Version |
|-----------|-----------------|
| PHP | 8.1+ (8.2+ recommended) |
| MySQL/MariaDB | 8.0+ / 10.6+ |
| Web Server | Apache 2.4+ / Nginx 1.18+ |
| PHP Extensions | PDO, PDO_MySQL, mbstring, json, openssl, curl, gd, intl, zip, redis (optional) |
| Composer | 2.0+ |
| Node.js | 18+ (for asset building, optional) |

### 💻 Installation

#### Option 1: XAMPP / WAMP / MAMP (Windows/macOS/Linux)

```bash
# 1. Clone repository
git clone https://github.com/ahmedmhirsi/shop.git
cd shop

# 2. Create database
mysql -u root -p -e "CREATE DATABASE shop CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"

# 3. Configure environment
cp config.php.example config.php
# Edit config.php with your DB credentials:
# define('DB_HOST', 'localhost');
# define('DB_NAME', 'shop');
# define('DB_USER', 'root');
# define('DB_PASS', 'your_password');

# 4. Create database schema
mysql -u root -p shop < database/schema.sql

# 5. Seed demo data (optional)
php database/seeds/seed.php

# 5. Set permissions
chmod -R 775 storage/ public/assets/uploads/
chown -R www-data:www-data storage/ public/assets/uploads/

# 6. Start web server (Apache)
# Point DocumentRoot to /path/to/shop/public
```

#### Option 2: Docker (Recommended for Production)

```bash
# 1. Clone & configure
git clone https://github.com/ahmedmhirsi/shop.git
cd shop
cp .env.example .env  # Edit with your values

# 2. Start containers
docker-compose up -d --build

# 3. Run migrations
docker-compose exec app php database/migrate.php

# 4. Access
# App: http://localhost:8080
# phpMyAdmin: http://localhost:8081
```

#### Docker Compose (`docker-compose.yml`)
```yaml
version: '3.8'
services:
  app:
    build: .
    ports: ["8080:80"]
    volumes:
      - ./:/var/www/html
    depends_on: [db, redis]
    environment:
      - DB_HOST=db
      - DB_DATABASE=shop
      - DB_USERNAME=shop
      - DB_PASSWORD=secret

  db:
    image: mariadb:10.6
    environment:
      MYSQL_ROOT_PASSWORD: rootsecret
      MYSQL_DATABASE: shop
      MYSQL_USER: shop
      MYSQL_PASSWORD: secret
    volumes:
      - db_data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    volumes: [redis_data:/data]

volumes:
  db_data:
  redis_data:
```

---

## ⚙️ Configuration

### Environment Variables (`config.php` / `.env`)

```php
// config.php
return [
    'app' => [
        'name' => 'Shop POS',
        'env' => 'production', // development, staging, production
        'debug' => false,
        'url' => 'https://your-domain.com',
        'timezone' => 'Africa/Tunis',
        'locale' => 'fr',
    ],

    'database' => [
        'driver' => 'mysql',
        'host' => env('DB_HOST', 'localhost'),
        'port' => env('DB_PORT', 3306),
        'database' => env('DB_NAME', 'shop'),
        'username' => env('DB_USER', 'root'),
        'password' => env('DB_PASS', ''),
        'charset' => 'utf8mb4',
        'collation' => 'utf8mb4_unicode_ci',
        'prefix' => '',
        'strict' => true,
    ],

    'session' => [
        'driver' => 'file', // file, redis, database
        'lifetime' => 120,
        'secure' => true,
        'http_only' => true,
        'same_site' => 'lax',
    ],

    'cache' => [
        'driver' => 'file', // file, redis, apcu
        'prefix' => 'shop_',
    ],

    'queue' => [
        'driver' => 'sync', // sync, database, redis
    ],

    'mail' => [
        'driver' => 'smtp',
        'host' => env('MAIL_HOST'),
        'port' => env('MAIL_PORT', 587),
        'username' => env('MAIL_USER'),
        'password' => env('MAIL_PASS'),
        'encryption' => 'tls',
        'from' => ['address' => 'noreply@yourdomain.com', 'name' => 'Shop POS'],
    ],

    'security' => [
        'csrf_exempt_routes' => ['api/*'],
        'rate_limit' => [
            'api' => 60, // requests per minute
            'login' => 5,  // per minute
        ],
        'csp' => true,
        'hsts' => true,
    ],

    'pos' => [
        'currency' => 'TND',
        'tax_rate' => 19.00,
        'receipt_printer' => 'escpos', // escpos, browser, pdf
        'offline_sync_interval' => 300, // seconds
    ],
];
```

---

## 💻 Installation with XAMPP (Windows)

```bash
# 1. Install XAMPP (Apache + MySQL + PHP 8.1+)
# https://www.apachefriends.org/

# 2. Clone repository to htdocs
cd C:\xampp\htdocs
git clone https://github.com/ahmedmhirsi/shop.git shop
cd shop

# 3. Start Apache & MySQL in XAMPP Control Panel

# 4. Create database
# Open http://localhost/phpmyadmin
# Create database: shop (utf8mb4_unicode_ci)

# 4. Configure
copy config.php.example config.php
# Edit config.php with your DB credentials

# 5. Run migrations
php database/migrate.php

# 6. Seed demo data
php database/seeds/seed.php

# 7. Set permissions (Windows)
icacls storage /grant "Everyone:(OI)(CI)F" /T
icacls public/assets/uploads /grant "Everyone:(OI)(CI)F" /T

# 8. Configure Apache VirtualHost (C:\xampp\apache\conf\extra\httpd-vhosts.conf)
<VirtualHost *:80>
    DocumentRoot "C:/xampp/htdocs/shop/public"
    ServerName shop.local
    <Directory "C:/xampp/htdocs/shop/public">
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>

# 8. Add to hosts file (C:\Windows\System32\drivers\etc\hosts)
127.0.0.1 shop.local

# 9. Restart Apache in XAMPP
# Access: http://shop.local
```

---

## 👥 Demo Accounts

| Role | Email | Password | Permissions |
|------|-------|----------|-------------|
| **Admin** | admin@shop.local | admin123 | Full access |
| **Manager** | manager@shop.local | manager123 | Inventory, Reports, Staff |
| **Cashier** | cashier@shop.local | cashier123 | POS, Sales only |
| **Viewer** | viewer@shop.local | viewer123 | Read-only reports |

---

## 📡 API Reference

### Authentication
```bash
# Login
curl -X POST https://api.shop.local/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@shop.local","password":"admin123"}'

# Response
{
  "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9...",
  "expires_in": 3600,
  "user": {"id": 1, "name": "Admin", "role": "admin"}
}
```

### API Endpoints

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/api/v1/products` | GET | Bearer | List products (filters, pagination) |
| `/api/v1/products` | POST | Bearer | Create product |
| `/api/v1/products/{id}` | GET | Bearer | Get product |
| `/api/v1/products/{id}` | PUT | Bearer | Update product |
| `/api/v1/products/{id}` | DELETE | Bearer | Delete product |
| `/api/v1/sales` | GET | Bearer | List sales |
| `/api/v1/sales` | POST | Bearer | Create sale (POS) |
| `/api/v1/inventory` | GET | Bearer | Stock levels |
| `/api/v1/inventory/adjust` | POST | Bearer | Adjust stock |
| `/api/v1/webhooks` | POST | Signature | Receive webhooks |

### Webhooks
```bash
# Register webhook
curl -X POST https://api.shop.local/v1/webhooks \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://your-app.com/webhooks/shop",
    "events": ["sale.created", "stock.low", "product.created"],
    "secret": "your-webhook-secret"
  }'

# Webhook payload example
{
  "event": "sale.created",
  "timestamp": "2026-01-15T10:30:00Z",
  "data": {
    "id": 12345,
    "total": 125.500,
    "items": [...],
    "cashier": "john@shop.local"
  }
}
```

---

## 🧪 Testing

```bash
# Run all tests
./vendor/bin/phpunit

# Run specific test suite
./vendor/bin/phpunit --testsuite Unit
./vendor/bin/phpunit --testsuite Feature

# With coverage
./vendor/bin/phpunit --coverage-html coverage
```

---

## 🔒 Security

| Measure | Implementation |
|---------|----------------|
| **SQL Injection** | PDO prepared statements exclusively |
| **XSS** | Output escaping (`htmlspecialchars`), CSP headers |
| **CSRF** | Per-session tokens, double-submit cookie |
| **Authentication** | bcrypt (cost 12), JWT (RS256) for API |
| **Rate Limiting** | 60 req/min (API), 5/min (login) |
| **Headers** | CSP, HSTS, X-Frame-Options, X-Content-Type-Options |
| **File Upload** | Type validation, size limits, sanitized names |
| **Audit Log** | All write operations logged (user, action, IP, timestamp) |

### Security Checklist
- [ ] Change default passwords
- [ ] Set `APP_DEBUG=false` in production
- [ ] Use HTTPS (SSL/TLS)
- [ ] Configure CSP for your domain
- [ ] Enable `APP_ENV=production`
- [ ] Rotate `JWT_SECRET` periodically
- [ ] Review `SECURITY.md` for reporting vulnerabilities

---

## 📊 Database Schema (Key Tables)

| Table | Description |
|-------|-------------|
| `users` | Staff accounts, roles, permissions |
| `categories` | Product categories (nested) |
| `products` | Products with variants, pricing |
| `inventory` | Real-time stock levels per location |
| `stock_movements` | Immutable audit trail (in/out/transfer/adjust) |
| `sales` | Completed transactions |
| `sale_items` | Line items per sale |
| `payments` | Payment records (cash, card, mobile) |
| `customers` | Customer database (optional) |
| `suppliers` | Supplier management |
| `purchase_orders` | Stock replenishment |
| `audit_logs` | Immutable action log |

---

## 📁 Key Files

| File | Purpose |
|------|---------|
| `TECHNICAL_SPECIFICATION.md` | Complete technical documentation |
| `QUICKSTART.md` | 5-minute quick start |
| `INSTALLATION_SUMMARY.txt` | Step-by-step install log |
| `API.md` | Complete API documentation |
| `SECURITY.md` | Security policy & vulnerability reporting |
| `CONTRIBUTING.md` | Contribution guidelines |
| `CHANGELOG.md` | Version history |
| `LICENSE` | MIT License |

---

## 🧪 Testing

```bash
# Unit tests
./vendor/bin/phpunit --testsuite Unit

# Feature tests
./vendor/bin/phpunit --testsuite Feature

# API tests
./vendor/bin/phpunit --testsuite API

# Coverage
./vendor/bin/phpunit --coverage-html coverage
```

---

## 📦 Deployment

### Production Checklist
- [ ] `APP_ENV=production` & `APP_DEBUG=false`
- [ ] `APP_URL=https://your-domain.com`
- [ ] SSL/TLS certificate installed
- [ ] `APP_DEBUG=false`
- [ ] `SESSION_SECURE_COOKIE=true`
- [ ] `SESSION_HTTP_ONLY=true`
- [ ] Database backups configured
- [ ] Log rotation configured (`logrotate`)
- [ ] Monitoring/alerting configured
- [ ] Backup strategy tested

### Docker Production
```bash
docker-compose -f docker-compose.prod.yml up -d --build
```

---

## 🤝 Contributing

1. Fork the repository
2. Create feature branch: `git checkout -b feature/amazing-feature`
3. Commit changes: `git commit -m 'Add amazing feature'`
4. Push to branch: `git push origin feature/amazing-feature`
5. Open Pull Request

See [CONTRIBUTING.md](CONTRIBUTING.md) for details.

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

## 📞 Support & Contact

- **Issues**: [GitHub Issues](https://github.com/ahmedmhirsi/shop/issues)
- **Security**: security@ahmedmhirsi.dev (see [SECURITY.md](SECURITY.md))
- **Email**: ahmedmhirsi955@gmail.com
- **LinkedIn**: [Ahmed Mhirsi](https://linkedin.com/in/ahmed-mhirsi)

---

## 🙏 Acknowledgments

- Built during Software Systems Architecture studies at ESPRIT
- Inspired by real-world POS requirements
- Security practices inspired by OWASP Top 10

---

> **Built with ❤️ by Ahmed Mhirsi** — Software Systems Architecture Student at ESPRIT (Grad 2028) | Aspiring DevOps Engineer
