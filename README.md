# LifeStock

A livestock health platform for Egyptian farmers, built in Arabic (RTL) as our ITI graduation
project. Farmers register their farms and animals, keep a vaccination record, describe symptoms and
get an AI-assisted diagnosis, report disease outbreaks, and receive reminders before a vaccination is
due. Admins review outbreaks, clinics and users from a separate dashboard.

## Features

**Farms and animals**
- Register a farm with location and contact details.
- Add animals per farm (cattle, sheep, goats) with age, weight, gender and photos.
- Animal profile page with health history, vaccinations and health cases.

**Health**
- Health cases: symptoms, photos, diagnosis and treatment, per animal.
- AI assistant: chat about symptoms, and image analysis of an animal photo.
- Vaccine advisor that suggests the vaccination schedule for the species and age.
- Vaccination records with due dates, and a daily cron job that sends reminders.

**Outbreaks**
- Farmers report suspected outbreaks; a cron job groups reports by area and time window and flags
  a likely outbreak.
- Nearby veterinary clinics are listed using the Geoapify API.

**Accounts**
- Register and log in with email and password, email verification, or Google.
- JWT access token (60 minutes) plus an HttpOnly refresh cookie (7 days).
- Roles: user, admin and sub-admin. The admin dashboard manages users, outbreaks, clinics and reviews.

**Other**
- Notifications (in-app, email and web push).
- Reviews and a contact form.
- Full Arabic RTL interface.

## Stack

| Layer | Choice |
| --- | --- |
| Frontend | React 19, Vite, React Router 6, Redux Toolkit, Tailwind CSS |
| Forms | react-hook-form with Zod validation |
| Charts | Recharts |
| Backend | Node.js, Express 5, Mongoose 9 (MongoDB) |
| Auth | JSON Web Tokens, bcrypt, Google OAuth |
| Files | Multer (animal photos, health case images, audio) |
| AI | Google Gemini (text and image), LangChain, Groq |
| Jobs | node-cron (vaccination reminders, outbreak detection) |
| Notifications | Nodemailer (Gmail), web-push |
| Maps | Geoapify |

## Structure

```
backend/
  config/         database, JWT, mailer, Gemini, Firebase
  controllers/    request handlers per module
  models/         Mongoose schemas
  routes/         Express route files
  services/       notification and AI services
  knowledge-base/ diseases, vaccines and vet directorates (JSON)
  middlewares/    auth, uploads, validation
frontend/
  src/pages/      Home, Auth, Farms, Animals, Diagnosis, Outbreaks, Reviews, admin, dashboard
  src/features/   Redux slices per feature
  src/services/   Axios instances and API calls
  src/components/ shared and admin components
postman/          collection and environment for the API
```

## Getting started

### Requirements

- Node.js 20 or newer
- MongoDB (local or Atlas)

### Backend

```bash
cd backend
npm install
npm run dev          # http://localhost:5000
```

Create `backend/.env` with:

```env
MONGO_URI=mongodb://127.0.0.1:27017/lifestock
JWT_ACCESS_SECRET=change-me
JWT_REFRESH_SECRET=change-me
FRONTEND_URL=http://localhost:5173
EMAIL_USER=you@gmail.com
EMAIL_PASS=app-password
GEMINI_API_KEY=
GROQ_API_KEY=
GEOAPIFY_API_KEY=
GOOGLE_CLIENT_ID=
VAPID_PUBLIC_KEY=
VAPID_PRIVATE_KEY=
VAPID_EMAIL=
ADMIN_SEED_PASSWORD=
```

Optional tuning values: `GEMINI_MODEL`, `GEMINI_EMBEDDING_MODEL`, `OUTBREAK_WINDOW_HOURS`,
`OUTBREAK_CASE_THRESHOLD`, `OUTBREAK_REJECTION_COOLDOWN_HOURS`, `CONSULTATION_DEDUP_HOURS`.

Seed the first admin account:

```bash
npm run seed:admin
```

### Frontend

```bash
cd frontend
npm install
npm run dev          # http://localhost:5173
```

Create `frontend/.env` with:

```env
VITE_API_BASE_URL=http://localhost:5000/api
VITE_GOOGLE_CLIENT_ID=
VITE_VAPID_PUBLIC_KEY=
```

### API

The Postman collection in `postman/` covers the main routes: auth, users, onboarding, farms,
animals, vaccinations, vaccine advisor, health cases, outbreaks, clinics, reviews, notifications,
contact and admin.

## Notes

- `backend/init` and `frontend/init` are small setup scripts that run before `dev` and `start`; they
  make sure the folders the app writes to exist.
- The AI features need a Gemini key. Without it the rest of the app still runs; only diagnosis and
  image analysis fail.
- The seed data in `backend/knowledge-base` is a starter list of diseases and vaccines, not a
  medical reference.
