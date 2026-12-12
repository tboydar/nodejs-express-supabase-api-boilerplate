# E-commerce Demo API

[English](README.md) | [正體中文](README-zh.md) | [Deutsch](README-DE.md)

An Express and PostgreSQL starter for a multilingual catalog, cart, and order API. Explore the [API routes](src/routes/index.js), [Drizzle schema](src/models/schema.js), and [storefront views](src/views/) side by side.

**Project status**  This is a learning project with mock payments. The migrations rely on Supabase Auth and the current user model expects a different schema. Review the [implementation gaps](#-current-implementation-gaps) before trying an end-to-end checkout.

## 🚀 Features

### Core E-commerce Functionality
- **Product Management**: CRUD operations, categories, inventory tracking
- **User Authentication**: Registration, login, refresh tokens, profile management
- **Shopping Cart**: Add/remove items, quantity management, cart validation
- **Order Management**: Place orders, order history, status tracking
- **Mock Payment Statuses**: Simulated payment state handling for demo purposes
- **Multilingual Content**: English, Traditional Chinese, and German translation tables and locale files

### Technical Features
- **RESTful API Design**: Versioned endpoints under `/api/v1`
- **Drizzle ORM**: Type-aware schema definitions and query builder
- **Database Migrations**: SQL migration files managed with node-pg-migrate
- **Authentication**: JWT-based authentication middleware
- **Request Validation**: Input validation with Joi and express-validator
- **Security Middleware**: Helmet, CORS, rate limiting, and centralized error handling
- **Server-rendered Pages**: EJS views for a multilingual storefront layer
- **Testing**: Jest and Supertest model/integration tests
- **Seed Data**: Demo categories and products in multiple languages

## 🛠️ Tech Stack

- **Backend**: Node.js, Express.js
- **Database**: PostgreSQL (self-hosted or Supabase)
- **ORM**: Drizzle ORM
- **Authentication**: JWT, Supabase-compatible schema design
- **Validation**: Joi, express-validator
- **Views**: EJS, i18n
- **Testing**: Jest, Supertest
- **Package Manager**: pnpm
- **Containerization**: Docker & Docker Compose
- **Migration Runner**: node-pg-migrate

## 📦 Quick Start

### Prerequisites
- Node.js 18 or higher is recommended (the package metadata allows Node.js 16+)
- pnpm
- PostgreSQL 15+ with the Supabase Auth schema for the supplied migrations

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/tboydar/nodejs-express-supabase-api-boilerplate.git
   cd nodejs-express-supabase-api-boilerplate
   ```

2. **Install dependencies**
   ```bash
   pnpm install
   ```

3. **Create your environment file**
   ```bash
   [ -f .env ] || cp .env.example .env
   ```

   Set `DATABASE_URL` to a dedicated development database. Generate a new random `JWT_SECRET` and a separate `JWT_REFRESH_SECRET` in [your local environment](.env.example). Keep privileged keys out of client code and source control.

4. **Check the database schema**

   The [first migration](migrations/001_initial_schema.sql) references `auth.users`. The bundled Compose database is plain PostgreSQL and lacks that table. The [user model](src/models/users.js) also expects a separate `users` table. Review these differences before testing authentication.

5. **Run migrations and seed demo data**
   ```bash
   pnpm migrate:up
   pnpm db:seed
   ```

6. **Start the development server**
   ```bash
   pnpm dev
   ```

Run `curl -fsS http://localhost:3000/health` and look for `"status":"OK"`. This checks that Express is responding. Exercise the routes under `/api/v1` separately to check the database integration.

## ⚙️ Configuration

The application reads environment variables through `src/config/index.js`. See `.env.example` for a complete example.

| Variable | Required | Purpose |
| --- | --- | --- |
| `DATABASE_URL` | Yes | PostgreSQL connection string |
| `JWT_SECRET` | Yes | Secret used to sign access tokens |
| `JWT_EXPIRES_IN` | No | Access-token lifetime; defaults to `15m` |
| `JWT_REFRESH_SECRET` | No | Secret used to sign refresh tokens; falls back to `JWT_SECRET` |
| `JWT_REFRESH_EXPIRES_IN` | No | Refresh-token lifetime; defaults to `7d` |
| `SUPABASE_URL` | Production | Supabase project URL |
| `SUPABASE_ANON_KEY` | Production | Supabase anonymous key |
| `SUPABASE_SERVICE_ROLE_KEY` | No | Supabase service-role key for privileged server operations |
| `PORT` | No | HTTP port; defaults to `3000` |
| `NODE_ENV` | No | `development`, `test`, or `production` |
| `RATE_LIMIT_WINDOW_MS` | No | API rate-limit window in milliseconds |
| `RATE_LIMIT_MAX` | No | Maximum API requests per window |
| `MAX_FILE_SIZE` | No | Maximum upload size in bytes |
| `UPLOAD_PATH` | No | Upload directory; defaults to `uploads/` |

## 🔧 Available Scripts

```bash
# Development
pnpm dev                    # Start development server with nodemon
pnpm start                  # Start production server

# Database
pnpm migrate:up             # Run database migrations
pnpm migrate:down           # Roll back the last migration
pnpm migrate:create         # Create a new migration
pnpm db:seed                # Seed database with demo data

# Drizzle ORM
pnpm db:generate            # Generate Drizzle migration artifacts
pnpm db:migrate             # Push schema changes with drizzle-kit
pnpm db:studio              # Open Drizzle Studio

# Testing
pnpm test                   # Run all tests
pnpm test:watch             # Run tests in watch mode
pnpm test:coverage          # Run tests with coverage
pnpm test:unit              # Run model tests
pnpm test:integration       # Run integration tests

# Code Quality
pnpm lint                   # Run ESLint
pnpm lint:fix               # Fix linting issues
pnpm format                 # Format source files with Prettier
pnpm format:check           # Check formatting

# Helper scripts
pnpm setup                  # Run scripts/setup.sh
pnpm test:setup             # Create a test environment file
pnpm test:all               # Run the shell-based test workflow
```

## 📚 API Overview

### Base URL
```
http://localhost:3000/api/v1
```

### Authentication
Protected endpoints expect a JWT access token in the `Authorization` header:
```
Authorization: Bearer <your-access-token>
```

### Endpoint Summary

#### Authentication
- `POST /auth/register` - Register a user
- `POST /auth/login` - Log in and receive tokens
- `POST /auth/refresh` - Refresh an access token
- `GET /auth/profile` - Get the current user profile
- `PUT /auth/profile` - Update the current user profile
- `POST /auth/change-password` - Change the current user's password
- `POST /auth/verify-email` - Mark the current user's email as verified
- `POST /auth/logout` - Log out the current user
- `GET /auth/validate` - Validate the current access token

#### Products
- `GET /products` - List products with pagination and filters
- `GET /products/search` - Search products
- `GET /products/category/:categoryId` - List products in a category
- `GET /products/:id` - Get product details
- `POST /products` - Create a product (admin only)
- `PUT /products/:id` - Update a product (admin only)
- `PATCH /products/:id/status` - Toggle product status (admin only)
- `DELETE /products/:id` - Delete a product (admin only)

#### Categories
- `GET /categories` - List categories
- `GET /categories/:id` - Get category details
- `GET /categories/:id/products` - Get a category with its products
- `GET /categories/:id/stats` - Get category statistics
- `POST /categories` - Create a category (admin only)
- `PUT /categories/:id` - Update a category (admin only)
- `PATCH /categories/:id/status` - Toggle category status (admin only)
- `DELETE /categories/:id` - Delete a category (admin only)

#### Shopping Cart
- `GET /cart` - Get cart contents
- `GET /cart/summary` - Get cart totals
- `GET /cart/count` - Get cart item count
- `GET /cart/validate` - Validate stock and availability
- `POST /cart` - Add an item to the cart
- `PUT /cart/:itemId` - Update cart item quantity
- `DELETE /cart/:itemId` - Remove an item from the cart
- `DELETE /cart` - Clear the cart
- `POST /cart/merge` - Merge guest cart items after login

#### Orders
- `POST /orders` - Create an order from the cart
- `GET /orders` - Get the current user's orders
- `GET /orders/recent` - Get recent orders
- `GET /orders/stats` - Get order statistics
- `GET /orders/:id` - Get order details
- `GET /orders/number/:orderNumber` - Get an order by order number
- `PUT /orders/:id` - Update allowed order fields
- `DELETE /orders/:id` - Cancel an order
- `GET /orders/:id/can-review` - Check whether an order can be reviewed
- `GET /orders/admin/all` - List all orders (admin only)
- `PATCH /orders/admin/:id/status` - Update order status (admin only)
- `PATCH /orders/admin/:id/payment-status` - Update payment status (admin only)

## 🗄️ Database Schema

### Core Tables
- **categories** - Product categories
- **products** - Product information, pricing, and stock
- **profiles** - User profiles designed to extend Supabase `auth.users`
- **cart_items** - Shopping cart items
- **orders** - Order information
- **order_items** - Order line items

### Multilingual Tables
- **supported_languages** - Enabled locales (`en`, `zh-TW`, `de`)
- **product_translations** - Localized product names, descriptions, and metadata
- **category_translations** - Localized category names, descriptions, and metadata

Migration files live in `migrations/`; the corresponding Drizzle schema lives in `src/models/schema.js`.

## 📁 Project Structure

```text
.
├── src/
│   ├── config/          # Environment, database, Drizzle, and Supabase configuration
│   ├── controllers/     # Request handlers for auth, products, cart, and orders
│   ├── middleware/      # Authentication, validation, i18n, and error handling
│   ├── models/          # Drizzle schema and data-access models
│   ├── routes/          # API and server-rendered web routes
│   ├── utils/           # JWT helpers
│   ├── views/           # EJS layouts, pages, and partials
│   └── index.js         # Express application entry point
├── migrations/          # SQL database migrations
├── seeds/               # Demo seed data
├── tests/               # Jest model and integration tests
├── scripts/             # Setup and test helper scripts
├── locales/             # i18n locale files
├── docker-compose.yml   # Local PostgreSQL/API services
├── Dockerfile           # Container image definition
└── .env.example         # Environment variable template
```

## 🧪 Testing

The tests use a real PostgreSQL database through Drizzle. Create a test database and provide a test `DATABASE_URL` before running them. `scripts/test.sh` can create a `.env.test` template, but you should review the database name and credentials before use.

```bash
# Create a test environment template
pnpm test:setup

# Run all tests
pnpm test

# Run only model or integration tests
pnpm test:unit
pnpm test:integration

# Generate a coverage report
pnpm test:coverage
```

## 🐳 Docker Notes

The [Compose file](docker-compose.yml) publishes the demo ports on loopback and reads JWT signing values from your local environment. Its PostgreSQL service uses public development credentials. Use this standalone database only for local experiments.

```bash
docker compose up -d postgres
docker compose down
```

Before relying on the full containerized API workflow, review the image build configuration: the repository is pnpm-based and contains `pnpm-lock.yaml`, while parts of the existing Docker/scripts setup still use npm. Treat the full `docker-compose up` workflow as experimental until that packaging mismatch is resolved.

## ⚠️ Current Implementation Gaps

This repository is useful as a starting point, but several inconsistencies should be resolved before treating it as a working end-to-end application:

- The SQL migrations model users as Supabase-compatible `profiles` rows backed by `auth.users`, while `src/models/users.js` expects a separate `users` table with password and email-verification columns.
- Several server-rendered routes reference EJS templates that are not present yet.
- The full Docker/helper-script workflow mixes pnpm and npm even though the repository lockfile is `pnpm-lock.yaml`.
- The static layout references `/js/app.js`, but no public JavaScript asset is currently included.
- Jest configuration is duplicated in `jest.config.js` and the `jest` key in `package.json`, so Jest exits before running tests until one source is selected or removed.
- ESLint currently reports missing imports in `src/models/categories.js` and `src/models/profiles.js`, along with existing unused-variable errors.

## 🌐 Internationalization

Locale files are stored in `locales/` for English, Traditional Chinese, and German. Database-backed product and category translations are defined in `migrations/003_multilingual_schema.sql` and seeded by `seeds/index.js`.

The server-rendered storefront routes are under development. Some route render targets do not yet have corresponding EJS templates, so the REST API is the primary interface; the schema gaps listed above still affect end-to-end behavior.

## 🚀 Deployment

1. Create a PostgreSQL database or Supabase project.
2. Configure the environment variables listed above.
3. Run database migrations in the target environment.
4. Start the app with `pnpm start` or containerize it after reviewing the Docker notes above.

For production use, replace the mock payment flow, review authentication/account lifecycle behavior, configure a real frontend origin for CORS, and add operational logging, monitoring, backups, and secret management.

## ❓ FAQ

### Is this production ready?
No. It is a demo/boilerplate project. Several production concerns are intentionally simplified, and some implementation gaps are documented in this README.

### Is Supabase required?
The current schema expects Supabase-compatible objects such as `auth.users`. A plain local PostgreSQL database can be used for experimentation, but the migrations and user model need reconciliation before local end-to-end development works consistently. `src/config/index.js` requires Supabase environment variables only in production, although future cleanup is needed to make usage consistent across the codebase.

### Where are the API routes defined?
API routes are mounted in `src/routes/index.js` under `/api/v1`. Server-rendered web routes are in `src/routes/web.js`.

### Can I use npm instead of pnpm?
The repository is standardized on pnpm and includes `pnpm-lock.yaml`. Some helper scripts and container configuration still reference npm, so pnpm is the recommended local workflow.

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project declares the MIT License in `package.json`. No separate `LICENSE` file is currently included in the repository.

## 📧 Support

For support and questions, please open an issue in the GitHub repository.
