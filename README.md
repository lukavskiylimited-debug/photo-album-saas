# Photo Album SaaS - Backend

Production-ready Photo Album backend built with NestJS, PostgreSQL, Redis, and AWS services.

## 🚀 Quick Start

### Prerequisites
- Node.js 20+
- PostgreSQL 15+
- Redis 7+
- Docker & Docker Compose (optional)

### Local Development (without Docker)

1. **Install dependencies:**
```bash
npm install
```

2. **Setup environment:**
```bash
cp .env.example .env
# Edit .env with your configuration
```

3. **Start PostgreSQL and Redis:**
```bash
brew services start postgresql@15
brew services start redis
```

4. **Setup database:**
```bash
createdb photo_album
npm run prisma:generate
npm run prisma:push
```

5. **Start development server:**
```bash
npm run start:dev
```

### Docker Development

1. **Start all services:**
```bash
docker-compose up -d
```

2. **View logs:**
```bash
docker-compose logs -f backend
```

3. **Stop services:**
```bash
docker-compose down
```

### Using Makefile
```bash
make help          # Show all commands
make dev           # Start dev (Postgres + Redis in Docker, app locally)
make up            # Start all services in Docker
make down          # Stop all services
make logs          # View logs
make db-migrate    # Run migrations
make clean         # Clean everything
```

## 📋 Available Scripts
```bash
npm run start:dev      # Development mode with hot reload
npm run start:prod     # Production mode
npm run build          # Build for production
npm run test           # Run tests
npm run lint           # Lint code

npm run prisma:generate   # Generate Prisma Client
npm run prisma:push       # Push schema to database
npm run prisma:migrate    # Create and run migration
npm run prisma:studio     # Open Prisma Studio
```

## 🏗️ Project Structure
```
src/
├── auth/              # Authentication (JWT, Argon2)
├── users/             # User management
├── folders/           # Folder hierarchy
├── photos/            # Photo upload & management
├── sharing/           # Share folders & photos
├── email/             # Email notifications (BullMQ)
├── common/            # Shared utilities
│   ├── database/      # Prisma service
│   ├── guards/        # Auth guards
│   ├── interceptors/  # Error handling
│   └── decorators/    # Custom decorators
└── main.ts            # Application entry point
```

## 🔐 Environment Variables

Required variables:
```env
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/photo_album
REDIS_HOST=localhost
REDIS_PORT=6379
JWT_ACCESS_SECRET=your-secret-key
JWT_REFRESH_SECRET=your-refresh-secret
```

Optional (for production):
```env
AWS_REGION=us-east-1
AWS_ACCESS_KEY_ID=your-key
AWS_SECRET_ACCESS_KEY=your-secret
AWS_S3_BUCKET=your-bucket
AWS_SES_FROM_EMAIL=noreply@yourdomain.com
```

## 🧪 Testing
```bash
# Unit tests
npm run test

# E2E tests
npm run test:e2e

# Test coverage
npm run test:cov
```

## 📚 API Endpoints

### Auth
- `POST /api/v1/auth/register` - Register new user
- `POST /api/v1/auth/login` - Login
- `POST /api/v1/auth/refresh` - Refresh tokens
- `GET /api/v1/auth/verify-email?token=` - Verify email

### Users
- `GET /api/v1/users/me` - Get current user
- `PUT /api/v1/users/me` - Update profile
- `GET /api/v1/users/me/stats` - Get statistics

### Folders
- `POST /api/v1/folders` - Create folder
- `GET /api/v1/folders` - Get root folders
- `GET /api/v1/folders/:id` - Get folder details
- `PUT /api/v1/folders/:id` - Update folder
- `PUT /api/v1/folders/:id/move` - Move folder
- `DELETE /api/v1/folders/:id` - Delete folder

### Photos
- `POST /api/v1/photos/upload` - Upload photo
- `GET /api/v1/photos` - Get photos
- `GET /api/v1/photos/:id/download` - Get download URL
- `PUT /api/v1/photos/:id/move` - Move photo
- `DELETE /api/v1/photos/:id` - Delete photo

### Sharing
- `POST /api/v1/sharing/folders/:id` - Share folder
- `POST /api/v1/sharing/photos/:id` - Share photo
- `GET /api/v1/sharing/folders/:id/shares` - Get folder shares
- `DELETE /api/v1/sharing/folders/shares/:id` - Remove share

## 🛡️ Security Features

- ✅ Argon2id password hashing
- ✅ JWT token rotation
- ✅ Rate limiting (10 req/min)
- ✅ Brute-force protection (5 attempts)
- ✅ CORS enabled
- ✅ Helmet security headers
- ✅ Input validation (class-validator)
- ✅ SQL injection prevention (Prisma)

## 📦 Production Deployment

1. **Build Docker image:**
```bash
docker build -t photo-album-backend:latest .
```

2. **Run migrations:**
```bash
npm run prisma:migrate:prod
```

3. **Start production:**
```bash
NODE_ENV=production npm run start:prod
```

## 🤝 Contributing

1. Create feature branch
2. Make changes
3. Run tests
4. Submit PR

## 📝 License

PROPRIETARY - All rights reserved
```

**/backend/.env.example** (оновлений)
```
# Application
NODE_ENV=development
PORT=3000
API_PREFIX=api/v1

# Database
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/photo_album?schema=public"

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=

# JWT (generate with: openssl rand -base64 32)
JWT_ACCESS_SECRET=your-super-secret-access-key-change-in-production
JWT_REFRESH_SECRET=your-super-secret-refresh-key-change-in-production
JWT_ACCESS_EXPIRATION=15m
JWT_REFRESH_EXPIRATION=7d

# AWS S3
AWS_REGION=us-east-1
AWS_ACCESS_KEY_ID=your-aws-access-key
AWS_SECRET_ACCESS_KEY=your-aws-secret-key
AWS_S3_BUCKET=photo-album-bucket

# AWS SES
AWS_SES_FROM_EMAIL=noreply@photoalbum.com

# Rate Limiting
THROTTLE_TTL=60
THROTTLE_LIMIT=10

# File Upload
MAX_FILE_SIZE=10485760
ALLOWED_MIME_TYPES=image/jpeg,image/png,image/gif,image/webp

# Frontend URL (for CORS)
FRONTEND_URL=http://localhost:3001# photo-album-saas
# photo-album-saas
# photo-album-saas
# photo-album-saas
