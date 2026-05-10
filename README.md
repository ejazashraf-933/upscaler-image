# Image UpScaler

Modern full-stack web application for AI-powered image upscaling with FastAPI backend and Next.js 15 frontend.

## Features

- **Authentication** - JWT tokens, 2FA (TOTP), email verification, Google OAuth
- **User Management** - Profile, password management, social login
- **Security** - Password hashing (bcrypt), JWT authentication
- **Modern Stack** - FastAPI, Next.js 15, React 19, TypeScript, PostgreSQL
- **Developer Experience** - Auto-generated API client, hot reload, type safety

## Tech Stack

**Backend:**

- Python 3.11, FastAPI 0.115, SQLModel
- PostgreSQL, SendGrid

**Frontend:**

- Next.js 15, React 19, TypeScript
- Tailwind CSS, shadcn/ui

## Quick Start

### Prerequisites

- Python 3.11+
- Node.js 18+
- PostgreSQL 13+
- pnpm

### Installation

1. **Clone and setup:**

   ```bash
   git clone https://github.com/triplek-tech/image-upscaler.git
   cd image-upscaler
   ```

2. **Backend:**

   ```bash
   # Create virtual environment
   python3 -m venv venv
   source venv/bin/activate

   # Install dependencies
   ./venv/bin/pip install -r requirements.txt

   # Configure environment
   cp .env.example .env
   # Edit .env with your settings

   # Run migrations
   alembic upgrade head

   # Start server
   ./venv/bin/python -m uvicorn main:app --reload
   ```

   Backend runs on http://localhost:8000

3. **Frontend:**

   ```bash
   cd frontend
   pnpm install
   pnpm generate-client  # Generate API client from backend
   pnpm dev
   ```

   Frontend runs on http://localhost:3000

## Development

### Code Formatting

```bash
# Python (required after every change)
./venv/bin/isort backend/ --profile black
./venv/bin/black backend/

# Frontend
cd frontend && pnpm lint
```

### Database Migrations

```bash
alembic revision --autogenerate -m "Description"
alembic upgrade head
```

### Testing

```bash
./venv/bin/pytest
```

## Architecture

This project follows a layered architecture pattern:

```
API Layer → Service Layer → DB Layer → Model Layer
```

- **One session per request, one commit per endpoint**
- **Centralized exception handling**
- **Modular system** with lazy-loaded feature modules

For detailed architecture guidelines, see [ARCHITECTURE.md](ARCHITECTURE.md).

## Documentation

- **ARCHITECTURE.md** - Complete backend architecture and patterns
- **CLAUDE.md** - Development guide and commands
- **frontend/DESIGN_SYSTEM.md** - Frontend design system
- **API Docs** - http://localhost:8000/docs (Swagger UI)

## Project Structure

```
image-upscaler/
├── backend/              # FastAPI application
│   ├── core/             # Core utilities (auth, db, email)
│   ├── modules/          # Feature modules (user, two_fa, forgot_password)
│   └── models.py         # Database models
├── frontend/             # Next.js 15 application
│   ├── app/              # App Router pages
│   ├── components/       # React components
│   ├── lib/              # Utilities (auth, token, error handling)
│   └── constants/        # Design tokens
├── main.py               # FastAPI entry point
├── alembic.ini           # Database migrations config
└── requirements.txt      # Python dependencies
```

## Environment Variables

Copy `.env.example` to `.env` and configure:

```bash
# Essential variables
APP_NAME=Image UpScaler
JWT_SECRET_KEY=your-secret-key
POSTGRES_DB=image_upscaler
POSTGRES_PASSWORD=your-password
SENDGRID_API_KEY=your-api-key
OTP_EXPIRY_MINUTES=10

# Google OAuth (optional)
GOOGLE_CLIENT_ID=your-client-id
GOOGLE_CLIENT_SECRET=your-client-secret
GOOGLE_LOGIN_REDIRECT_URI=http://localhost:8000/api/v1/user/google-login/callback
```

See `.env.example` for complete list.

## Deployment

### Docker

```bash
docker build -t image-upscaler:latest .
docker run -d -p 8000:8000 image-upscaler:latest
```

### Manual

1. Configure all environment variables
2. Run migrations: `alembic upgrade head`
3. Start backend: `uvicorn main:app`
4. Build frontend: `cd frontend && pnpm build`
5. Serve frontend with backend or separately

## Legacy Components (DO NOT MODIFY)

These directories are deprecated and should not be modified:

- `data-engineering/` - Legacy Azure Functions
- `web-app/` - Deprecated Django application
- `testing/` - Old test infrastructure

## License

Proprietary

## Support

- **Issues:** https://github.com/triplek-tech/imageupscalar/issues
- **Documentation:** See ARCHITECTURE.md and CLAUDE.md
