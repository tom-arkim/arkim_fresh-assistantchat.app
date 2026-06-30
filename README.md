# Arkim — AI Maintenance Assistant (Web Client)

A web application that lets industrial maintenance technicians **talk to an AI assistant about a specific piece of equipment** — ask how to service it, diagnose a fault, interpret a sensor reading — and turn that conversation into tracked maintenance work. This repository is the **production Next.js front-end client**; it consumes a separate backend that hosts the AI agent and data services.

## The problem it solves

On a plant floor, the knowledge needed to maintain a machine is scattered: service manuals in PDFs, tribal knowledge in a senior tech's head, sensor data in a monitoring system, and a maintenance backlog in yet another tool. When something is wrong with a compressor or a filler line, a technician burns time hunting through documents instead of fixing the asset.

This product puts an assistant in front of all of that. A technician opens a conversation **against a specific asset**, asks a plain-language question, and the assistant answers using the equipment's own manuals and operating data — then the technician can spin the result straight into a work order. The goal is to shorten the path from "something's wrong" to "here's the documented fix, and it's now tracked."

## What it does

- **Asset-scoped chat.** Conversations ("threads") are attached to a real asset — a compressor, conveyor, filler, boiler — so answers are grounded in that machine's manufacturer, model, manuals, and history.
- **Live, transparent reasoning.** Answers stream token-by-token over Server-Sent Events. The UI renders the agent's intermediate steps as they happen — routing the question, retrieving from manuals (RAG), searching the web, and analyzing metrics — before the final answer, so the technician can see *how* a conclusion was reached, not just the conclusion.
- **Turn a conversation into a work order.** Any thread can become a maintenance work order with assignees and a due date; work orders track troubleshooting steps, parts used, outcome (fixed / partially / not fixed), and downtime.
- **Work-order queue and asset library.** Browse assets, drill into an asset's details, documents, and related threads, and manage the assigned work-order backlog with filtering and search.
- **Maintenance analytics.** A dashboard summarizes completion volume, on-time rate, and week-over-week trends, charted from work-order history.
- **Voice input.** Technicians can dictate messages (speech-to-text), useful when hands are busy or gloved.
- **Multi-company / multi-site aware.** A user selects a company and site; that context is carried on every request, so data stays scoped correctly.
- **Real-time, multi-tab behavior.** New threads and title updates propagate across open browser tabs, and the app surfaces in-app alerts (and web notifications) when a response finishes on a thread you've navigated away from.
- **Installable (PWA).** Configured as a Progressive Web App so it can be installed and launched like a native app.
- **Authentication.** OIDC sign-in via AWS Cognito, with silent token refresh and request retry handled in the API layer.

## Architecture & stack

**This repository (front-end):**
- **Next.js 16** (App Router) with **React 19** and **TypeScript**, built with Turbopack.
- **Tailwind CSS v4** with Radix UI primitives and shadcn-style components for the interface.
- **State & data:** Zustand for client state, TanStack Query for server state, Zod + React Hook Form for typed, validated forms.
- **Chat UI:** built on `@assistant-ui/react`, with a **custom SSE streaming handler** (`streamline-chat-handler.ts` + `ChatProvider`) that parses the backend's event stream (`progress` / `tag_start` / `delta` / `tag_end`) into the assistant's reasoning steps and final response.
- **Supporting libraries:** axios (API client with auth-refresh interceptors), Chart.js (analytics), pdf.js (document preview), `oidc-client-ts` (auth), Deepgram (voice), `next-pwa`, `BroadcastChannel` (cross-tab sync).

**How the pieces fit together:**

```
Browser (this repo — Next.js client)
  │  HTTP + Server-Sent Events  (Bearer token + company/site headers)
  ▼
Backend services  [separate; not in this repository]
  ├─ messaging    → chat, threads, the AI agent + streamed reasoning
  ├─ core         → assets, work orders
  ├─ monitoring   → sensor / metrics data
  └─ onboarding   → company & user setup
```

The client is organized by concern: `services/` (typed API clients per backend service), `providers/` and `contexts/` (chat streaming, auth, asset/location context), `hooks/`, `stores/`, `components/` (UI), and `types/` (domain models for assets, documents, threads, work orders).

**Deployment.** The app is built as a static Next.js export and served from **AWS S3 behind CloudFront**. CI/CD runs on **Bitbucket Pipelines**: tag-based pipelines (`dev-*`, `test-*`, `prod-*`) build and deploy to separate dev / test / prod environments, authenticating to AWS via OIDC (no long-lived keys) and pulling per-environment configuration — Cognito settings, target bucket, CloudFront distribution — from AWS SSM Parameter Store at build time.

**Local development without a backend:** a dev-bypass flag (`NEXT_PUBLIC_DEV_BYPASS`) short-circuits the auth and API layers to an in-app mock dataset, so every screen renders fully populated (a sample bottling plant) against no live backend. This is how the repository can be explored standalone; the deployed environments use the real backend services.

## How it was built

I built this hands-on as the front end for an AI maintenance-assistant product — designing the screens and the streaming chat experience, and integrating the client against the backend's agent and data services. I used AI-assisted development tooling as part of my normal workflow (the repo was developed in **Cursor**, and includes the project's Cursor rules). The AI tooling accelerated implementation; the architecture, product decisions, and integration work are my own.

## Status

This is the **production front-end client** of a live product, deployed across dev, test, and production environments via the pipeline described above. The public copy in this repository is a **portfolio snapshot**, shared to show the work; it ships with the mock-data mode above so it can be run and explored standalone, without access to the backend. Note that the project does not yet include an automated test suite.
