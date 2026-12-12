# 電商 Demo API

[English](README.md) | [正體中文](README-zh.md) | [Deutsch](README-DE.md)

使用 Node.js、Express.js、PostgreSQL、Drizzle ORM 和 Supabase 建構的電商後端 API demo／boilerplate。此專案包含商品與分類管理、用戶認證、購物車、訂單管理、資料庫遷移、種子資料、測試，以及仍在完善中的多語系伺服器端渲染商店頁面。

此 repository 主要作為學習專案與 boilerplate，而非可直接上線的 production 電商平台。

## 🚀 功能特色

### 核心電商功能
- **商品管理**: CRUD 操作、分類、庫存追蹤
- **用戶認證**: 註冊、登入、refresh token、個人資料管理
- **購物車**: 新增/移除商品、數量管理
- **訂單管理**: 下單、訂單歷史、狀態追蹤
- **模擬支付狀態**: Demo 用途的模擬支付狀態處理
- **多語系內容**: 英文、正體中文、德文的翻譯資料表與 locale 檔

### 技術特色
- **RESTful API 設計**: `/api/v1` 下的版本化端點
- **Drizzle ORM**: 型別感知的 schema 定義與查詢工具
- **資料庫遷移**: 使用 node-pg-migrate 管理的 SQL migration 檔
- **身份驗證**: JWT 認證 middleware；schema 設計可搭配 Supabase
- **請求驗證**: 輸入驗證和清理
- **錯誤處理**: 集中式錯誤處理中間件
- **測試**: 使用 Jest 和 Supertest 的完整測試套件
- **模擬資料**: 內建測試資料供 demo 使用

## 🛠️ 技術棧

- **後端**: Node.js, Express.js
- **資料庫**: PostgreSQL (本機、自架或 Supabase)
- **ORM**: Drizzle ORM
- **身份驗證**: JWT，搭配 Supabase 相容的 schema 設計
- **測試**: Jest, Supertest
- **套件管理器**: pnpm
- **容器化**: Docker & Docker Compose
- **遷移工具**: node-pg-migrate

## 📦 快速開始

### 前置需求
- Node.js 16+（建議使用 Node.js 18 或更高版本）
- pnpm
- 執行內附遷移需要具備 Supabase Auth 結構的 PostgreSQL 資料庫

### 安裝

1. **複製專案**
   ```bash
   git clone https://github.com/tboydar/nodejs-express-supabase-api-boilerplate.git
   cd nodejs-express-supabase-api-boilerplate
   ```

2. **安裝相依套件**
   ```bash
   pnpm install
   ```

3. **環境設定**
   ```bash
   [ -f .env ] || cp .env.example .env
   ```

   在 [環境範本](.env.example) 的本機副本設定 `DATABASE_URL`，指向獨立的開發資料庫。請為 `JWT_SECRET` 與 `JWT_REFRESH_SECRET` 分別產生不同的隨機值。請勿將高權限金鑰提交至 Git 或提供給前端。

4. **確認資料庫結構**

   [第一份遷移](migrations/001_initial_schema.sql) 參照 `auth.users`。Compose 提供的一般 PostgreSQL 缺少這張表，[使用者模型](src/models/users.js) 另需 `users` 資料表。測試登入前請先確認這兩項差異。

5. **執行遷移並載入 demo 資料**
   ```bash
   pnpm migrate:up
   pnpm db:seed
   ```

6. **啟動開發伺服器**
   ```bash
   pnpm dev
   ```

健康檢查端點為 `http://localhost:3000/health`，API 掛載在 `http://localhost:3000/api/v1`。

### 升級舊版 Drizzle 快照

Drizzle ORM 0.45 搭配 Drizzle Kit 0.31。若曾用 Kit 0.20 在本機產生快照，請先備份 `drizzle/`，執行一次 `pnpm exec drizzle-kit up`，再執行 `pnpm db:generate`。新下載的專案可以略過快照升級。

使用 `pnpm migrate:up` 套用 [migrations/](migrations/) 的 SQL、存取政策與函式。`pnpm db:migrate` 則會對指定的資料庫執行 `drizzle-kit push`。請先在可丟棄的測試資料庫確認變更內容。

## 🔧 可用指令

```bash
# 開發
pnpm dev                    # 啟動開發伺服器
pnpm start                  # 啟動 production 伺服器

# 資料庫
pnpm migrate:up            # 執行資料庫遷移
pnpm migrate:down          # 復原上一個遷移
pnpm migrate:create        # 建立新的遷移
pnpm db:seed               # 載入模擬資料

# 測試
pnpm test                   # 執行所有測試
pnpm test:watch            # 監看模式執行測試
pnpm test:coverage         # 執行測試並產生覆蓋率報告

# 程式碼品質
pnpm lint                  # 執行 ESLint
pnpm lint:fix              # 修正 linting 問題
pnpm format                # 使用 Prettier 格式化程式碼

# Docker
docker-compose up          # 啟動 API + Postgres
docker-compose down        # 停止容器
```

## 📚 API 文件

### 基礎 URL
```
http://localhost:3000/api/v1
```

### 身份驗證
大部分端點需要身份驗證。在 Authorization header 中包含 JWT token：
```
Authorization: Bearer <your-jwt-token>
```

### 端點概覽

#### 商品
- `GET /products` - 商品列表 (支援分頁、篩選)
- `GET /products/:id` - 取得商品詳情
- `POST /products` - 建立商品 (僅管理員)
- `PUT /products/:id` - 更新商品 (僅管理員)
- `DELETE /products/:id` - 刪除商品 (僅管理員)

#### 分類
- `GET /categories` - 列出所有分類
- `GET /categories/:id/products` - 取得分類下的商品

#### 身份驗證
- `POST /auth/register` - 用戶註冊
- `POST /auth/login` - 用戶登入
- `GET /auth/profile` - 取得用戶資料
- `PUT /auth/profile` - 更新用戶資料

#### 購物車
- `GET /cart` - 取得購物車內容
- `POST /cart` - 新增商品到購物車
- `PUT /cart/:itemId` - 更新購物車商品數量
- `DELETE /cart/:itemId` - 從購物車移除商品

#### 訂單
- `POST /orders` - 建立新訂單
- `GET /orders` - 取得用戶訂單
- `GET /orders/:id` - 取得訂單詳情

## 🗄️ 資料庫架構

### 核心資料表
- **products** - 商品資訊、價格、庫存
- **categories** - 商品分類
- **profiles** - 用戶資料 (擴展 Supabase auth.users)
- **cart_items** - 購物車項目
- **orders** - 訂單資訊
- **order_items** - 訂單明細

## 📁 專案結構

```text
.
├── src/
│   ├── config/          # 環境、資料庫、Drizzle、Supabase 設定
│   ├── controllers/     # 認證、商品、購物車、訂單的 request handlers
│   ├── middleware/      # 認證、驗證、i18n、錯誤處理
│   ├── models/          # Drizzle schema 與資料存取模型
│   ├── routes/          # API 與伺服器端渲染頁面路由
│   ├── utils/           # JWT 工具
│   ├── views/           # EJS layouts、pages、partials
│   └── index.js         # Express 應用程式入口
├── migrations/          # SQL 資料庫遷移
├── seeds/               # Demo 種子資料
├── tests/               # Jest model 與 integration 測試
├── scripts/             # 安裝與測試輔助腳本
├── locales/             # i18n locale 檔
├── docker-compose.yml   # 本機 PostgreSQL/API 服務
├── Dockerfile           # 容器映像定義
└── .env.example         # 環境變數範本
```

## 🐳 Docker 說明

只啟動 PostgreSQL 服務可用於實驗，或在下方所述 schema 不一致修正後用於開發：

```bash
docker compose up -d postgres
docker compose down
```

目前 repository 以 pnpm 為主並包含 `pnpm-lock.yaml`，但部分 Docker／helper scripts 仍使用 npm；在修正這個套件管理不一致前，完整的 `docker-compose up` API 工作流程應視為實驗性。

## ⚠️ 目前已知的實作缺口

此 repository 可作為起點，但要視為可端到端運作的應用程式前，仍需先處理這些不一致：

- SQL migrations 採用 Supabase 相容的 `profiles`／`auth.users` 設計，但 `src/models/users.js` 預期另有包含密碼與 email 驗證欄位的 `users` 資料表。
- 部分伺服器端渲染路由參照尚未存在的 EJS templates。
- 完整 Docker／helper-script 流程混用 pnpm 與 npm，但 repository 的 lockfile 是 `pnpm-lock.yaml`。
- 版面 layout 參照 `/js/app.js`，但 repository 目前未包含對應的 public JavaScript asset。
- Jest 設定同時存在於 `jest.config.js` 與 `package.json` 的 `jest` key，因此 Jest 在執行測試前就會停止；需先選定或移除其中一個設定來源。
- ESLint 目前回報 `src/models/categories.js` 與 `src/models/profiles.js` 缺少 imports，並存在其他 unused-variable 錯誤。

## 🧪 測試

測試會透過 Drizzle 連接真實 PostgreSQL 資料庫。執行前請先建立測試資料庫並設定測試用 `DATABASE_URL`。

執行完整測試套件：
```bash
pnpm test
```

開發時執行監看模式測試：
```bash
pnpm test:watch
```

產生測試覆蓋率報告：
```bash
pnpm test:coverage
```

## 🚀 部署

### 環境變數
```bash
# 資料庫
DATABASE_URL=postgresql://username:password@localhost:5432/database

# Supabase
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key

# JWT
JWT_SECRET=
JWT_REFRESH_SECRET=

# 應用程式
PORT=3000
NODE_ENV=production
```

### 生產環境部署
1. 設定您的 Supabase 專案
2. 配置環境變數
3. 執行資料庫遷移
4. 使用您偏好的平台部署 (Vercel, Railway 等)

## 🤝 貢獻

1. Fork 此 repository
2. 建立您的功能分支 (`git checkout -b feature/amazing-feature`)
3. 提交您的變更 (`git commit -m 'Add some amazing feature'`)
4. 推送到分支 (`git push origin feature/amazing-feature`)
5. 開啟 Pull Request

## 📝 授權

此專案在 `package.json` 中宣告採用 MIT 授權；目前 repository 尚未包含獨立的 `LICENSE` 檔案。

## 📧 支援

如需支援和問題，請在 GitHub repository 中開啟 issue。

---

**注意**: 這是一個使用模擬資料的 demo 應用程式。生產環境使用時，請實作適當的支付處理、安全措施和資料驗證。