# SeoPilot

> Full-stack SEO expert portfolio and services web application built with React, Vite, Express, TypeScript, Tailwind CSS, Drizzle ORM, and OpenAI integration.

[![Live Demo](https://img.shields.io/badge/Live_Demo-seo--pilot.vercel.app-0ea5e9?style=for-the-badge)](https://seo-pilot.vercel.app)
[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)

---

## Overview

SeoPilot is a full-stack web application showcasing specialized SEO services, technical SEO landing pages, case studies, client testimonials, and lead-generation flows.

## Tech Stack

- **Frontend:** React, TypeScript, Vite, Wouter, Tailwind CSS, shadcn/ui, Framer Motion, React Hook Form, Zod, TanStack Query, Recharts
- **Backend:** Express.js, TypeScript, Passport, express-session, WebSockets (`ws`), OpenAI SDK
- **Database:** PostgreSQL (Neon Serverless) with Drizzle ORM

## Project Structure

```text
SeoPilot/
├── client/          # React + Vite frontend
├── server/          # Express backend server
├── shared/          # Shared Drizzle schemas and Zod types
├── drizzle.config.ts
├── vite.config.ts
├── tailwind.config.ts
└── package.json
```

## Getting Started

```bash
git clone https://github.com/jahidulislamseo/SeoPilot.git
cd SeoPilot
npm install
npm run dev
```

Set the required environment variables (PostgreSQL `DATABASE_URL`, `OPENAI_API_KEY`, session secret) in your local environment before starting the server.

## Community & Security

See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) and [SECURITY.md](SECURITY.md).

---

Maintained by [Jahidul Islam](https://jahidulislam.dev)
