# Technology Stack & Architecture

## Overview
RollCall follows the same proven architecture as the timetracker application, utilizing Go for the backend, SQLite for data persistence, and a modern HTML-first approach with HTMX for interactivity.

## Core Technologies

### Backend
- **Language**: Go 1.25+
  - Simple, performant, excellent concurrency
  - Strong standard library
  - Easy deployment (single binary)

### Database
- **SQLite** with modernc.org/sqlite (pure Go implementation)
  - Zero configuration
  - Embedded database (no separate server)
  - Perfect for small-to-medium scale applications
  - Easy backup and migration
  - Each tenant could have separate DB file if needed

- **sqlc** for query generation
  - Type-safe SQL queries
  - Compile-time SQL verification
  - No runtime overhead
  - Automatic Go code generation from SQL

- **Goose** for migrations
  - Version control for database schema
  - Up/down migrations
  - Embedded in binary

### Web Framework
- **Echo v4** - Lightweight web framework
  - Fast router
  - Built-in middleware
  - Context-based request handling
  - WebSocket support (for future real-time features)

### Frontend
- **templ** - Type-safe HTML templates
  - Compile-time template checking
  - Go-based templating (not string-based)
  - Component-based architecture
  - Hot reload in development

- **HTMX 2.0** - HTML-first interactivity
  - No complex JavaScript framework needed
  - Progressive enhancement
  - Server-side rendering
  - Partial page updates

- **Tailwind CSS** - Utility-first CSS
  - Rapid UI development
  - Consistent design system
  - PurgeCSS for production builds
  - Mobile-first responsive design

### Authentication
- **Auth Service Provider** (Recommended: Clerk)
  - **Why Clerk over Auth0**:
    - Generous free tier (10,000 MAUs vs Auth0's 7,000)
    - Better developer experience
    - Built-in user management UI
    - Social logins included in free tier
    - No vendor lock-in (can export users)
  - **Alternative Options**:
    - Auth0: More enterprise features but restrictive free tier
    - Supabase Auth: Good if using Supabase for DB (not our case)
    - Firebase Auth: Good but ties to Google ecosystem
    - Self-hosted (Ory, Keycloak): More work, full control

- **Supported Login Methods**:
  - Email/Password
  - Google OAuth (for schools with Google Workspace)
  - Microsoft OAuth (for schools with Office 365)
  - Magic links (passwordless)

- **Session Management**:
  - Clerk handles JWT tokens
  - Secure session management
  - Built-in refresh token handling

### Development Tools
- **Air** - Live reload for Go
  - Auto-rebuild on file changes
  - Development productivity

- **Make** - Build orchestration
  - Consistent build commands
  - Task automation

## URL Structure & Routing

### Slug System
- **Organization Slugs**: `/org/[slug]` (e.g., `/org/lincoln-high`)
  - Auto-generated from organization name
  - User can customize during setup
  - Must be unique system-wide
  - Validation: lowercase, alphanumeric, hyphens only
  - Length: 3-50 characters

- **Club Slugs**: `/org/[org-slug]/club/[club-slug]`
  - Example: `/org/lincoln-high/club/robotics`
  - Scoped to organization (can reuse across orgs)
  - Auto-suggested based on club name
  - Customizable by organizer

- **Slug Claiming Process**:
  1. System suggests slug based on name
  2. Real-time availability check
  3. Alternative suggestions if taken
  4. User can modify and check availability
  5. Claim slug on confirmation
  6. Slug changes require admin approval (prevents hijacking)

## Project Structure

```
rollcall/
├── cmd/
│   ├── main.go           # Application entry point
│   ├── generate.go        # Code generation commands
│   └── slog.go           # Structured logging setup
├── service/
│   ├── server.go         # HTTP server setup
│   ├── handlers.go       # HTTP handlers
│   ├── middleware.go     # HTTP middleware
│   ├── auth/            # Authentication logic
│   │   ├── jwt.go
│   │   ├── oauth.go
│   │   └── handlers.go
│   ├── clubs/           # Club management
│   ├── attendance/      # Attendance tracking
│   ├── qr/             # QR code generation
│   ├── badges/         # Gamification system
│   └── models/         # Business logic models
├── storage/
│   ├── db.go            # Database connection
│   ├── migrations/      # SQL migrations (Goose)
│   │   ├── 001_initial_schema.sql
│   │   ├── 002_organizations.sql
│   │   ├── 003_clubs.sql
│   │   └── ...
│   ├── queries/         # SQL queries for sqlc
│   │   ├── users.sql
│   │   ├── clubs.sql
│   │   ├── attendance.sql
│   │   └── ...
│   ├── sqlc/           # Generated code (git-ignored)
│   └── sqlc.yaml       # sqlc configuration
├── views/
│   ├── layout.templ     # Base layout
│   ├── components/      # Reusable components
│   ├── auth/           # Auth pages
│   ├── dashboard/      # Dashboard views
│   ├── clubs/          # Club views
│   ├── attendance/     # Attendance views
│   └── *_templ.go      # Generated files
├── public/
│   ├── static/
│   │   ├── css/        # Compiled CSS
│   │   ├── js/         # JavaScript files
│   │   └── images/     # Static images
│   └── uploads/        # User uploads (logos)
├── internal/
│   ├── config/         # Configuration management
│   ├── qrcode/         # QR code utilities
│   ├── validator/      # Input validation
│   └── email/          # Email utilities (future)
├── scripts/            # Utility scripts
├── bin/               # Compiled binaries
├── tmp/               # Temporary files (Air)
├── .local/            # Local development data
│   └── data/          # SQLite databases
├── .air.toml          # Air configuration
├── Makefile           # Build commands
├── go.mod             # Go dependencies
├── package.json       # Node dependencies (Tailwind)
├── postcss.config.js  # PostCSS configuration
├── tailwind.config.js # Tailwind configuration
└── README.md          # Documentation
```

## Development Workflow

### Environment Setup
```bash
# Install Go 1.23+
# Install Node.js 18+ (for Tailwind)
# Install Air for hot reload
go install github.com/air-verse/air@latest

# Install sqlc
go install github.com/sqlc-dev/sqlc/cmd/sqlc@latest

# Install Goose
go install github.com/pressly/goose/v3/cmd/goose@latest

# Install templ
go install github.com/a-h/templ/cmd/templ@latest
```

### Development Commands
```makefile
make run        # Start dev server with hot reload
make generate   # Generate code (sqlc, templ)
make build      # Build production binary
make test       # Run tests
make migrate    # Run database migrations
make seed       # Seed development data
```

### Code Generation Pipeline
1. Write SQL queries in `storage/queries/`
2. Run `sqlc generate` to create type-safe Go code
3. Write templ templates in `views/`
4. Run `templ generate` to create Go code
5. Build CSS with Tailwind

## Database Design Philosophy

### Multi-Tenancy Strategy
- Shared database with tenant isolation via organization_id
- All tables include organization_id for scoping
- Composite indexes on (organization_id, primary_key)
- Option to migrate to separate databases per tenant

### Key Tables
- `organizations` - Top-level tenants
- `clubs` - Groups within organizations
- `users` - Global user accounts
- `memberships` - User-club relationships with roles
- `sessions` - Active check-in sessions with QR data
- `attendances` - Check-in records
- `badges` - Achievement definitions
- `user_badges` - Earned achievements

## Security Considerations

### Authentication Flow
1. User enters email/password or OAuth
2. Server validates credentials
3. JWT token generated with claims
4. Token stored in httpOnly cookie
5. Refresh token pattern for extended sessions

### Authorization
- Role-based access control (RBAC)
- Middleware checks on all routes
- Organization-scoped queries
- SQL injection prevention via sqlc

### QR Code Security
- Signed tokens with expiration
- HMAC verification
- Rate limiting on check-ins
- IP-based throttling

## Performance Optimizations

### Database
- Connection pooling
- Prepared statements via sqlc
- Strategic indexes
- Query optimization
- Consider read replicas for reporting

### Caching Strategy
- In-memory caching for:
  - User sessions
  - Organization settings
  - Badge definitions
- Redis for distributed cache (future)

### Frontend
- Server-side rendering
- Minimal JavaScript
- Lazy loading for images
- CDN for static assets
- Gzip compression

## Deployment Strategy

### Development
- Local SQLite database
- Air for hot reload
- Environment variables via .envrc

### Production
- Single binary deployment
- SystemD service
- Reverse proxy (Nginx/Caddy)
- Let's Encrypt SSL
- SQLite with WAL mode
- Regular backups to S3

### Monitoring
- Structured logging with slog
- Health check endpoints
- Prometheus metrics (future)
- Error tracking (Sentry alternative)

## Testing Strategy

### Unit Tests
- Table-driven tests
- Mock interfaces
- Test coverage > 80%

### Integration Tests
- Test database with migrations
- HTTP handler tests
- End-to-end workflows

### UI Tests
- Playwright for E2E tests
- Accessibility testing
- Mobile responsiveness

## Migration from Timetracker

### What We Keep
- Directory structure
- Technology stack
- Build system
- Development workflow
- Authentication pattern

### What Changes
- Domain models
- Business logic
- UI/UX design
- Specific features

## Future Considerations

### Scaling
- PostgreSQL migration path
- Horizontal scaling with load balancer
- Separate read/write databases
- Microservices architecture (if needed)

### Features
- WebSocket for real-time updates
- Mobile app with React Native
- API for third-party integrations
- Advanced analytics with ClickHouse
