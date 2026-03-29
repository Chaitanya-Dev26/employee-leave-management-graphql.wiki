<html><head></head><body><h1>Employee Leave Management System — Wiki</h1>
<p>Welcome to the official wiki for the <strong>Employee Leave Management System</strong> — a full-stack Node.js + Apollo GraphQL + SQLite project with a dashboard-style frontend.</p>

## 📚 Table of Contents

1. [[Project Overview](https://claude.ai/chat/b8ebda76-198a-41d4-b9a6-ff0880247cee#1-project-overview)](#1-project-overview)
2. [[Tech Stack](https://claude.ai/chat/b8ebda76-198a-41d4-b9a6-ff0880247cee#2-tech-stack)](#2-tech-stack)
3. [[Folder Structure](https://claude.ai/chat/b8ebda76-198a-41d4-b9a6-ff0880247cee#3-folder-structure)](#3-folder-structure)
4. [[Database Schema](https://claude.ai/chat/b8ebda76-198a-41d4-b9a6-ff0880247cee#4-database-schema)](#4-database-schema)
5. [[GraphQL API Reference](https://claude.ai/chat/b8ebda76-198a-41d4-b9a6-ff0880247cee#5-graphql-api-reference)](#5-graphql-api-reference)
6. [[Business Logic & Rules](https://claude.ai/chat/b8ebda76-198a-41d4-b9a6-ff0880247cee#6-business-logic--rules)](#6-business-logic--rules)
7. [[Local Setup](https://claude.ai/chat/b8ebda76-198a-41d4-b9a6-ff0880247cee#7-local-setup)](#7-local-setup)
8. [[Frontend Pages](https://claude.ai/chat/b8ebda76-198a-41d4-b9a6-ff0880247cee#8-frontend-pages)](#8-frontend-pages)
9. [[Contributing](https://claude.ai/chat/b8ebda76-198a-41d4-b9a6-ff0880247cee#9-contributing)](#9-contributing)
10. [[Roadmap](https://claude.ai/chat/b8ebda76-198a-41d4-b9a6-ff0880247cee#10-roadmap)](#10-roadmap)
11. [[FAQ](https://claude.ai/chat/b8ebda76-198a-41d4-b9a6-ff0880247cee#11-faq)](#11-faq)

---

## 1. Project Overview

This system automates the full employee leave lifecycle — from application to manager approval — in a single, zero-config Node.js app.

**What it does:**

| Feature | Details |
|---|---|
| Leave Application | Employees apply with date range, leave type, and reason |
| Balance Validation | Server checks remaining days before accepting a request |
| Overlap Prevention | Duplicate or overlapping requests are blocked at the API layer |
| Manager Approval | Dedicated portal to approve or reject pending requests |
| Auto Deduction | Leave balance is decremented automatically on approval |
| GraphQL API | All data exposed via Apollo Server — use the Sandbox to explore |

**Design philosophy:**
- Business logic lives in `resolvers.js` — never in the frontend
- `models/` contains raw SQL only — no validation, no rules
- The UI is plain HTML/CSS/JS to keep focus on backend architecture
- Seeded sample data means any developer sees real data on first run

---

## 2. Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| Runtime | Node.js v18+ | Server-side JavaScript |
| HTTP Server | Express | Routing, middleware, static files |
| API Layer | Apollo Server (GraphQL) | Schema, resolvers, Sandbox playground |
| Database | SQLite | Zero-setup file-based relational database |
| Frontend | HTML5 + CSS3 + Vanilla JS | Dashboard UI — no build step needed |

---

## 3. Folder Structure

```
employee-leave-management-system/
│
├── server.js           # Entry point — wires Express + Apollo
├── schema.js           # GraphQL SDL — the full API contract
├── resolvers.js        # All business logic (queries + mutations)
├── package.json
│
├── database/
│   └── db.js           # SQLite init, CREATE TABLE, seed data
│
├── models/             # Raw SQL helpers — one file per table
│   ├── Employee.js
│   ├── LeaveType.js
│   ├── LeaveBalance.js
│   ├── LeaveRequest.js
│   └── Approval.js
│
└── frontend/
    ├── index.html          # Redirects to dashboard
    ├── dashboard.html      # Balances + full history
    ├── apply-leave.html    # Multi-step leave application
    ├── leave-requests.html # Manager approval portal
    ├── leave-balance.html  # Balance enquiry
    ├── style.css           # CSS variables + sidebar layout
    └── script.js           # Shared graphqlFetch() helper + utils
```

### File responsibilities at a glance

| File | Owns |
|---|---|
| `server.js` | HTTP server, Apollo middleware, static serving |
| `schema.js` | GraphQL types, Query, Mutation definitions |
| `resolvers.js` | All validation, rule enforcement, DB calls |
| `database/db.js` | Schema migrations + seed data |
| `models/*.js` | Raw SQL — `getAll`, `getById`, `create`, etc. |
| `frontend/script.js` | `graphqlFetch(query, variables)` used by all pages |
| `frontend/style.css` | CSS custom properties, sidebar, card components |

---

## 4. Database Schema

SQLite is used with a flat, simple schema. All tables are created in `database/db.js` on startup. Deleting `leave.db` and restarting fully resets + re-seeds the database.

### Entity Relationship Overview

```
employees ──< leave_balances >── leave_types
    │                                │
    └──< leave_requests >────────────┘
              │
              └──< approvals
```

---

### `employees`

| Column | Type | Notes |
|---|---|---|
| id | INTEGER PK | Auto-increment |
| name | TEXT | Full name |
| role | TEXT | `manager` or `employee` — controls who can approve |

---

### `leave_types`

| Column | Type | Notes |
|---|---|---|
| id | INTEGER PK | Auto-increment |
| name | TEXT | e.g. Sick Leave, Casual Leave, Annual Leave |

---

### `leave_balances`

| Column | Type | Notes |
|---|---|---|
| id | INTEGER PK | |
| employee_id | FK → employees | Which employee |
| leave_type_id | FK → leave_types | Which leave type |
| balance | INTEGER | Remaining days; decremented on approval |

---

### `leave_requests`

| Column | Type | Notes |
|---|---|---|
| id | INTEGER PK | |
| employee_id | FK → employees | The requester |
| leave_type_id | FK → leave_types | Type of leave applied |
| start_date | TEXT | ISO format `YYYY-MM-DD` |
| end_date | TEXT | ISO format `YYYY-MM-DD` |
| status | TEXT | `PENDING` / `APPROVED` / `REJECTED` |
| reason | TEXT | Optional text from employee |

---

### `approvals`

| Column | Type | Notes |
|---|---|---|
| id | INTEGER PK | |
| leave_request_id | FK → leave_requests | Which request was acted on |
| approved_by | FK → employees | Manager who acted |
| status | TEXT | `APPROVED` or `REJECTED` |
| comments | TEXT | Optional manager comment |

---

## 5. GraphQL API Reference

**Endpoint:** `http://localhost:4000/graphql`

Open this URL in a browser to access the **Apollo Sandbox** — an interactive explorer where you can run queries and mutations live.

---

### Queries

```graphql
# All employees
employees: [Employee]

# Single employee
employee(id: ID!): Employee

# Leave type catalog
leaveTypes: [LeaveType]

# All balances for an employee
leaveBalances(employeeId: ID!): [LeaveBalance]

# All leave requests with status
leaveRequests: [LeaveRequest]

# Single request detail
leaveRequest(id: ID!): LeaveRequest

# Pending requests only — used by manager portal
pendingRequests: [LeaveRequest]
```

---

### Mutations

```graphql
# Apply for leave
applyLeave(
  employeeId: ID!
  leaveTypeId: ID!
  startDate: String!
  endDate: String!
  reason: String
): LeaveRequest

# Approve a request (manager only)
approveLeave(
  leaveRequestId: ID!
  approvedBy: ID!
  comments: String
): Approval

# Reject a request (manager only)
rejectLeave(
  leaveRequestId: ID!
  approvedBy: ID!
  comments: String
): Approval
```

---

### Example — Apply for Leave

```graphql
mutation {
  applyLeave(
    employeeId: "2"
    leaveTypeId: "1"
    startDate: "2026-04-10"
    endDate: "2026-04-12"
    reason: "Family function"
  ) {
    id
    status
    startDate
    endDate
  }
}
```

### Example — Approve a Request

```graphql
mutation {
  approveLeave(
    leaveRequestId: "5"
    approvedBy: "1"
    comments: "Approved. Have a good break."
  ) {
    id
    status
  }
}
```

---

## 6. Business Logic & Rules

All rules live in `resolvers.js`. The API is safe regardless of which client calls it — the frontend never validates anything.

---

### Rule 1 — Overlap Prevention

Before inserting a leave request, the resolver fetches all `APPROVED` or `PENDING` requests for the same employee and leave type. If the incoming date range overlaps any of them, it throws:

```
Error: Leave already applied for overlapping dates.
```

---

### Rule 2 — Balance Validation

The resolver checks:

```
requested days = endDate - startDate + 1
remaining balance >= requested days  →  proceed
remaining balance <  requested days  →  throw error
```

Error thrown:

```
Error: Insufficient leave balance.
```

---

### Rule 3 — Role-Based Approval

`approveLeave` and `rejectLeave` check that the `approvedBy` employee has `role = 'manager'`. Any non-manager attempting approval receives:

```
Error: Only managers can approve leave requests.
```

---

### Rule 4 — Automatic Balance Deduction

On approval, the resolver calls `LeaveBalance.deductBalance(employeeId, leaveTypeId, days)`. This runs an `UPDATE` subtracting the approved days from the balance. No balance change occurs on rejection.

---

### Status Flow

```
applyLeave()
     │
     ▼
 [ PENDING ]
     │
     ├── approveLeave()  ──►  [ APPROVED ]  ← balance deducted here
     │
     └── rejectLeave()   ──►  [ REJECTED ]  ← no balance change
```

---

## 7. Local Setup

### Prerequisites

- Node.js v18+
- npm v9+
- No database setup — SQLite file is auto-created on first run

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/your-username/employee-leave-management-system.git
cd employee-leave-management-system

# 2. Install dependencies
npm install

# 3. Start the server
node server.js

# 4. Open in your browser
#   App UI:           http://localhost:4000
#   GraphQL Sandbox:  http://localhost:4000/graphql
```

### Reset to clean state

```bash
# Delete the database file and restart
rm leave.db
node server.js
# All tables and seed data are recreated automatically
```

---

### Sample Data (auto-seeded)

| ID | Name | Role | Use For |
|---|---|---|---|
| 1 | Alice Manager | `manager` | Approving / rejecting requests |
| 2 | Bob Employee | `employee` | Applying for leave |
| 3 | Charlie Dev | `employee` | Applying for leave |

---

## 8. Frontend Pages

All pages communicate with the backend via GraphQL HTTP POST to `/graphql`. The shared helper in `script.js` is:

```js
// Used on every page
graphqlFetch(query, variables)
```

| Page | URL | Key GraphQL Calls | Description |
|---|---|---|---|
| Dashboard | `/dashboard.html` | `leaveBalances`, `leaveRequests` | Overview — balances + full history |
| Apply Leave | `/apply-leave.html` | `employee`, `leaveBalances`, `applyLeave` | Step 1: verify ID → Step 2: pick dates → Step 3: submit |
| Manager Portal | `/leave-requests.html` | `pendingRequests`, `approveLeave`, `rejectLeave` | Review and action pending requests |
| Balance Check | `/leave-balance.html` | `leaveBalances` | Enquiry page for any employee ID |

---

## 9. Contributing

### Where to make changes

| What you want to do | Where to touch |
|---|---|
| Add a new DB table | `database/db.js` |
| Add a new entity | New file in `models/` (SQL helpers only) |
| Add a new API field/query | `schema.js` + `resolvers.js` |
| Add a new UI page | `frontend/` + link it in the sidebar |
| Change a business rule | `resolvers.js` only |

---

### Coding conventions

- Use `async/await` — no raw Promise chains or callbacks
- Model files export plain async functions — no classes, no validation
- Resolver errors must throw with a descriptive message string
- CSS: always use variables from `:root` in `style.css`, never hard-coded colour values
- Commit format: use Conventional Commits — `feat:`, `fix:`, `docs:`, `refactor:`

---

### Running a quick smoke test

```bash
# Start server
node server.js

# In another terminal — check the API is live
curl -X POST http://localhost:4000/graphql \
  -H "Content-Type: application/json" \
  -d '{"query":"{ employees { id name role } }"}'
```

Expected: JSON with Alice, Bob, and Charlie.

---

## 10. Roadmap

- [ ] JWT authentication — employees see only their own data
- [ ] Pagination on `leaveRequests`
- [ ] Email notifications on approval/rejection (Nodemailer)
- [ ] Unit tests for resolvers (Jest + test SQLite DB)
- [ ] React frontend
- [ ] Docker support
- [ ] PostgreSQL migration for production

Want to pick up one of these? Open an issue and comment — happy to discuss approach before you start coding.

---

## 11. FAQ

**Where is the database file?**
SQLite creates `leave.db` in the project root on first run. You can delete it and restart to get a fresh database with seed data.

**How do I add a new leave type?**
Insert a row into the `leave_types` table and add corresponding rows to `leave_balances` for each employee. You can do this via a seed mutation in `db.js` or directly via the GraphQL `mutation` (if you add one).

**Can I use PostgreSQL instead of SQLite?**
Yes. Replace the SQLite driver in `database/db.js` with `pg` and update the SQL in each `models/` file. The resolver layer does not need to change — it only calls model functions.

**Why is business logic in `resolvers.js` and not in `models/`?**
Models are kept as thin as possible (raw SQL only) so they can be reused across different resolvers without carrying rules. This separation also makes rules easy to test in isolation.

**Why Vanilla JS on the frontend instead of React?**
The project is intentionally focused on backend architecture. A React frontend is a great first contribution task — see the Roadmap above.

**Is the API publicly accessible?**
No. By default it runs on `localhost:4000`. To deploy publicly, add authentication middleware in `server.js` and restrict CORS origins accordingly.
