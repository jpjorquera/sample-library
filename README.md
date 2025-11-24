# Library Management System

A full-stack library management application with role-based access control (RBAC), built with **Go** and **React**.

This project manages a library system where users can browse books, borrow and reserve items, and administrators can manage the catalog and user permissions. The system features JWT-based authentication with secure HTTP-only cookies and a comprehensive RBAC system.

---

## 🚀 How to run the project

### 📦 Prerequisites

- **Go** `>=1.24.4`
- **Node.js** (use `nvm use` in the `ui/` directory for the correct version)
- **PostgreSQL** database
- **pnpm** (package manager for the frontend)
- **Nginx** (optional, for local development with reverse proxy)

---

### 🔧 Local environment setup

- For detailed setup and development instructions, see the individual README files:
  - [API README](api/README.md) - Backend setup, configuration, and endpoints
  - [UI README](ui/README.md) - Frontend setup, development, and code quality

### Local Development with Nginx

For testing JWT authentication locally and accessing protected routes, you can use the provided `nginx.dev.conf` configuration file in the project root to set up a reverse proxy. This configuration proxies both the frontend (Vite dev server) and backend API to the same domain (`http://library`), which is useful for testing how the application behaves behind a proxy and for simulating production-like environments.

#### Prerequisites

- Nginx installed on your system
- Backend server running on port 8080 (default)
- Frontend Vite dev server running on port 3000 (default)

#### Setup

1. **Add the domain to your hosts file** (required for `http://library` to work):

   ```bash
   # On macOS/Linux, edit /etc/hosts:
   sudo nano /etc/hosts

   # Add this line:
   127.0.0.1 library
   ```

2. **Start the backend server** (in the `api` directory):

   ```bash
   cd api
   go run cmd/server/main.go
   ```

3. **Start the frontend dev server** (in the `ui` directory, in a separate terminal):

   ```bash
   cd ui
   pnpm dev
   ```

4. **Test the nginx configuration** (from the project root):

   ```bash
   # From the project root directory
   sudo nginx -t -c $(pwd)/nginx.dev.conf
   ```

5. **Start nginx with the configuration** (from the project root):

   ```bash
   # From the project root directory
   sudo nginx -c $(pwd)/nginx.dev.conf
   ```

6. **Access the application through nginx**:
   - Frontend: `http://library/`
   - API endpoints: `http://library/api/*`
   - Health check: `http://library/health`

#### Stopping Nginx

To stop nginx when using the custom config (from the project root):

```bash
# From the project root directory
sudo nginx -s stop -c $(pwd)/nginx.dev.conf
```

---

### 📌 Tech Stack

#### Backend

- **Gin** – HTTP web framework
- **GORM** – ORM for database handling
- **PostgreSQL** – Database

#### Frontend

- **React** – UI library (v19)
- **TypeScript** – Type-safe JavaScript
- **Vite** – Build tool and dev server
- **Tailwind** - Utility CSS Styling framework

---

### 📡 API Endpoints

#### Public Endpoints

- `POST /api/login` - User login
- `POST /api/logout` - User logout
- `GET /health` - Health check
- `GET /api/users` - Get all users

#### Protected Endpoints

- `GET /api/users/me/loans` - Get current user's loans (requires `view_own_book_loans` permission)
- `GET /api/books` - Get books catalog (requires `view_books` permission)
- `POST /api/books` - Create book (requires `create_book` permission)
- `PUT /api/books/:id` - Update book (requires `update_book` permission)
- `DELETE /api/books/:id` - Delete book (requires `delete_book` permission)
- `POST /api/books/:id/loan` - Loan a book (requires `loan_book` permission)
- `POST /api/books/:id/reserve` - Reserve a book (requires `reserve_book` permission)
- `POST /api/users/me/loans/:id/return` - Return a loan (requires `return_own_loan` permission)
- `POST /api/users/me/loans/:id/lend` - Lend a loan to another user (requires `lend_own_book` permission)

For detailed endpoint documentation with request/response examples, see the [API README](api/README.md#-endpoints).

---

### 📂 Project structure

```
library/
├── api/                       # Go backend API
│   ├── cmd/server/           # Application entrypoint
│   ├── internal/
│   │   ├── config/           # Application configuration
│   │   ├── domain/           # Domain models
│   │   ├── handler/          # HTTP handlers (Gin)
│   │   ├── middleware/       # Auth and RBAC middleware
│   │   ├── repository/       # Data access layer
│   │   │   ├── mapper/      # Domain to model mappers
│   │   │   └── model/        # GORM persistence models
│   │   ├── service/          # Business logic
│   │   └── server/           # Server configuration
│   ├── scripts/
│   │   └── db.sql            # Database schema and migrations
│   └── public/               # Static frontend build output
│
├── ui/                        # React frontend
│   ├── components/           # React components
│   │   ├── admin/           # Admin-specific components
│   │   ├── auth/            # Authentication components
│   │   ├── books/           # Book-related components
│   │   ├── loans/           # Loan-related components
│   │   ├── layout/          # Layout components
│   │   └── ui/              # Reusable UI components
│   ├── hooks/                # Custom React hooks
│   ├── services/             # API service layer
│   └── utils/                # Utility functions
│
└── nginx.dev.conf            # Nginx configuration for local development
```

---

### 🗄️ Database Schema

The database uses a PostgreSQL schema named `library` with the following main entities:

- **users** - User accounts
- **roles** - User roles (e.g., admin, librarian, member)
- **access** - Permissions/access rights
- **role_access** - Role-permission mappings
- **books** - Book catalog
- **inventory** - Book inventory/copies
- **loans** - Book loans and reservations

See `api/scripts/db.sql` for the complete schema definition.

### ✅ Notes

- The backend API serves the built frontend application from the `api/public/` directory in production.
- JWT tokens are stored in HTTP-only cookies for security.
- The system uses role-based access control (RBAC) to manage permissions. See the database schema for role and access definitions.
- Environment variables are managed via `.env` files (git-ignored). Copy `.env.template` files in each directory to create your local `.env` files.
