# NexaForge Portfolio — MERN Stack

Production-grade enterprise software portfolio with full CMS.

## Structure

```
/                     # Client (React + Vite)
├── src/
│   ├── components/   # Reusable UI
│   ├── pages/        # Route pages + admin panel
│   ├── hooks/        # Custom hooks
│   ├── context/      # Auth context
│   ├── services/     # Axios API layer
│   └── utils/        # Helpers
└── server/           # Node + Express backend
    ├── controllers/
    ├── models/
    ├── routes/
    ├── middleware/
    └── utils/
```

## Setup

### Prerequisites
- Node.js 20+
- MongoDB Atlas account
- Cloudinary account
- Gmail account with App Password

### 1. Client (this directory)

```bash
npm install
cp .env.example .env  # edit VITE_API_URL if needed
npm run dev
```

### 2. Server

```bash
cd server
npm install
# Edit server/.env with your real credentials
npm run dev
```

### 3. Seed database

```bash
cd server
node seed.js
# Creates admin user: admin@example.com / Admin@123
# Seeds 6 projects, 4 blog posts, 5 team members
```

## URLs
- Frontend: http://localhost:5173
- Backend API: http://localhost:5000/api
- Admin panel: http://localhost:5173/admin

## Key Features
- 8 public pages with Framer Motion animations
- Full admin CMS (projects, blog, team, inquiries, settings)
- JWT auth (access token in memory + refresh token httpOnly cookie)
- Cloudinary image uploads
- Nodemailer contact form
- Dark/light mode
- React Query data caching
- Per-page SEO with React Helmet Async
- Rate limiting, Helmet.js security headers, CORS
