# Mahle Inventory Management System

A professional full-stack inventory management system for Mahle automotive manufacturing units with sophisticated multi-tenant architecture, role-based access control, and comprehensive production tracking.

**System Status:** Production-Ready | **Architecture:** MVC Pattern | **Database:** PostgreSQL | **API Style:** REST

## 🏗️ Architecture Overview

### System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                            Frontend Layer (React)                        │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │ React 18 + Vite (Port 3000)                                      │   │
│  │ ├─ AuthContext (Global State Management)                         │   │
│  │ ├─ Components (UI + Feature Components)                          │   │
│  │ │  ├─ ProtectedRoute (Route Guards)                              │   │
│  │ │  ├─ User Dashboard (Products, Batches, Reports)                │   │
│  │ │  └─ Admin Dashboard (Users, Units, Templates)                  │   │
│  │ └─ Custom Hooks (useProducts, useBatches, useReports)            │   │
│  └──────────────────────────────────────────────────────────────────┘   │
│                                 │                                        │
│                    JWT Token (localStorage)                             │
│                                 │                                        │
│                  Axios (axios.create + Interceptors)                    │
└─────────────────────────────────────────────────────────────────────────┘
                                   │
                      ┌────────────┴────────────┐
                      │  HTTP/REST API         │
                      │  Base: /api            │
                      │  Port: 5000            │
                      └────────────┬────────────┘
                                   │
┌─────────────────────────────────────────────────────────────────────────┐
│                          Backend Layer (Express)                        │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │ Node.js + Express.js (MVC Architecture)                          │   │
│  │ ┌──────────────────────────────────────────────────────────────┐ │   │
│  │ │ Routes Layer                                                │ │   │
│  │ │ ├─ authRoutes.js → /api/auth                               │ │   │
│  │ │ ├─ userRoutes.js → /api/users                              │ │   │
│  │ │ ├─ productRoutes.js → /api/products                        │ │   │
│  │ │ ├─ batchRoutes.js → /api/batches                           │ │   │
│  │ │ ├─ productionPlanRoutes.js → /api/production-plans         │ │   │
│  │ │ ├─ unitRoutes.js → /api/units                              │ │   │
│  │ │ ├─ templateRoutes.js → /api/templates                      │ │   │
│  │ │ └─ tierRoutes.js → /api/tiers                              │ │   │
│  │ └──────────────────────────────────────────────────────────────┘ │   │
│  │                            ↓                                      │   │
│  │ ┌──────────────────────────────────────────────────────────────┐ │   │
│  │ │ Middleware Stack                                            │ │   │
│  │ │ ├─ authenticate (JWT verification)                         │ │   │
│  │ │ ├─ authorizeAdmin (Admin-only check)                       │ │   │
│  │ │ ├─ authorizeUser (Role check)                              │ │   │
│  │ │ ├─ checkPermission (RBAC + ABAC)                           │ │   │
│  │ │ └─ errorHandler (Error formatting)                         │ │   │
│  │ └──────────────────────────────────────────────────────────────┘ │   │
│  │                            ↓                                      │   │
│  │ ┌──────────────────────────────────────────────────────────────┐ │   │
│  │ │ Controllers (Business Logic - 8 Controllers)               │ │   │
│  │ │ ├─ authController                                          │ │   │
│  │ │ ├─ userController                                          │ │   │
│  │ │ ├─ productController                                       │ │   │
│  │ │ ├─ batchController                                         │ │   │
│  │ │ ├─ productionPlanController                                │ │   │
│  │ │ ├─ unitController                                          │ │   │
│  │ │ ├─ templateController                                      │ │   │
│  │ │ └─ tierController                                          │ │   │
│  │ └──────────────────────────────────────────────────────────────┘ │   │
│  │                            ↓                                      │   │
│  │ ┌──────────────────────────────────────────────────────────────┐ │   │
│  │ │ Models (Data Access Layer - 8 Models)                      │ │   │
│  │ │ ├─ User.js (Permissions, Auth, Queries)                   │ │   │
│  │ │ ├─ Product.js (CRUD, Components, Transactions)            │ │   │
│  │ │ ├─ Batch.js (Creation, Statistics, Aggregations)          │ │   │
│  │ │ ├─ ProductionPlan.js (Upsert, Progress Tracking)          │ │   │
│  │ │ ├─ ProductComponent.js (Fractiles, Cells, Tiers)          │ │   │
│  │ │ ├─ ComponentTemplate.js (Hierarchy Templates)             │ │   │
│  │ │ ├─ Unit.js (Unit Management)                              │ │   │
│  │ │ └─ Tier.js (Tier Hierarchy)                               │ │   │
│  │ └──────────────────────────────────────────────────────────────┘ │   │
│  │                            ↓                                      │   │
│  │ ┌──────────────────────────────────────────────────────────────┐ │   │
│  │ │ Database Connection (pg Pool)                              │ │   │
│  │ │ ├─ Connection Pooling (Default: 10 connections)           │ │   │
│  │ │ ├─ Transaction Support (ACID Operations)                  │ │   │
│  │ │ └─ Error Handling (PostgreSQL Specific)                   │ │   │
│  │ └──────────────────────────────────────────────────────────────┘ │   │
│  └──────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
                                   │
┌─────────────────────────────────────────────────────────────────────────┐
│                    Database Layer (PostgreSQL)                          │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │ Core Tables (13 Tables)                                         │   │
│  │ ├─ users (Authentication & Authorization)                      │   │
│  │ ├─ units (Manufacturing Facilities)                            │   │
│  │ ├─ products (Manufacturing Products)                           │   │
│  │ ├─ product_fractiles (Component Level 1)                       │   │
│  │ ├─ product_cells (Component Level 2)                           │   │
│  │ ├─ product_tiers (Component Level 3)                           │   │
│  │ ├─ batches (Production Records)                                │   │
│  │ ├─ production_plans (Production Targets)                       │   │
│  │ ├─ fractile_templates (Reusable Templates L1)                  │   │
│  │ ├─ cell_templates (Reusable Templates L2)                      │   │
│  │ ├─ tier_templates (Reusable Templates L3)                      │   │
│  │ └─ Indexes & Functions (Performance Optimization)              │   │
│  └──────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
```

### Data Flow Architecture

```
User Action (Frontend)
    ↓
React Component
    ↓
API Call (Axios with JWT interceptor)
    ↓
Express Route Handler
    ↓
Middleware Stack:
├─ authenticate (Verify JWT)
├─ authorizeRole (Check Admin/User)
└─ checkPermission (Verify CRUD permissions)
    ↓
Controller (Business Logic)
    ↓
Model (Database Query)
    ↓
PostgreSQL Query
    ↓
Response Formatter
    ↓
Frontend State Update (Context/Hooks)
    ↓
UI Re-render
```

## 🚀 Features

### Admin Features

- ✅ Create, block, and delete users
- ✅ Assign users to specific manufacturing units (5 units)
- ✅ Set granular permissions (create, read, update, delete)
- ✅ View all users and their activities
- ✅ Monitor all batches across all units

### User Features

- ✅ CRUD operations for products (coolers, radiators, pumps, fuel tanks, etc.)
- ✅ Product contains: fractiles, cells, and tiers
- ✅ Record and track 1-hour production batches
- ✅ View batch history for their unit only
- ✅ Unit-specific product management

### Technical Stack

- **Backend**: Node.js, Express.js (MVC Architecture)
- **Database**: PostgreSQL
- **Frontend**: React, Vite
- **UI**: shadcn/ui, Tailwind CSS
- **Notifications**: react-toastify
- **Authentication**: JWT

## 📋 Prerequisites

- Node.js (v16 or higher)
- PostgreSQL (v12 or higher)
- npm or yarn

## 🛠️ Installation

### 1. Database Setup

```bash
# Create PostgreSQL database
createdb mahle_inventory

# Or using psql
psql -U postgres
CREATE DATABASE mahle_inventory;
\q

# Run the SQL schema
cd backend
psql -U postgres -d mahle_inventory -f config/database.sql
```

### 2. Backend Setup

```bash
cd backend

# Install dependencies
npm install

# Update .env file with your database credentials
# Edit backend/.env and update:
# DB_USER=your_postgres_username
# DB_PASSWORD=your_postgres_password

# Start backend server
npm run dev
```

Backend will run on `http://localhost:5000`

### 3. Frontend Setup

```bash
cd frontend

# Install dependencies
npm install

# Start frontend development server
npm run dev
```

Frontend will run on `http://localhost:3000`

## 🔑 Default Login Credentials

### Admin Account

- **Email**: admin@mahle.com
- **Password**: admin123

### Test User Account (Create via Admin Dashboard)

- Admin can create users with custom credentials

## 🏭 Manufacturing Units

The system comes with 5 pre-configured units:

1. **Unit Alpha** (U-ALPHA) - Cooling systems
2. **Unit Beta** (U-BETA) - Radiators
3. **Unit Gamma** (U-GAMMA) - Pumps
4. **Unit Delta** (U-DELTA) - Fuel tanks
5. **Unit Epsilon** (U-EPSILON) - Multi-purpose

## 📊 Database Schema

### Tables

- `users` - Admin and unit users
- `units` - Manufacturing units
- `products` - Products with fractiles, cells, tiers
- `batches` - 1-hour production batches

## 🎨 Product Types

- Coolers
- Radiators
- Pumps
- Fuel Tanks
- Other

## 🔐 Permissions System

Users can be assigned these permissions:

- **Create**: Add new products and batches
- **Read**: View products and batches (always enabled)
- **Update**: Modify existing products and batches
- **Delete**: Remove products and batches

## 📱 Features Overview

### Admin Dashboard

- User management interface
- Create users with email and password
- Assign units and permissions
- Block/unblock users
- Delete users
- View all system activities

### User Dashboard

- Product management (CRUD based on permissions)
- Batch recording and tracking
- Unit-specific data isolation
- Real-time statistics
- Production monitoring

## 🚦 Complete Routing Mechanism & API Endpoints

### Routing Architecture Overview

```javascript
// Entry Point: server.js
Express App
  ├─ Middleware Stack
  │  ├─ Body Parser (JSON)
  │  ├─ CORS Configuration
  │  └─ Custom Middleware
  │
  └─ Route Registration
     ├─ /api/auth → authRoutes.js
     ├─ /api/users → userRoutes.js (Admin)
     ├─ /api/products → productRoutes.js
     ├─ /api/batches → batchRoutes.js
     ├─ /api/production-plans → productionPlanRoutes.js
     ├─ /api/units → unitRoutes.js (Admin)
     ├─ /api/templates → templateRoutes.js
     └─ /api/tiers → tierRoutes.js
```

### Authentication Routes (`/api/auth`)

**Route Definition:** `backend/routes/authRoutes.js`

| HTTP | Path | Middleware | Controller | Purpose |
|------|------|-----------|-----------|---------|
| `POST` | `/login` | None (Public) | `AuthController.login()` | User authentication, returns JWT token |
| `GET` | `/profile` | `authenticate` | `AuthController.getProfile()` | Get current user profile |
| `PUT` | `/change-password` | `authenticate` | `AuthController.changePassword()` | Change user password |

**Request/Response Examples:**

```javascript
// POST /api/auth/login
Request: { email: "user@mahle.com", password: "password123" }
Response: { success: true, data: { user: {...}, token: "eyJhbGc..." } }

// GET /api/auth/profile
Request: Headers: { Authorization: "Bearer {token}" }
Response: { success: true, data: { id, email, role, unit_id, permissions } }

// PUT /api/auth/change-password
Request: { currentPassword: "old", newPassword: "new" }
Response: { success: true, message: "Password changed successfully" }
```

---

### User Management Routes (`/api/users`) - Admin Only

**Route Definition:** `backend/routes/userRoutes.js`

All endpoints require: `authenticate` + `authorizeAdmin` middleware

| HTTP | Path | Controller | Purpose |
|------|------|-----------|---------|
| `POST` | `/` | `UserController.createUser()` | Create new user with permissions |
| `GET` | `/` | `UserController.getAllUsers()` | List all users (filterable) |
| `GET` | `/:id` | `UserController.getUserById()` | Get user by ID |
| `GET` | `/unit/:unitId` | `UserController.getUsersByUnit()` | Get users in specific unit |
| `PUT` | `/:id` | `UserController.updateUser()` | Update user details/permissions |
| `PATCH` | `/:id/status` | `UserController.toggleUserStatus()` | Block/unblock user |
| `DELETE` | `/:id` | `UserController.deleteUser()` | Delete user (not admin) |

**Request Parameters:**
```javascript
// GET /api/users?unit_id=1&role=user&status=active&search=john
Query Params: unit_id, role, status, search, limit, offset

// POST /api/users
Body: {
  email, password, name, unit_id, role,
  permissions: { create, read, update, delete, resources: {...} }
}
```

---

### Product Management Routes (`/api/products`)

**Route Definition:** `backend/routes/productRoutes.js`

| HTTP | Path | Middleware | Controller | Purpose |
|------|------|-----------|-----------|---------|
| `GET` | `/types` | `authenticate` | `ProductController.getProductTypes()` | Get product type enum |
| `GET` | `/` | `authenticate` | `ProductController.getAllProducts()` | List products (unit-filtered for users) |
| `GET` | `/unit/:unitId` | `authenticate` | `ProductController.getProductsByUnit()` | Get products for specific unit |
| `GET` | `/:id` | `authenticate` | `ProductController.getProductById()` | Get product with components |
| `GET` | `/:id/components` | `authenticate` | `ProductController.getProductComponents()` | Get fractiles, cells, tiers |
| `POST` | `/` | `authenticate, checkPermission('create','product')` | `ProductController.createProduct()` | Create product with components |
| `PUT` | `/:id` | `authenticate, checkPermission('update','product')` | `ProductController.updateProduct()` | Update product & components |
| `DELETE` | `/:id` | `authenticate, checkPermission('delete','product')` | `ProductController.deleteProduct()` | Delete product (cascades) |
| `POST` | `/:id/fractiles` | `authenticate, checkPermission('create','product')` | `ProductController.addFractile()` | Add fractile component |
| `POST` | `/:id/cells` | `authenticate, checkPermission('create','product')` | `ProductController.addCell()` | Add cell component |
| `POST` | `/:id/tiers` | `authenticate, checkPermission('create','product')` | `ProductController.addTier()` | Add tier component |

**Query Parameters:**
```javascript
GET /api/products?type=coolers&search=cooling&unit_id=1&with_components=true
```

---

### Batch Management Routes (`/api/batches`)

**Route Definition:** `backend/routes/batchRoutes.js`

| HTTP | Path | Middleware | Controller | Purpose |
|------|------|-----------|-----------|---------|
| `GET` | `/` | `authenticate` | `BatchController.getAllBatches()` | List batches (extensive filters) |
| `GET` | `/:id` | `authenticate` | `BatchController.getBatchById()` | Get batch details |
| `GET` | `/unit/:unitId` | `authenticate` | `BatchController.getBatchesByUnit()` | Get unit batches (limit: 50) |
| `GET` | `/unit/:unitId/statistics` | `authenticate` | `BatchController.getBatchStatistics()` | Get shift-wise statistics |
| `GET` | `/product/:productId/shift/:shift/used-slots` | `authenticate` | `BatchController.getUsedTimeSlots()` | Get occupied time slots |
| `GET` | `/product/:productId/shift/:shift/next-batch` | `authenticate` | `BatchController.getNextBatchInShift()` | Get next batch number |
| `POST` | `/` | `authenticate, checkPermission('create','batch')` | `BatchController.createBatch()` | Create single batch |
| `POST` | `/bulk` | `authenticate, checkPermission('create','batch')` | `BatchController.createBatchesBulk()` | Bulk create (with dedup) |
| `PUT` | `/:id` | `authenticate, checkPermission('update','batch')` | `BatchController.updateBatch()` | Update batch |
| `DELETE` | `/:id` | `authenticate, checkPermission('delete','batch')` | `BatchController.deleteBatch()` | Delete batch |

**Complex Filtering:**
```javascript
GET /api/batches?product_id=1&shift=morning&batch_date=2024-05-21
    &fractile_id=1&cell_id=2&tier_id=3&status=completed&include_hierarchy=true
```

---

### Production Planning Routes (`/api/production-plans`)

**Route Definition:** `backend/routes/productionPlanRoutes.js`

| HTTP | Path | Middleware | Controller | Purpose |
|------|------|-----------|-----------|---------|
| `GET` | `/` | `authenticate, checkPermission('read','planning')` | `ProductionPlanController.getAllPlans()` | List production plans |
| `GET` | `/progress` | `authenticate, checkPermission('read','planning')` | `ProductionPlanController.getTargetProgress()` | Get actual vs target |
| `POST` | `/` | `authenticate, checkPermission('create','planning')` | `ProductionPlanController.createOrUpdatePlan()` | Upsert plan (unique key) |
| `PUT` | `/:id` | `authenticate, checkPermission('update','planning')` | `ProductionPlanController.updatePlan()` | Update plan |
| `DELETE` | `/:id` | `authenticate, checkPermission('delete','planning')` | `ProductionPlanController.deletePlan()` | Delete plan |

---

### Unit Management Routes (`/api/units`) - Admin Only

**Route Definition:** `backend/routes/unitRoutes.js`

| HTTP | Path | Middleware | Controller | Purpose |
|------|------|-----------|-----------|---------|
| `GET` | `/` | `authenticate` | `UnitController.getAllUnits()` | List all units with counts |
| `GET` | `/:id` | `authenticate` | `UnitController.getUnitById()` | Get unit by ID |
| `POST` | `/` | `authenticate, authorizeAdmin` | `UnitController.createUnit()` | Create unit (admin only) |
| `PUT` | `/:id` | `authenticate, authorizeAdmin` | `UnitController.updateUnit()` | Update unit (admin only) |
| `DELETE` | `/:id` | `authenticate, authorizeAdmin` | `UnitController.deleteUnit()` | Delete unit (admin only) |

---

### Template Management Routes (`/api/templates`)

**Route Definition:** `backend/routes/templateRoutes.js`

| HTTP | Path | Middleware | Controller | Purpose |
|------|------|-----------|-----------|---------|
| `GET` | `/:type` | `authenticate` | `TemplateController.listTemplates()` | List templates (fractiles/cells/tiers) |
| `POST` | `/:type` | `authenticate, checkPermission('create',resource)` | `TemplateController.createTemplate()` | Create template |
| `PUT` | `/:type/:id` | `authenticate, checkPermission('update',resource)` | `TemplateController.updateTemplate()` | Update template |
| `DELETE` | `/:type/:id` | `authenticate, checkPermission('delete',resource)` | `TemplateController.deleteTemplate()` | Delete template |
| `GET` | `/tiers/:id/hierarchy` | `authenticate` | `TemplateController.getTierHierarchy()` | Get tier hierarchy path |

---

### Tier Details Routes (`/api/tiers`)

**Route Definition:** `backend/routes/tierRoutes.js`

| HTTP | Path | Middleware | Controller | Purpose |
|------|------|-----------|-----------|---------|
| `GET` | `/:tierId/details` | `authenticate` | `TierController.getTierDetails()` | Get tier with hierarchy |

---

## 🔐 Middleware Chain & Authorization Flow

### Middleware Stack Order

```javascript
// server.js middleware setup
app.use(express.json()); // Parse JSON body
app.use(cors()); // CORS handling
app.use(customLogger); // Optional logging

// Route-specific middleware applied in this order:
1. authenticate (JWT verification + user validation)
   ↓
2. authorizeAdmin OR authorizeUser (Role check)
   ↓
3. checkPermission(action, resource) (Fine-grained RBAC/ABAC)
   ↓
4. Route Handler (Controller method)
   ↓
5. errorHandler (Catches and formats errors)
```

### Authentication Middleware (`authenticate`)

**Location:** `backend/middleware/auth.js`

```javascript
/**
 * Flow:
 * 1. Extract JWT from Authorization: Bearer <token>
 * 2. Verify token signature using JWT_SECRET
 * 3. Check token expiry (24 hours)
 * 4. Query database to validate user exists
 * 5. Check user status is not 'blocked'
 * 6. Attach full user object to req.user
 * 7. Normalize resource names for consistency
 */
authenticate(req, res, next)
  ├─ Extract token from header
  ├─ Verify JWT signature
  ├─ Query User model
  ├─ Validate user status
  └─ Attach req.user and call next()
```

### Permission Checking Middleware (`checkPermission`)

**Location:** `backend/middleware/auth.js`

```javascript
/**
 * Hierarchy:
 * 1. Admin → Always allowed (bypass all checks)
 * 2. Check resource-specific permission
 * 3. Fallback to global permission
 * 4. Deny access if not allowed
 */
checkPermission(action, resourceResolver)(req, res, next)
  ├─ Check if admin (yes → allow)
  ├─ Normalize resource name (aliases)
  ├─ Check userPermissions.resources[resource][action]
  ├─ Fallback to userPermissions[action]
  └─ If denied → 403 Forbidden
```

### Resource Aliases for Permission Normalization

```javascript
product → product
fracticl, fractile, fractiles → fracticle
tier, tiers → tier
cell, cells → cells
batch, batches → batch
planning, production_planning, production_plans → planning
```

---

## 📦 Backend Module Details

### Backend Folder Structure

```
backend/
├── config/
│   ├── database.js              # PostgreSQL Pool initialization
│   └── database.sql             # SQL schema, tables, functions, triggers
│
├── controllers/                 # Business Logic Layer (8 Controllers)
│   ├── authController.js        # Login, profile, change password
│   ├── userController.js        # User CRUD, permissions, status
│   ├── productController.js     # Product CRUD, components
│   ├── batchController.js       # Batch creation, statistics, aggregations
│   ├── productionPlanController.js # Production targets, progress tracking
│   ├── unitController.js        # Unit CRUD, counts
│   ├── templateController.js    # Template hierarchy management
│   └── tierController.js        # Tier hierarchy queries
│
├── models/                      # Data Access Layer (8 Models)
│   ├── User.js                  # User queries, permission handling
│   ├── Product.js               # Product operations, transactions
│   ├── Batch.js                 # Batch operations, deduplication
│   ├── ProductionPlan.js        # Plan upsert, progress queries
│   ├── ProductComponent.js      # Fractiles, cells, tiers CRUD
│   ├── ComponentTemplate.js     # Template hierarchy
│   ├── Unit.js                  # Unit queries with counts
│   └── Tier.js                  # Tier hierarchy lookup
│
├── middleware/
│   ├── auth.js                  # JWT verification, permission checking
│   └── errorHandler.js          # Error formatting, HTTP status mapping
│
├── routes/                      # API Route Definitions (8 Route Files)
│   ├── authRoutes.js            # /api/auth endpoints
│   ├── userRoutes.js            # /api/users endpoints
│   ├── productRoutes.js         # /api/products endpoints
│   ├── batchRoutes.js           # /api/batches endpoints
│   ├── productionPlanRoutes.js  # /api/production-plans endpoints
│   ├── unitRoutes.js            # /api/units endpoints
│   ├── templateRoutes.js        # /api/templates endpoints
│   └── tierRoutes.js            # /api/tiers endpoints
│
├── server.js                    # Express app setup, middleware config
├── init-db.js                   # Database initialization script
├── package.json                 # Dependencies: express, pg, jwt, bcrypt
└── .env                         # Environment variables
```

### Controller Functions Breakdown

#### **AuthController** (`controllers/authController.js`)

```javascript
// login(email, password) → JWT token
// Validates credentials
// Returns user object & 24h JWT token
// Crypto: bcrypt password comparison

// getProfile() → Current user data
// Returns authenticated user with permissions

// changePassword(currentPassword, newPassword)
// Validates current password
// Updates with bcrypt hashing
```

#### **UserController** (`controllers/userController.js`)

```javascript
// createUser(email, password, name, unit_id, role, permissions)
// Admin only operation
// Generates bcrypt hash for password

// getAllUsers(filters) → Array of users
// Supports: unit_id, role, status, search

// updateUser(id, updates)
// Updates email, name, unit, permissions, password

// toggleUserStatus(id, status)
// Block/unblock user (not admin)

// deleteUser(id)
// Cascade deletes user (not admin)
```

#### **ProductController** (`controllers/productController.js`)

```javascript
// createProduct(name, type, unit_id, description, components)
// Transaction: Create product + fractiles + cells + tiers
// Ensures atomic operation

// getAllProducts(filters) → Array with components
// Filters: type, search, unit_id, with_components

// updateProduct(id, updates)
// Transaction: Update product + replace components

// deleteProduct(id)
// Cascade: Delete product, components, related batches
```

#### **BatchController** (`controllers/batchController.js`) - Most Complex

```javascript
// createBatch(product_id, quantity, shift, start_time, end_time)
// Unique constraint: (product_id, shift, batch_date, start_time)

// createBatchesBulk(batches array)
// Deduplication: Skip if already exists
// Bulk insert for performance

// getAllBatches(filters) → Complex query
// Filters: product, shift, date, fractile, cell, tier, status
// Includes hierarchy: STRING_AGG joins for component names

// getBatchStatistics(unit_id, start_date, end_date)
// Aggregation: GROUP BY shift
// Returns: total_batches, total_quantity, avg_quantity per shift

// getUsedTimeSlots(product_id, shift, batch_date)
// Returns: Already occupied time slots
```

#### **ProductionPlanController** (`controllers/productionPlanController.js`)

```javascript
// createOrUpdatePlan(unit_id, product_id, shift, target_quantity)
// Upsert operation with unique key
// Unique: (unit_id, product_id, shift, plan_date, slot_key)

// getTargetProgress(filters) → Array
// Returns: plan_id, target_quantity, actual_quantity, progress_percentage

// updatePlan(id, target_quantity, notes)

// deletePlan(id)
```

#### **UnitController** (`controllers/unitController.js`)

```javascript
// getAllUnits() → Array with counts
// Computed: user_count, product_count

// createUnit(name, code, description, location)
// name & code must be unique

// updateUnit(id, updates)

// deleteUnit(id)
// Only if no users/products assigned
```

#### **TemplateController** (`controllers/templateController.js`)

```javascript
// listTemplates(type, parent_id)
// type: 'fractiles', 'cells', 'tiers'

// createTemplate(type, name, parent_id)
// Admin only

// getTierHierarchy(tierId)
// Returns: Complete Fractile→Cell→Tier path
```

#### **TierController** (`controllers/tierController.js`)

```javascript
// getTierDetails(tierId) → Hierarchy details
// Joins: product_tiers → product_cells → product_fractiles
```

---

## 📊 Model Functions Breakdown

#### **User Model** (`models/User.js`)

```javascript
// create(email, password, name, unit_id, role, permissions)
// Bcrypt hash password before storing

// findById(id) / findByEmail(email) / findAll()
// Permission parsing included

// update(id, data)
// Update password with bcrypt hashing

// hasPermission(permission, resource, user)
// Hierarchical check:
// 1. Check resource-specific permission
// 2. Fallback to global permission
// 3. Return boolean

// permissionsToObject(permissionString) / permissionsToStorage(object)
// Convert between storage and application formats
```

#### **Product Model** (`models/Product.js`)

```javascript
// create(name, type, unit_id, description, components)
// TRANSACTION:
// 1. Insert product
// 2. Insert fractiles
// 3. Insert cells
// 4. Insert tiers
// 5. COMMIT or ROLLBACK

// findById(id) / findAll(filters) / findByUnit(unitId)

// update(id, updates)
// TRANSACTION: Replace all components

// delete(id)
// Cascade delete components & batches
```

#### **Batch Model** (`models/Batch.js`)

```javascript
// create(product_id, quantity, shift, times, notes)
// Unique constraint prevents duplicates

// createBulk(batchesArray)
// Deduplication logic:
// 1. Filter out existing batches
// 2. Bulk insert remaining
// 3. Return created + skipped count

// getAllBatches(filters)
// Complex SQL:
// - JOIN with products
// - LEFT JOIN with components (STRING_AGG)
// - WHERE with multiple filter conditions
// - ORDER BY date DESC, shift, start_time

// getUnitStatistics(unit_id, start_date, end_date)
// GROUP BY shift, COUNT & SUM aggregations

// getNextBatchInShift(product_id, shift, date)
// Returns: MAX(batch_in_shift) + 1
```

#### **ProductionPlan Model** (`models/ProductionPlan.js`)

```javascript
// upsert(unit_id, product_id, shift, plan_date, slot_key, target_quantity)
// ON CONFLICT DO UPDATE pattern

// findAll(filters) / findById(id)

// getTargetProgress(filters)
// SUBQUERY: JOIN with batches, aggregate actuals
```

#### **ProductComponent Model** (`models/ProductComponent.js`)

```javascript
// createFractile(product_id, name, count)
// createCell(product_id, name, count)
// createTier(product_id, name, count)

// createFractiles/createCells/createTiers(arrays)
// Bulk operations

// getAllComponentsByProduct(product_id)
// Returns: { fractiles, cells, tiers }

// replaceAllComponents(product_id, components)
// TRANSACTION:
// 1. Delete all existing
// 2. Insert new components
```

#### **ComponentTemplate Model** (`models/ComponentTemplate.js`)

```javascript
// list(type, parentId)
// Get fractiles, cells, or tiers

// create(type, name, parentId)

// getTierHierarchy(tierId)
// JOINS: Traces complete hierarchy path
```

---

## 🛠️ Configuration & Setup



### Backend Environment Variables

```env
PORT=5000
DB_HOST=localhost
DB_PORT=5432
DB_NAME=mahle_inventory
DB_USER=postgres
DB_PASSWORD=your_password
JWT_SECRET=your_jwt_secret
NODE_ENV=development
```

### Frontend Environment Variables

```env
VITE_API_URL=http://localhost:5000/api
```

### Backend Environment Variables

```env
# PostgreSQL Database Connection
DB_HOST=localhost              # PostgreSQL server hostname
DB_PORT=5432                   # PostgreSQL port number
DB_NAME=mahle_ims              # Database name
DB_USER=postgres               # Database username
DB_PASSWORD=your_password      # Database password

# Express Server
PORT=5000                      # Backend server port
NODE_ENV=development           # Environment: development|production

# JWT Authentication
JWT_SECRET=your_secret_key_here # Secret key for JWT signing/verification
```

### Frontend Environment Variables

```env
VITE_API_URL=http://localhost:5000/api  # Backend API base URL
```

---

## 🏗️ Complete Project Structure

```
mahle-inventory-system/
│
├── backend/                          # Node.js + Express Backend
│   ├── config/
│   │   ├── database.js               # PostgreSQL connection pool setup
│   │   │   └─ Pool configuration with 10 max connections
│   │   │   └─ Error handling & event listeners
│   │   │
│   │   └── database.sql              # SQL Schema Definition
│   │       ├─ 13 tables with relationships
│   │       ├─ Indexes for query optimization
│   │       ├─ PostgreSQL functions (aggregations)
│   │       ├─ Triggers (auto-update timestamps)
│   │       └─ Sample data (5 units + 1 admin)
│   │
│   ├── controllers/                  # Business Logic Layer
│   │   ├── authController.js
│   │   │   ├─ login(email, password) → JWT + user
│   │   │   ├─ getProfile() → current user
│   │   │   └─ changePassword(currentPwd, newPwd)
│   │   │
│   │   ├── userController.js
│   │   │   ├─ createUser() → admin only
│   │   │   ├─ getAllUsers(filters) → unit, role, status
│   │   │   ├─ updateUser(id, data) → all fields + permissions
│   │   │   ├─ toggleUserStatus(id, status) → block/unblock
│   │   │   ├─ deleteUser(id) → cascade delete
│   │   │   └─ getUsersByUnit(unitId)
│   │   │
│   │   ├── productController.js
│   │   │   ├─ createProduct() → TRANSACTION: product + components
│   │   │   ├─ getAllProducts(filters) → type, search, unit
│   │   │   ├─ getProductById(id) → with all components
│   │   │   ├─ updateProduct() → TRANSACTION: replace components
│   │   │   ├─ deleteProduct() → CASCADE delete
│   │   │   ├─ getProductTypes() → enum values
│   │   │   └─ getProductComponents(id)
│   │   │
│   │   ├── batchController.js        # Most complex controller
│   │   │   ├─ createBatch() → unique constraint check
│   │   │   ├─ createBatchesBulk() → deduplication logic
│   │   │   ├─ getAllBatches(filters) → extensive filtering
│   │   │   ├─ getBatchStatistics() → GROUP BY shift, SUM, COUNT
│   │   │   ├─ getUsedTimeSlots() → occupied slots for product
│   │   │   ├─ getNextBatchInShift() → batch numbering
│   │   │   └─ updateBatch(), deleteBatch()
│   │   │
│   │   ├── productionPlanController.js
│   │   │   ├─ createOrUpdatePlan() → upsert with unique key
│   │   │   ├─ getAllPlans(filters) → product, shift, date range
│   │   │   ├─ getTargetProgress() → actual vs target comparison
│   │   │   ├─ updatePlan(), deletePlan()
│   │   │   └─ Progress percentage calculation
│   │   │
│   │   ├── unitController.js
│   │   │   ├─ getAllUnits() → with user & product counts
│   │   │   ├─ getUnitById(id)
│   │   │   ├─ createUnit() → admin only, unique code
│   │   │   ├─ updateUnit(id, data)
│   │   │   └─ deleteUnit() → only if no users/products
│   │   │
│   │   ├── templateController.js
│   │   │   ├─ listTemplates(type) → fractiles|cells|tiers
│   │   │   ├─ createTemplate() → admin only, hierarchy support
│   │   │   ├─ updateTemplate(), deleteTemplate()
│   │   │   └─ getTierHierarchy() → complete path
│   │   │
│   │   └── tierController.js
│   │       └─ getTierDetails(tierId) → hierarchy with joins
│   │
│   ├── models/                       # Data Access Layer
│   │   ├── User.js
│   │   │   ├─ Database queries: create, find, update, delete
│   │   │   ├─ Permission parsing (JSON, CSV, abbreviated)
│   │   │   ├─ hasPermission() → hierarchical checking
│   │   │   └─ Bcrypt password handling
│   │   │
│   │   ├── Product.js
│   │   │   ├─ TRANSACTION support: create + components
│   │   │   ├─ Complex queries with component joins
│   │   │   ├─ findAll() with filtering
│   │   │   └─ CASCADE delete logic
│   │   │
│   │   ├── Batch.js
│   │   │   ├─ Unique constraint handling (deduplication)
│   │   │   ├─ createBulk() → filter duplicates + insert
│   │   │   ├─ getAllBatches() → complex filtering, hierarchy joins
│   │   │   ├─ Shift statistics aggregations
│   │   │   └─ Time slot management
│   │   │
│   │   ├── ProductionPlan.js
│   │   │   ├─ upsert() → ON CONFLICT DO UPDATE
│   │   │   ├─ getTargetProgress() → subquery for actuals
│   │   │   └─ Unique key: (unit, product, shift, date, slot)
│   │   │
│   │   ├── ProductComponent.js
│   │   │   ├─ Fractile, Cell, Tier operations
│   │   │   ├─ Bulk insert/delete
│   │   │   ├─ TRANSACTION: replaceAllComponents()
│   │   │   └─ Component counts & descriptions
│   │   │
│   │   ├── ComponentTemplate.js
│   │   │   ├─ Hierarchy templates (Fractile→Cell→Tier)
│   │   │   ├─ Parent-child relationships
│   │   │   └─ getTierHierarchy() → trace complete path
│   │   │
│   │   ├── Unit.js
│   │   │   ├─ Basic CRUD operations
│   │   │   └─ Computed user & product counts
│   │   │
│   │   └── Tier.js
│   │       └─ getTierDetails() → complete hierarchy lookup
│   │
│   ├── middleware/
│   │   ├── auth.js
│   │   │   ├─ authenticate()
│   │   │   │  ├─ Extract & verify JWT
│   │   │   │  ├─ DB validation (user exists, not blocked)
│   │   │   │  └─ Attach req.user
│   │   │   │
│   │   │   ├─ authorizeAdmin()
│   │   │   │  └─ Check req.user.role === 'admin'
│   │   │   │
│   │   │   ├─ authorizeUser()
│   │   │   │  └─ Accept 'user' or 'admin'
│   │   │   │
│   │   │   └─ checkPermission(action, resource)
│   │   │      ├─ Admin bypass (always allow)
│   │   │      ├─ Resource name normalization
│   │   │      ├─ Resource-specific check
│   │   │      └─ Global permission fallback
│   │   │
│   │   └── errorHandler.js
│   │       ├─ Validation error → 400
│   │       ├─ PostgreSQL 23505 (unique) → 409
│   │       ├─ PostgreSQL 23503 (fk) → 400
│   │       ├─ Development mode → stack trace
│   │       └─ Default → 500
│   │
│   ├── routes/                       # API Route Definitions
│   │   ├── authRoutes.js → /api/auth
│   │   │   ├─ POST /login
│   │   │   ├─ GET /profile
│   │   │   └─ PUT /change-password
│   │   │
│   │   ├── userRoutes.js → /api/users (Admin only)
│   │   │   ├─ CRUD operations
│   │   │   ├─ Middleware: authenticate + authorizeAdmin
│   │   │   └─ 7 endpoints total
│   │   │
│   │   ├── productRoutes.js → /api/products
│   │   │   ├─ CRUD operations with permission checks
│   │   │   ├─ Component management
│   │   │   └─ Type enumeration
│   │   │
│   │   ├── batchRoutes.js → /api/batches
│   │   │   ├─ Single & bulk creation
│   │   │   ├─ Statistics & aggregations
│   │   │   └─ Complex filtering support
│   │   │
│   │   ├── productionPlanRoutes.js → /api/production-plans
│   │   │   ├─ Upsert operations
│   │   │   ├─ Progress tracking
│   │   │   └─ Permission-based access
│   │   │
│   │   ├── unitRoutes.js → /api/units
│   │   │   ├─ List all units
│   │   │   └─ Admin-only CRUD
│   │   │
│   │   ├── templateRoutes.js → /api/templates
│   │   │   ├─ Template hierarchy management
│   │   │   └─ Type-based filtering
│   │   │
│   │   └── tierRoutes.js → /api/tiers
│   │       └─ Tier hierarchy details
│   │
│   ├── server.js                     # Express App Entry Point
│   │   ├─ Middleware stack setup
│   │   ├─ Route registration
│   │   ├─ Error handler middleware
│   │   └─ Server startup on PORT
│   │
│   ├── init-db.js                    # Database Initialization
│   │   ├─ Read config/database.sql
│   │   ├─ Execute schema DDL
│   │   ├─ Create indexes
│   │   ├─ Create functions
│   │   └─ Insert sample data
│   │
│   ├── package.json                  # Backend Dependencies
│   │   ├─ express ^4.x
│   │   ├─ pg (PostgreSQL client)
│   │   ├─ jsonwebtoken (JWT)
│   │   ├─ bcrypt (password hashing)
│   │   ├─ cors
│   │   └─ dotenv
│   │
│   └── .env                          # Environment Configuration
│       ├─ DB_HOST, DB_PORT, DB_NAME, DB_USER, DB_PASSWORD
│       ├─ PORT
│       ├─ JWT_SECRET
│       └─ NODE_ENV
│
└── frontend/                         # React + Vite Frontend
    ├── src/
    │   ├── pages/                    # Page Components
    │   │   ├── Login.jsx
    │   │   │   ├─ Email & password form
    │   │   │   ├─ API call to /auth/login
    │   │   │   ├─ Token storage in localStorage
    │   │   │   └─ Role-based redirect
    │   │   │
    │   │   ├── admin/
    │   │   │   ├── AdminDashboard.jsx
    │   │   │   │  ├─ User management interface
    │   │   │   │  ├─ Unit management
    │   │   │   │  ├─ Template configuration
    │   │   │   │  └─ Global statistics
    │   │   │   │
    │   │   │   ├── UnitsManagement.jsx
    │   │   │   │  └─ CRUD for manufacturing units
    │   │   │   │
    │   │   │   ├── ShiftDashboard.jsx
    │   │   │   │  ├─ Shift configuration
    │   │   │   │  └─ localStorage-based persistence
    │   │   │   │
    │   │   │   ├── ComponentTemplates.jsx
    │   │   │   │  ├─ Hierarchical template editor
    │   │   │   │  ├─ Fractile management
    │   │   │   │  ├─ Cell management
    │   │   │   │  └─ Tier management
    │   │   │   │
    │   │   │   └── *Templates.jsx files
    │   │   │       └─ Individual template management
    │   │   │
    │   │   └── user/
    │   │       ├── UserDashboard.jsx (New: 100 lines)
    │   │       │  ├─ Uses custom hooks (useProducts, useBatches)
    │   │       │  ├─ Renders components (Header, Stats, Tabs)
    │   │       │  └─ Main dashboard composition
    │   │       │
    │   │       └── UserDashboard.backup.jsx (Old: 2238 lines)
    │   │          └─ Monolithic version before refactor
    │   │
    │   ├── components/               # Reusable Components
    │   │   ├── ProtectedRoute.jsx
    │   │   │  ├─ Route guard with loading state
    │   │   │  ├─ Authentication check
    │   │   │  ├─ Authorization check (admin routes)
    │   │   │  └─ Redirect to /login if unauthorized
    │   │   │
    │   │   ├── ui/                   # Shadcn/ui Base Components
    │   │   │  ├─ button.jsx
    │   │   │  ├─ input.jsx
    │   │   │  ├─ card.jsx
    │   │   │  ├─ label.jsx
    │   │   │  ├─ dialog.jsx
    │   │   │  ├─ select.jsx
    │   │   │  ├─ textarea.jsx
    │   │   │  ├─ badge.jsx
    │   │   │  ├─ table.jsx
    │   │   │  └─ 20+ more styled components
    │   │   │
    │   │   ├── user/                 # User Dashboard Components
    │   │   │  ├── DashboardHeader.jsx
    │   │   │  │  ├─ User info display
    │   │   │  │  ├─ Logout button
    │   │   │  │  ├─ Reports button
    │   │   │  │  └─ Unit information
    │   │   │  │
    │   │   │  ├── StatsCards.jsx
    │   │   │  │  ├─ Total products card
    │   │   │  │  ├─ Recent batches card
    │   │   │  │  └─ Production summary card
    │   │   │  │
    │   │   │  ├── TabNavigation.jsx
    │   │   │  │  ├─ Products/Batches tab switching
    │   │   │  │  └─ Active tab highlighting
    │   │   │  │
    │   │   │  ├── ProductsTab.jsx
    │   │   │  │  ├─ Product list with filters
    │   │   │  │  ├─ Filter by Fractile, Cell, Tier
    │   │   │  │  ├─ Create/Edit/Delete actions
    │   │   │  │  └─ Integrates ProductModal
    │   │   │  │
    │   │   │  ├── ProductModal.jsx
    │   │   │  │  ├─ Product creation form
    │   │   │  │  ├─ Component hierarchy display
    │   │   │  │  ├─ Type selection
    │   │   │  │  └─ Create & edit modes
    │   │   │  │
    │   │   │  ├── BatchesTab.jsx
    │   │   │  │  ├─ Batch list with details
    │   │   │  │  ├─ Delay information modal
    │   │   │  │  ├─ Batch actions
    │   │   │  │  └─ Integrates BatchModal
    │   │   │  │
    │   │   │  ├── BatchModal.jsx
    │   │   │  │  ├─ Multi-select time slots ✨
    │   │   │  │  ├─ Previous batch copying
    │   │   │  │  ├─ Shift configuration
    │   │   │  │  ├─ Quantity input
    │   │   │  │  └─ Delay tracking
    │   │   │  │
    │   │   │  ├── ReportsModal.jsx
    │   │   │  │  ├─ Report type selection
    │   │   │  │  ├─ Date range picker
    │   │   │  │  ├─ Statistics summary
    │   │   │  │  └─ CSV/PDF export
    │   │   │  │
    │   │   │  └── table.jsx
    │   │   │     └─ Data table with sorting
    │   │   │
    │   │   └── admin/
    │   │       └── CreateUserModal.jsx
    │   │          ├─ User creation form
    │   │          ├─ Email & password input
    │   │          ├─ Unit assignment
    │   │          └─ Permission configuration
    │   │
    │   ├── contexts/                 # Global State Management
    │   │   └── AuthContext.jsx
    │   │       ├─ Global user state
    │   │       ├─ JWT token management
    │   │       ├─ Login/logout functions
    │   │       ├─ Permission normalization
    │   │       └─ useAuth() hook
    │   │
    │   ├── hooks/                    # Custom React Hooks
    │   │   ├── useProducts.js
    │   │   │  ├─ Product CRUD operations
    │   │   │  ├─ API calls: POST, PUT, DELETE
    │   │   │  ├─ State management
    │   │   │  └─ Loading & error handling
    │   │   │
    │   │   ├── useBatches.js
    │   │   │  ├─ Batch CRUD operations
    │   │   │  ├─ Bulk batch creation
    │   │   │  ├─ Statistics fetching
    │   │   │  └─ Duration calculations
    │   │   │
    │   │   └── useReports.js
    │   │       ├─ Report generation logic
    │   │       ├─ Date range calculations
    │   │       ├─ CSV export functionality
    │   │       └─ Statistics aggregation
    │   │
    │   ├── lib/                      # Utilities & Configuration
    │   │   ├── api.js
    │   │   │  ├─ Axios instance creation
    │   │   │  ├─ Base URL: VITE_API_URL or localhost:5000/api
    │   │   │  ├─ Request interceptor (JWT injection)
    │   │   │  ├─ Response interceptor (error handling)
    │   │   │  ├─ API endpoint functions (50+)
    │   │   │  └─ 401 → auto-logout, redirect
    │   │   │
    │   │   └── utils.js
    │   │       ├─ Date formatting
    │   │       ├─ Time parsing
    │   │       └─ Helper functions
    │   │
    │   ├── utils/                    # Domain-Specific Utilities
    │   │   ├── batchUtils.js
    │   │   │  ├─ Batch calculations
    │   │   │  ├─ Filtering logic
    │   │   │  └─ Duration formatting
    │   │   │
    │   │   ├── shiftUtils.js
    │   │   │  ├─ Shift configuration
    │   │   │  ├─ Time range resolution
    │   │   │  └─ localStorage persistence
    │   │   │
    │   │   └── timeUtils.js
    │   │       ├─ Time slot generation
    │   │       ├─ Interval calculations
    │   │       └─ Formatting utilities
    │   │
    │   ├── App.jsx                   # Main App Component
    │   │   ├─ Route definitions
    │   │   ├─ Protected/public routes
    │   │   ├─ Role-based route protection
    │   │   └─ 404 & redirect handling
    │   │
    │   ├── main.jsx                  # React Entry Point
    │   │   ├─ Render App to DOM
    │   │   └─ AuthContext provider
    │   │
    │   └── index.css                 # Global Styles
    │       ├─ Tailwind directives
    │       ├─ Custom CSS
    │       └─ Global variables
    │
    ├── vite.config.js                # Vite Configuration
    │   ├─ React plugin setup
    │   ├─ Dev server on port 3000
    │   ├─ Proxy to backend: /api → localhost:5000
    │   └─ Build optimization
    │
    ├── tailwind.config.js            # Tailwind CSS Configuration
    │   ├─ Content paths
    │   ├─ Theme customization
    │   └─ Plugin configuration
    │
    ├── jsconfig.json                 # Path Aliases
    │   └─ Import path shortcuts
    │
    ├── postcss.config.js             # PostCSS Configuration
    │   ├─ Tailwind processor
    │   └─ Autoprefixer
    │
    ├── package.json                  # Frontend Dependencies
    │   ├─ react ^18.2
    │   ├─ react-router-dom ^6.21
    │   ├─ vite ^5.4
    │   ├─ tailwindcss ^3.4
    │   ├─ axios ^1.6
    │   ├─ shadcn/ui
    │   ├─ react-toastify
    │   ├─ jsPDF
    │   ├─ lucide-react
    │   └─ @tanstack/react-table
    │
    ├── index.html                    # HTML Entry Point
    │   ├─ Root div id="root"
    │   └─ Script src/main.jsx
    │
    └── .env                          # Frontend Configuration
        └─ VITE_API_URL

└── README.md                         # Project Documentation
    ├─ Architecture overview
    ├─ Setup instructions
    ├─ API reference
    └─ Deployment guide
```

---

## 🔄 Complete Request-Response Flow Example

### Example: Creating a Product

```javascript
// 1. FRONTEND (React Component)
const ProductForm = () => {
  const { createProduct } = useProducts();
  
  const handleSubmit = async (formData) => {
    // Form data with components (fractiles, cells, tiers)
    await createProduct(formData);
  };
};

// 2. API CALL (lib/api.js)
// axios.post('/products', formData)
// Axios interceptor adds: Authorization: Bearer {token}

// 3. EXPRESS ROUTE (routes/productRoutes.js)
POST /api/products
  ├─ Middleware: authenticate → User validated ✓
  ├─ Middleware: checkPermission('create', 'product') → Permission checked ✓
  └─ Handler: productController.createProduct(req, res)

// 4. CONTROLLER LAYER (controllers/productController.js)
productController.createProduct(req, res)
  ├─ Extract: name, type, unit_id, description, components
  ├─ Validate: unit_id ownership (users only their unit)
  └─ Call: Product.create(data)

// 5. MODEL LAYER (models/Product.js) - TRANSACTION
Product.create(data)
  ├─ BEGIN TRANSACTION
  ├─ INSERT into products → Returns product_id
  ├─ INSERT into product_fractiles (multiple rows)
  ├─ INSERT into product_cells (multiple rows)
  ├─ INSERT into product_tiers (multiple rows)
  ├─ COMMIT (All succeed or all fail)
  └─ Return: { id, name, components }

// 6. DATABASE (PostgreSQL)
INSERT INTO products (name, type, unit_id, ...) VALUES (...)
INSERT INTO product_fractiles (product_id, name, count) VALUES (...)
INSERT INTO product_cells (product_id, name, count) VALUES (...)
INSERT INTO product_tiers (product_id, name, count) VALUES (...)

// 7. RESPONSE FLOW
Model returns → Controller formats → Middleware catches errors → 
Response sent (200/201 with data or 400/409 with error)

// 8. FRONTEND STATE UPDATE
API response received → Hook updates state → 
Context updated → Component re-renders → UI shows new product
```

---

```

---

## 📊 Complete Database Schema

### Database Tables (13 Total)

#### **Core Authentication & Management**

**users Table**
```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  password VARCHAR(255) NOT NULL,              -- bcrypt hashed
  name VARCHAR(255) NOT NULL,
  role user_role (admin | user),
  status user_status (active | blocked),
  unit_id INTEGER FOREIGN KEY,                 -- NULL for admin
  permissions TEXT,                            -- JSON format
  created_by INTEGER FOREIGN KEY,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  last_login TIMESTAMP
);
INDEX: idx_users_email, idx_users_unit, idx_users_role
```

**units Table**
```sql
CREATE TABLE units (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100) UNIQUE NOT NULL,           -- "Unit Alpha"
  code VARCHAR(10) UNIQUE NOT NULL,            -- "U-ALPHA"
  description TEXT,
  location VARCHAR(255),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
-- Pre-populated: 5 units (Alpha, Beta, Gamma, Delta, Epsilon)
```

#### **Products & Components (3-Level Hierarchy)**

**products Table**
```sql
CREATE TABLE products (
  id SERIAL PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  type product_type (coolers | radiators | pumps | fuel_tanks | other),
  unit_id INTEGER NOT NULL FOREIGN KEY,
  description TEXT,
  specifications VARCHAR(1000),               -- JSON
  created_by INTEGER FOREIGN KEY,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
INDEX: idx_products_unit, idx_products_type
```

**product_fractiles, product_cells, product_tiers Tables**
```sql
-- Hierarchical component structure (Level 1, 2, 3)
product_fractiles (id, product_id FK, cell_id FK, name, count, created_at)
product_cells (id, product_id FK, tier_id FK, name, count, created_at)
product_tiers (id, product_id FK, name, count, created_at)
-- Each has UNIQUE(product_id, name) constraint
```

#### **Production Tracking**

**batches Table**
```sql
CREATE TABLE batches (
  id SERIAL PRIMARY KEY,
  product_id INTEGER NOT NULL FOREIGN KEY,
  unit_id INTEGER NOT NULL FOREIGN KEY,
  quantity_produced INTEGER NOT NULL,
  shift shift_type (morning | afternoon | night),
  batch_in_shift INTEGER NOT NULL,             -- Batch number in shift
  batch_date DATE DEFAULT CURRENT_DATE,
  start_time TIME NOT NULL,
  end_time TIME NOT NULL,
  status VARCHAR(50) DEFAULT 'completed',
  notes TEXT,
  had_delay VARCHAR(3) DEFAULT 'no',
  delay_reason TEXT,
  created_by INTEGER FOREIGN KEY,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  UNIQUE(product_id, shift, batch_date, start_time)  -- Prevent duplicates
);
INDEX: idx_batches_product, idx_batches_unit, idx_batches_date_shift
```

**production_plans Table**
```sql
CREATE TABLE production_plans (
  id SERIAL PRIMARY KEY,
  unit_id INTEGER NOT NULL FOREIGN KEY,
  product_id INTEGER NOT NULL FOREIGN KEY,
  shift shift_type (morning | afternoon | night),
  plan_date DATE DEFAULT CURRENT_DATE,
  slot_start_time TIME,                        -- Optional specific slot
  slot_end_time TIME,
  slot_key VARCHAR(32),                        -- 'shift' or 'slot:HH:MM-HH:MM'
  target_quantity INTEGER NOT NULL (CHECK > 0),
  notes TEXT,
  created_by INTEGER FOREIGN KEY,
  updated_by INTEGER FOREIGN KEY,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  UNIQUE(unit_id, product_id, shift, plan_date, slot_key)
);
INDEX: idx_production_plans_unit, idx_production_plans_product_date
```

#### **Template Hierarchy (Reusable)**

```sql
fractile_templates (id, name UNIQUE, description, created_by, created_at)
cell_templates (id, fractile_id FK, name, description, created_by, created_at)
tier_templates (id, cell_id FK, name, description, created_by, created_at)
```

### PostgreSQL Functions

- `update_updated_at_column()` - Auto-update timestamps
- `get_next_batch_in_shift()` - Calculate batch number
- `get_shift_production()` - Shift statistics
- `get_daily_production_summary()` - Daily breakdown
- `get_batches_by_shift()` - Fetch shift batches
- `get_used_time_slots()` - Find occupied slots

---

## 🔐 Authentication & Authorization

### JWT Token (24-hour expiry)

```javascript
Payload: { id, email, role, unit_id, iat, exp }
Signed with: JWT_SECRET
```

### Permission Structure

```javascript
{
  "create": true,
  "read": true,
  "update": true,
  "delete": false,
  "resources": {
    "product": { "c": 1, "r": 1, "u": 1, "d": 0 },
    "batch": { "c": 1, "r": 1, "u": 1, "d": 1 },
    "fracticle": {...}, "tier": {...}, "cells": {...}, "planning": {...}
  }
}
```

### Authorization Levels

1. **Role-Based:** Admin vs User
2. **Permission-Based:** CRUD per resource
3. **Unit-Based:** Tenant isolation

---

## 🔒 Security Features

✅ **JWT Authentication** (24h tokens)  
✅ **bcrypt Password Hashing**  
✅ **Role-Based Access Control**  
✅ **Permission-Based Access Control**  
✅ **User Status Validation**  
✅ **Unit-Based Data Isolation**  
✅ **Parameterized Queries** (SQL injection prevention)

⚠️ **Recommended Additions:**
- HTTPS enforcement
- Rate limiting on auth endpoint
- Audit logging
- Request timeout enforcement

---

## 📱 Frontend-Backend Integration

### API Communication

```
React Component
    ↓
Axios (JWT interceptor)
    ↓
Express Route → Middleware → Controller → Model → PostgreSQL
    ↓
Response Formatter
    ↓
Axios Response Interceptor (error handling, 401 logout)
    ↓
React State Update
    ↓
UI Re-render
```

### Token Management

- **Storage:** localStorage (token, user object)
- **Injection:** Axios request interceptor
- **Expiry:** 24 hours
- **Invalidation:** 401 → auto-logout, redirect to /login

---

## 🧪 Testing

1. **Login as Admin**
   - Email: admin@mahle.com
   - Password: admin123

2. **Create a User**
   - Go to Admin Dashboard
   - Click "Create User"
   - Fill in details and assign to a unit
   - Set permissions

3. **Login as User**
   - Use the created user credentials
   - View user dashboard
   - Create products
   - Record batches

4. **Test Permissions**
   - Try operations based on assigned permissions
   - Verify unit-level data isolation

## 🚀 Production Deployment

### Backend Deployment Checklist

**1. Environment Setup**
```bash
# Create production .env
DB_HOST=prod-database-host
DB_PORT=5432
DB_NAME=mahle_production
DB_USER=prod_user
DB_PASSWORD=<strong_password>
PORT=5000
JWT_SECRET=<strong_random_secret>
NODE_ENV=production
```

**2. Database Preparation**
```bash
# Initialize PostgreSQL database
psql -U postgres -h prod-host
CREATE DATABASE mahle_production;
\q

# Initialize schema
npm run init-db
```

**3. Installation & Start**
```bash
cd backend
npm install --production
NODE_ENV=production npm start
# Or use PM2: pm2 start server.js --name mahle-backend
```

**4. Reverse Proxy Setup (Nginx Example)**
```nginx
server {
    listen 443 ssl http2;
    server_name api.yourdomain.com;
    
    ssl_certificate /path/to/cert;
    ssl_certificate_key /path/to/key;
    
    location / {
        proxy_pass http://localhost:5000;
        proxy_set_header Authorization $http_authorization;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
        proxy_buffering off;
    }
}
```

### Frontend Deployment Checklist

**1. Environment Configuration**
```bash
# .env.production
VITE_API_URL=https://api.yourdomain.com/api
```

**2. Build Production Bundle**
```bash
cd frontend
npm install
npm run build
# Creates optimized dist/ folder
```

**3. Hosting Options**

**Option A: Static Hosting (Vercel, Netlify)**
```bash
# Simply upload dist/ folder
# Platform handles HTTPS, caching, CDN
```

**Option B: Web Server (Nginx)**
```nginx
server {
    listen 443 ssl http2;
    server_name yourdomain.com;
    
    ssl_certificate /path/to/cert;
    ssl_certificate_key /path/to/key;
    
    gzip on;
    gzip_types text/plain text/css application/javascript;
    
    root /var/www/mahle-frontend/dist;
    
    # SPA routing: serve index.html for all routes
    location / {
        try_files $uri $uri/ /index.html;
        expires max;
        add_header Cache-Control "public, immutable";
    }
    
    # Static assets: long-term caching
    location /assets {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

### System Architecture for Production

```
┌─────────────────────────────────────────┐
│         Users (Internet)                │
└────────────────┬────────────────────────┘
                 │ HTTPS
┌─────────────────────────────────────────┐
│ Reverse Proxy / Load Balancer           │
│ (Nginx, HAProxy, AWS ALB)               │
├─────────────────────────────────────────┤
│ SSL/TLS Termination                     │
│ Rate Limiting & DDoS Protection         │
│ Request Routing                         │
└─────────────────┬───────────────────────┘
        ┌────────┴────────┐
        ↓                 ↓
   ┌─────────┐      ┌──────────┐
   │Frontend │      │ Backend  │
   │ (React) │      │(Express) │
   └────┬────┘      └────┬─────┘
        │                │
        └────────┬───────┘
                 │
          ┌──────▼──────┐
          │ PostgreSQL  │
          │ (Read/Write)│
          └─────────────┘
                 │
          ┌──────▼──────┐
          │   Backups   │
          │  (Automated)│
          └─────────────┘
```

---

## 📝 Implementation Notes

### Key Features Overview

**Admin Capabilities:**
- Create users with email/password
- Assign units and granular permissions
- Block/unblock user accounts
- View all users across all units
- Monitor production across all units
- Manage manufacturing units
- Configure component templates
- Configure shift schedules

**User Capabilities:**
- View products in their unit only
- Create/update/delete products (if permitted)
- Create components (fractiles, cells, tiers)
- Record production batches
- View batch history for their unit
- Generate reports (daily/weekly/monthly)
- Export data to CSV/PDF
- Track production delays

**Data Isolation:**
- Each user restricted to their assigned unit
- Admin can view all or specify unit filter
- Database queries enforce isolation
- Middleware enforces at API level

**Batch Management:**
- Unique constraint prevents duplicate entries
- Bulk creation with deduplication
- Automatic batch numbering per shift
- Time slot management
- Delay tracking and reasons
- Shift-wise statistics and aggregations

---

## 🏭 Manufacturing Units Pre-configured

The system comes with 5 units ready to use:

| Unit | Code | Type | Location |
|------|------|------|----------|
| Unit Alpha | U-ALPHA | Cooling systems | Building A |
| Unit Beta | U-BETA | Radiators | Building B |
| Unit Gamma | U-GAMMA | Pumps | Building C |
| Unit Delta | U-DELTA | Fuel tanks | Building D |
| Unit Epsilon | U-EPSILON | Multi-purpose | Building E |

Admin can add more units as needed.

---

## 🎯 System Workflow

### 1. User Creation Workflow
```
Admin creates user with:
├─ Email & password (bcrypt hashed)
├─ Full name
├─ Unit assignment
├─ Role (always 'user')
└─ Permissions (CRUD per resource)
```

### 2. Product Management Workflow
```
User creates product with:
├─ Name & type (cooler, radiator, etc.)
├─ Description
├─ Components hierarchy:
│  ├─ Fractiles (Level 1)
│  ├─ Cells (Level 2)
│  └─ Tiers (Level 3)
└─ All stored in transaction (all-or-nothing)
```

### 3. Production Tracking Workflow
```
User records batches with:
├─ Product selection
├─ Quantity produced
├─ Shift (morning/afternoon/night)
├─ Time slot (start & end time)
├─ Delay tracking (yes/no + reason)
└─ Optional notes

System:
├─ Prevents duplicate time slots
├─ Generates batch numbers per shift
├─ Calculates statistics
└─ Tracks vs production plans
```

### 4. Reporting Workflow
```
User generates reports with:
├─ Report type (daily/weekly/monthly/range)
├─ Date selection
└─ Export options (CSV/PDF)

Report includes:
├─ Production quantity per shift
├─ Batch counts
├─ Delays recorded
├─ Comparison with plans
└─ Averages & totals
```

---

## 📋 Important Notes

**Admin Account:**
- Email: admin@mahle.com
- Password: admin123
- Cannot be blocked or deleted
- Has full system access

**Data Isolation:**
- Users can only see their unit's data
- Admin can see all or specify unit filter
- Enforced at database query level
- Enforced at middleware level

**Batch Management:**
- Unique constraint: (product_id, shift, batch_date, start_time)
- Prevents duplicate entries automatically
- Bulk creation filters duplicates before inserting
- Batch numbers reset per shift

**Production Planning:**
- Targets can be set per shift or specific time slot
- System compares actual vs target
- Progress percentage calculated
- Helps with production forecasting

**Timestamps:**
- All stored in UTC (Coordinated Universal Time)
- Frontend displays in local timezone (browser timezone)
- Consistent across all records

**Component Hierarchy:**
```
Product
├─ Fractiles (e.g., "Radiator Section")
│  ├─ Cells (e.g., "Core Unit")
│  │  └─ Tiers (e.g., "Tier-A", "Tier-B")
│  └─ Multiple cells per fractile
└─ Multiple fractiles per product
```

## 🤝 Support

For issues or questions, please create an issue in the repository.

## 📄 License

Private - Mahle Automotive

---

**Built with ❤️ for Mahle Automotive Manufacturing**
