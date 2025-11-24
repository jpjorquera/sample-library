# Library Management System

A full-stack library management application with role-based access control (RBAC), built with Go and React.

## Overview

This project is a comprehensive library management system that allows users to:

- Browse and search a catalog of books
- Borrow and reserve books
- Manage user accounts and permissions
- Administer library resources (for administrators)

The system features:

- **Backend API**: RESTful API built with Go (Gin framework) and PostgreSQL
- **Frontend UI**: Modern React application with TypeScript, Material-UI, and React Query
- **Authentication**: JWT-based authentication with secure HTTP-only cookies
- **Authorization**: Role-based access control (RBAC) system
- **Database**: PostgreSQL with a well-structured schema

## Project Structure

```
library/
├── api/                    # Go backend API
│   ├── cmd/server/        # Application entry point
│   ├── internal/
│   │   ├── config/        # Configuration management
│   │   ├── domain/        # Domain models
│   │   ├── handler/       # HTTP handlers
│   │   ├── middleware/    # Auth and RBAC middleware
│   │   ├── repository/    # Data access layer
│   │   ├── service/       # Business logic
│   │   └── server/        # Server setup
│   ├── scripts/           # Database migration scripts
│   └── public/            # Static frontend build output
│
├── ui/                     # React frontend
│   ├── components/         # React components
│   ├── hooks/              # Custom React hooks
│   ├── services/           # API service layer
│   └── utils/              # Utility functions
│
└── nginx.dev.conf          # Nginx configuration for local development
```

## Tech Stack

### Backend

- **Language**: Go 1.24.4
- **Framework**: Gin
- **ORM**: GORM
- **Database**: PostgreSQL
- **Authentication**: JWT (golang-jwt/jwt/v5)
- **Environment**: godotenv

### Frontend

- **Language**: TypeScript
- **Framework**: React 19
- **Build Tool**: Vite
- **UI Library**: Material-UI (MUI)
- **State Management**: React Query (TanStack Query)
- **Testing**: Vitest
- **Package Manager**: pnpm
- **Code Quality**: ESLint, Prettier, Husky

## Getting Started

### Prerequisites

- **Go** 1.24.4 or higher
- **Node.js** (use `nvm use` in the `ui/` directory for the correct version)
- **PostgreSQL** database
- **pnpm** (package manager for the frontend)

### Backend Setup

See the [API README](api/README.md) for detailed backend setup instructions.

### Frontend Setup

See the [UI README](ui/README.md) for detailed frontend setup instructions.

## Development

For detailed development instructions, including running tests and code quality tools, see:

- [API README](api/README.md) - Backend development and testing
- [UI README](ui/README.md) - Frontend development, testing, and code quality

### Local Development with Nginx

For testing JWT authentication locally and have access to the protected routes, you can use the provided `nginx.dev.conf` configuration file in the project root to set up a reverse proxy. This configuration proxies both the frontend (Vite dev server) and backend API to the same domain (`http://library`), which is useful for testing how the application behaves behind a proxy and for simulating production-like environments.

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

## API Endpoints

### Public Endpoints

- `POST /api/login` - User login
- `POST /api/logout` - User logout
- `GET /health` - Health check

### Protected Endpoints

- `GET /api/users` - Get users (admin only)
- `GET /api/users/:id` - Get user details
- `GET /api/books` - Get books catalog
- `POST /api/books` - Create book (admin only)
- `PUT /api/books/:id` - Update book (admin only)
- `DELETE /api/books/:id` - Delete book (admin only)
- `GET /api/loans` - Get user loans
- `POST /api/loans` - Create loan/reservation
- `PUT /api/loans/:id` - Update loan
- `DELETE /api/loans/:id` - Cancel loan

## Database Schema

The database uses a PostgreSQL schema named `library` with the following main entities:

- **users** - User accounts
- **roles** - User roles (e.g., admin, librarian, member)
- **access** - Permissions/access rights
- **role_access** - Role-permission mappings
- **books** - Book catalog
- **inventory** - Book inventory/copies
- **loans** - Book loans and reservations

See `api/scripts/db.sql` for the complete schema definition.
