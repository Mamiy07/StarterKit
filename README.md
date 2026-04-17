# 🚀 Next.js Starter Kit

Production-ready starter with auth, database, and UI pre-configured.

---

## ✨ Tech Stack

- Next.js 16
- React 19
- Tailwind CSS 4
- NextAuth (Google + GitHub)
- Prisma ORM
- shadcn/ui
- TypeScript

---

## ⚡ Features

- 🔐 Google & GitHub Authentication
- 🧠 Prisma + Database setup
- 🛡️ Middleware ready
- 🎨 UI components pre-configured
- 🌙 Dark mode support

---

## 🛠️ Setup

### 1. Clone

```bash
git clone https://github.com/your-username/starterkit.git
cd starterkit
```

### 2. Install

```bash
npm install
```

### 3. Environment Variables

Create `.env` in root:

```env
DATABASE_URL="your_database_url"

NEXTAUTH_SECRET="your_secret"
NEXTAUTH_URL="http://localhost:3000"

GOOGLE_CLIENT_ID="your_google_client_id"
GOOGLE_CLIENT_SECRET="your_google_client_secret"

GITHUB_ID="your_github_client_id"
GITHUB_SECRET="your_github_client_secret"
```

---

## 🔑 OAuth Setup

### Google

- Create a project in [Google Cloud Console](https://console.cloud.google.com)
- Create OAuth credentials
- Add redirect URL:

```
http://localhost:3000/api/auth/callback/google
```

### GitHub

- Go to [GitHub Developer Settings](https://github.com/settings/developers)
- Create an OAuth App
- Add callback URL:

```
http://localhost:3000/api/auth/callback/github
```

---

## 🧬 Prisma

```bash
npx prisma generate
npx prisma migrate dev
```

Optional — open Prisma Studio:

```bash
npx prisma studio
```

---

## ▶️ Run

```bash
npm run dev
```

App: [http://localhost:3000](http://localhost:3000)

---

## 📁 Structure

```
/app
/components
/lib
/prisma
/public
```

---

## 📜 Scripts

```bash
npm run dev       # Start dev server
npm run build     # Build for production
npm run start     # Start production server
npm run lint      # Run ESLint
```

---

## 🚀 Deploy

1. Set all env vars on your hosting platform
2. Update `NEXTAUTH_URL`:

```env
NEXTAUTH_URL="https://your-domain.com"
```

3. Run migrations:

```bash
npx prisma migrate deploy
```

---

## 📄 License

MIT
