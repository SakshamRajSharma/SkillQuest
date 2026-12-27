# SkillQuest 🚀

**Discover opportunities. Build skills. Gain experience.**

SkillQuest is a student-focused platform designed to help learners discover opportunities that match their interests and skills. It brings opportunity discovery, skill development, and experience tracking together in one place.

## ✨ What SkillQuest aims to offer

- **Explore opportunities** — discover hackathons, competitions, internships, and other student opportunities.
- **Skill matching** — compare your skills with opportunity requirements.
- **Learning guidance** — identify skill gaps and find areas to improve.
- **Student profiles** — showcase skills and experience.
- **Save opportunities** — keep track of opportunities you want to revisit.
- **Personal dashboard** — access your activity and relevant information in one place.

## 🧰 Tech stack

- React 19
- TypeScript
- Vite
- Supabase
- React Router
- Tailwind CSS
- Framer Motion

## 💻 Run locally

### Prerequisites
- Node.js (LTS recommended)
- npm

### 1. Clone the repository

```bash
git clone https://github.com/SakshamRajSharma/SkillQuest.git
cd SkillQuest
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a local `.env` file in the project root and add the configuration required by your Supabase and authentication setup.

Do not commit your `.env` file or expose private credentials. In particular, keep the Supabase service-role key on the server only; never place it in client-side code.

### 4. Start the development server

```bash
npm run dev
```

### 5. Build for production

```bash
npm run build
```

## 📁 Project structure

- `src/components/` — reusable interface components
- `src/contexts/` — application context providers
- `src/pages/` — application pages
- `src/lib/` — shared utilities, types, and service integrations
- `api/` — server-side API routes
- `public/` — static assets

## 🔐 Configuration and deployment

The project includes Supabase integration and a Vercel configuration. Add the required environment variables in your local environment or deployment platform before using connected backend features. Review authentication callback URLs and API configuration before deploying.

## 🤝 Contributing

Suggestions and improvements are welcome. Fork the repository, create a feature branch, and open a pull request with a clear description of your changes.

## 📌 Project status

This project is a work in progress. Features that depend on external services require valid project credentials and backend configuration.

---

**Built to help students turn their skills into opportunities.**
