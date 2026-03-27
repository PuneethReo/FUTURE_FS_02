# 🚀 LeadFlow – Mini CRM System

A full-stack CRM application for managing leads with a React frontend, Node.js/Express backend, MongoDB database, and JWT authentication.

---

## 📁 Project Structure

```
mini-crm/
├── package.json                  ← Root convenience scripts
│
├── server/                       ← Node.js + Express Backend
│   ├── index.js                  ← Entry point (server start, DB connect, seed admin)
│   ├── package.json
│   ├── .env                      ← Your environment variables (create from .env.example)
│   ├── .env.example
│   ├── seed.js                   ← Optional: populate sample lead data
│   ├── models/
│   │   ├── User.js               ← Mongoose User schema
│   │   └── Lead.js               ← Mongoose Lead schema (with embedded notes)
│   ├── middleware/
│   │   └── auth.js               ← JWT auth + requireAdmin guard
│   └── routes/
│       ├── authRoutes.js         ← POST /login, GET /me
│       └── leadRoutes.js         ← Full CRUD + notes + stats + search/filter
│
└── client/                       ← React + Vite Frontend
    ├── index.html
    ├── vite.config.js            ← Proxies /api → localhost:3001
    ├── tailwind.config.js
    ├── postcss.config.js
    ├── package.json
    └── src/
        ├── main.jsx
        ├── App.jsx               ← Root component
        ├── index.css             ← Tailwind + CSS variables
        ├── hooks/
        │   ├── useAuth.js        ← Login, logout, session restore
        │   └── useLeads.js       ← CRUD + filter state
        ├── utils/
        │   ├── api.js            ← Fetch wrapper with JWT header
        │   ├── cn.js             ← Tailwind class merger
        │   └── formatTime.js     ← Relative/absolute date formatting
        └── components/
            ├── Layout.jsx        ← Sidebar navigation shell
            ├── LoginPage.jsx     ← Auth screen
            ├── StatsCards.jsx    ← Dashboard KPI cards
            ├── LeadTable.jsx     ← Filterable, searchable lead table
            ├── LeadDetailPanel.jsx ← Slide-in panel with notes & status
            ├── AddLeadModal.jsx  ← Create lead form
            ├── EditLeadModal.jsx ← Edit lead form
            ├── Analytics.jsx     ← Recharts pie + bar charts
            ├── Settings.jsx      ← Profile & app info
            └── ui/
                ├── button.jsx
                ├── input.jsx
                ├── badge.jsx
                ├── select.jsx
                └── toast.jsx
```

---

## ⚙️ Prerequisites

Make sure these are installed on your machine:

| Tool | Version | Check |
|------|---------|-------|
| Node.js | 18+ | `node -v` |
| npm | 9+ | `npm -v` |
| MongoDB | 6+ (local) | `mongod --version` |

> **No local MongoDB?** Use [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) (free tier) and paste your connection string into `.env`.

---

## 🛠️ Setup Instructions

### Step 1 — Clone / Extract

```bash
# If you downloaded a ZIP, extract it, then:
cd mini-crm
```

### Step 2 — Configure Backend Environment

```bash
cd server
cp .env.example .env
```

Open `server/.env` and verify (defaults work for local MongoDB):

```env
PORT=3001
MONGO_URI=mongodb://localhost:27017/mini-crm
JWT_SECRET=leadflow_super_secret_key_2024
JWT_EXPIRES_IN=24h
```

### Step 3 — Install Backend Dependencies

```bash
# from the server/ directory
npm install
```

### Step 4 — Install Frontend Dependencies

```bash
# open a new terminal, from the project root:
cd client
npm install
```

---

## ▶️ Running the Application

You need **two terminal windows** running simultaneously.

### Terminal 1 — Start the Backend

```bash
cd server
npm run dev
```

Expected output:
```
✅ MongoDB Connected
✅ Default admin seeded: admin@puneethreos.com / admin123
🔥 Mini CRM Backend running on http://localhost:3001
```

### Terminal 2 — Start the Frontend

```bash
cd client
npm run dev
```

Expected output:
```
  VITE v5.x  ready in xxx ms
  ➜  Local:   http://localhost:5173/
```

### Open the App

Navigate to **http://localhost:5173** in your browser.

---

## 🔐 Login Credentials

| Field | Value |
|-------|-------|
| Email | `admin@puneethreos.com` |
| Password | `admin123` |

---

## 🌱 Seed Sample Data (Optional)

To populate the database with 10 sample leads:

```bash
cd server
node seed.js
```

---

## 🔌 API Reference

All endpoints are prefixed with `/api`. Protected routes require:
```
Authorization: Bearer <jwt_token>
```

### Auth

| Method | Endpoint | Body | Description |
|--------|----------|------|-------------|
| POST | `/api/auth/login` | `{ email, password }` | Login → returns `{ token, user }` |
| GET | `/api/auth/me` | — | Get current user |

### Leads (all protected)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/leads` | List leads (supports `?status=`, `?search=`, `?startDate=`, `?endDate=`) |
| GET | `/api/leads/stats` | Get counts per status |
| GET | `/api/leads/:id` | Get single lead |
| POST | `/api/leads` | Create lead |
| PUT | `/api/leads/:id` | Update lead |
| DELETE | `/api/leads/:id` | Delete lead *(admin only)* |
| POST | `/api/leads/:id/notes` | Add note to lead |
| DELETE | `/api/leads/:id/notes/:noteId` | Remove note |

---

## 🧪 Testing the API (with curl)

**Login:**
```bash
curl -X POST http://localhost:3001/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@puneethreos.com","password":"admin123"}'
```

**Create a lead** (replace `<TOKEN>` with the token from login):
```bash
curl -X POST http://localhost:3001/api/leads \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <TOKEN>" \
  -d '{"name":"Test Lead","email":"test@example.com","phone":"+1 555 000 1234","source":"Website","status":"new"}'
```

**Get all leads:**
```bash
curl http://localhost:3001/api/leads \
  -H "Authorization: Bearer <TOKEN>"
```

**Get stats:**
```bash
curl http://localhost:3001/api/leads/stats \
  -H "Authorization: Bearer <TOKEN>"
```

---

## ✨ Features

- **🔐 JWT Authentication** — login-protected dashboard, token stored in localStorage
- **📋 Lead Management** — create, view, edit, delete leads
- **🔍 Search & Filter** — filter by status, date range, or free-text search
- **📝 Notes** — add/remove timestamped notes per lead
- **📊 Analytics** — live pie chart (status distribution) + bar chart (monthly trend)
- **⚡ Stats Cards** — real-time counts for Total, New, Contacted, Converted, Lost
- **🎨 Dark UI** — Tailwind CSS dark theme with orange accent

---

## 🛡️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18, Vite, Tailwind CSS |
| Charts | Recharts |
| Backend | Node.js, Express |
| Database | MongoDB, Mongoose |
| Auth | JWT (jsonwebtoken), bcryptjs |
| Validation | express-validator |
