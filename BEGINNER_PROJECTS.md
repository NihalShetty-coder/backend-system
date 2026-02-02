# Beginner Projects to Learn the Master Backend Template

This guide gives you small projects to learn each backend concept. Build them in order, then combine everything into the master template.

## How to Use This Guide
- Build **one project at a time**.
- Keep each project in its own folder.
- Write down what you learned before moving on.
- After finishing all projects, assemble the master template.

---

## Project 1: User Auth Mini‑App
**Learn:** JWT, refresh tokens

### Goal
Implement signup, login, and a protected route.

### Must-Have Endpoints
- `POST /auth/register`
- `POST /auth/login`
- `POST /auth/refresh`
- `GET /me` (protected)

### Data Model (Example)
- `User(id, name, email, passwordHash, createdAt)`
- `RefreshToken(id, userId, token, expiresAt)`

### Key Concepts
- Hashing passwords
- Access vs refresh tokens
- Protecting routes

---

## Project 2: RBAC Blog Dashboard
**Learn:** Users + Roles (RBAC)

### Goal
Restrict actions based on roles.

### Roles
- `Admin`: create, edit, delete posts
- `Editor`: create, edit
- `User`: read only

### Must-Have Endpoints
- `POST /posts` (Admin/Editor)
- `PUT /posts/:id` (Admin/Editor)
- `DELETE /posts/:id` (Admin only)
- `GET /posts` (public)

### Key Concepts
- Role middleware
- Permission checks per route

---

## Project 3: Contact Form API
**Learn:** Validation + Error Handling

### Goal
Validate input and return clean errors.

### Must-Have Endpoint
- `POST /contact`

### Validation Rules
- name: required, min 2 chars
- email: valid format
- message: min 10 chars

### Key Concepts
- Central error handler
- Consistent error format

---

## Project 4: API Shield
**Learn:** Logging + Rate Limiting

### Goal
Log all requests and rate limit abusive clients.

### Must-Have Features
- Request logs (method, path, status, duration)
- Rate limiting (e.g., 100 requests/15 min)

### Key Concepts
- Middleware order
- Log formatting

---

## Project 5: Prisma CRUD App
**Learn:** Database + ORM (Prisma)

### Goal
CRUD API with Prisma + PostgreSQL.

### Data Model
- `Product(id, name, price, createdAt)`

### Endpoints
- `POST /products`
- `GET /products`
- `GET /products/:id`
- `PUT /products/:id`
- `DELETE /products/:id`

### Key Concepts
- Prisma schema
- Migrations

---

## Project 6: File Upload Service
**Learn:** File Upload

### Goal
Upload files and return a public URL.

### Endpoint
- `POST /upload`

### Storage Options
- Local (for learning)
- Cloudflare R2 or S3 (production)

### Key Concepts
- Multipart form-data
- Secure upload handling

---

## Project 7: Email Notification System
**Learn:** Email/Notifications

### Goal
Send email after signup.

### Endpoint
- `POST /auth/register` triggers email

### Key Concepts
- SMTP or API provider (Resend/SendGrid)
- Error handling for email failures

---

## Project 8: Admin Stats API
**Learn:** Admin Stats Endpoints

### Goal
Return counts and recent activity for admin dashboard.

### Endpoint
- `GET /admin/stats`

### Example Response
```
{
  "users": 120,
  "posts": 45,
  "orders": 18,
  "recentUsers": [
    { "id": "...", "email": "..." }
  ]
}
```

### Key Concepts
- Aggregation queries
- Admin-only access

---

## Project 9: Mini SaaS (Capstone)
**Learn:** Reuse everything

### Goal
Combine modules into a small SaaS backend.

### Features
- Auth + RBAC
- Products/Plans
- Subscriptions (mocked)
- Admin stats
- Email notifications

### Key Concepts
- Module-based architecture
- Clean separation of concerns

---

## Optional Projects (For Advanced Freelancing Needs)

### Project 10: Payments + Subscriptions
**Learn:** Payments, webhooks, billing logic

**Goal**
Implement checkout + subscription status updates.

**Must-Have Endpoints**
- `POST /billing/checkout`
- `POST /billing/webhook`
- `GET /billing/status`

**Key Concepts**
- Webhook verification
- Subscription lifecycle

---

### Project 11: Real‑Time Notifications
**Learn:** WebSockets or Server-Sent Events (SSE)

**Goal**
Push live updates to users.

**Must-Have Endpoints**
- `GET /events/stream` (SSE) or `WS /events`

**Key Concepts**
- Connection management
- Event broadcasting

---

### Project 12: Audit Logs
**Learn:** Tracking system changes

**Goal**
Record who changed what and when.

**Must-Have Endpoints**
- `GET /admin/audit-logs`

**Key Concepts**
- Immutable logging
- Admin-only access

---

# Build the Master Backend Template (After All Projects)

## Step 1: Create Core Modules
- auth
- users
- roles
- validation
- errors
- logging
- rate limiting

## Step 2: Create Optional Modules
- products
- bookings
- orders
- notifications
- admin stats

## Step 3: Standardize Structure
```
backend-template/
  src/
    core/
    modules/
    config/
    middleware/
    utils/
  prisma/
  tests/
```

## Step 4: Add Deployment Scripts
- Vercel/Railway/Render
- .env.example

---

If you want, I can generate a starter repository with these folders and placeholder files.
