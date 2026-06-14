# AI Interviewer

AI Interviewer is a full-stack interview simulation app built as a Bun + Turbo monorepo. It combines a React frontend with a Node/Express backend to run live AI-driven interview sessions, capture voice input, and generate interview results.

## What this project does

- Runs a real-time interview experience in the browser
- Connects the interviewer and candidate through a WebRTC-backed session flow
- Uses speech/transcription and AI generation services for interview interaction
- Stores session feedback and result data in the backend

## Project structure

- apps/frontend — React + Bun interface for the interview experience
- apps/backend — Express + Prisma service for sessions, results, and AI orchestration
- packages — shared tooling and reusable package-level configuration

## Tech stack

- Bun and Turbo for workspace management and scripts
- React + TypeScript for the frontend
- Express + Prisma + PostgreSQL for the backend
- WebRTC, Deepgram, and AI generation APIs for live interview functionality

## Full project setup guide

### 1. Prerequisites

Make sure you have the following installed:

- Bun 1.3.x or newer
- Node.js 18+
- PostgreSQL database
- API keys for:
  - OpenAI Realtime API
  - Google Gemini API
  - Deepgram (for live transcription)

### 2. Environment variables

Create a `.env` file in the backend app folder at `apps/backend/.env` and add the variables below.

```env
OPENAI_KEY=your_openai_realtime_api_key
GEMINI_API_KEY=your_gemini_api_key
DATABASE_URL=postgresql://USER:PASSWORD@HOST:PORT/DATABASE
PROXY_URL=your_proxy_url_if_needed
```

Notes:
- `OPENAI_KEY` is used for the realtime interview session.
- `GEMINI_API_KEY` is used for the final score and feedback generation.
- `DATABASE_URL` is required for Prisma and session storage.
- `PROXY_URL` is optional and only needed if your environment requires a proxy for network access.

### 3. Install dependencies

From the repository root:

```bash
bun install
```

### 4. Set up the database

Run Prisma migrations from the backend folder:

```bash
cd apps/backend
bunx prisma migrate dev
```

If you want to inspect the schema or generate the client again:

```bash
bunx prisma generate
```

### 5. Start the app

From the repository root, run the monorepo development servers:

```bash
bun run dev
```

This starts the frontend and backend together through Turbo.

### 6. Build for production

```bash
bun run build
```

### 7. Optional: run services individually

Backend:

```bash
cd apps/backend
bun run index.ts
```

Frontend:

```bash
cd apps/frontend
bun dev
```

## Notes

- The root workspace uses Turbo to manage the frontend and backend apps together.
- Each app has its own package scripts and runtime setup, so check the app-specific READMEs if you need to run a single service.

## Purpose

This repository is intended to be a practical example of building an AI-powered interview platform with modern frontend and backend tooling, from live session handling to result reporting.