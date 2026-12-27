# WSE Sydney — Precision Estimating

A conversion-focused web application redesign for **WSE Sydney**, offering professional water and sewer infrastructure estimating services across Greater Sydney and beyond. Built to improve lead generation, streamline Bill of Quantities (BOQ) requests, and give contractors a clearer experience.

**[Live Demo](https://wse-sydney-rebuild.vercel.app)**

## Features

- Multi-page marketing and service showcase (`About`, `Services`, `Service Details`, `Project Details`, `Locations`, `FAQ`)
- Interactive **Estimator** and **Request BOQ** workflows for contractor quote requests
- Admin login view (`AdminLogin`) and Express backend with SQLite persistence
- Email notifications via Resend
- Smooth UI transitions with Motion and Lucide icons

## Tech Stack

- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS 4, React Router 7, Motion, Lucide React
- **Backend:** Express, `better-sqlite3`, JWT & `bcryptjs`, Multer, Resend
- **AI Integration:** `@google/genai`

## Getting Started

### Prerequisites

- Node.js 20+

### Setup

```bash
git clone https://github.com/Abdullah-PyDev/WSE-Sydney-Rebuild.git
cd WSE-Sydney-Rebuild
npm install
cp .env.example .env
```

Fill in the variables in `.env`:

| Variable | Purpose |
| --- | --- |
| `GEMINI_API_KEY` | Gemini API key for AI-assisted features |
| `JWT_SECRET` | Secret key for signing auth tokens |

### Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Starts the app via `tsx server.ts` |
| `npm run start` | Runs `server.ts` with Node (`--experimental-strip-types`) |
| `npm run build` | Builds the frontend bundle with Vite |
| `npm run preview` | Previews the production build locally |
| `npm run lint` | Runs TypeScript type checking (`tsc --noEmit`) |

## Additional Documentation

See [`DJANGO_IMPLEMENTATION.md`](./DJANGO_IMPLEMENTATION.md) for notes on an alternative Django backend implementation.
