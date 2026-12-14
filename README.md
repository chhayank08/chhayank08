# Chhayank Kashyap

**Forward Deployed Engineer | Applied AI & Full-Stack** · Hyderabad, India

I build enterprise data and ETL automation workflows (SSIS, SQL, Python, Unix shell) at **Infosys Limited** and ship end-to-end applied AI and full-stack products across web and mobile. Previously a Full Stack Intern at the **National Informatics Centre (NIC)**, where I built an internal server management dashboard with Python Flask, PostgreSQL, and role-based access control.

---

## Selected Systems

### PrepBud — AI Study Platform
**Live:** [prepbud.vercel.app](https://prepbud.vercel.app/) · *Private repository*

- Full-stack study workspace built with **Next.js 16**, **React 19**, **TypeScript**, **Tailwind CSS v4**, and **Supabase PostgreSQL**.
- Implements hybrid retrieval over uploaded study materials with **pgvector** (HNSW cosine index) and PostgreSQL full-text search (`tsvector`), supported by PDF (`pdf-parse`), DOCX (`mammoth`), OCR (`tesseract.js`), and speech (`sherpa-onnx-node`) ingestion pipelines.
- Multi-provider LLM router (**Gemini** / **OpenRouter**) with per-request deadlines, timeouts, and abort propagation; fail-closed **Upstash Redis** rate limiting, append-only AI quota ledger, Row-Level Security across 40 public tables, and **Langfuse / OpenTelemetry** tracing.
- Verified with 296 Vitest tests across 25 test files and GitHub Actions CI (`typecheck`, `lint`, `test`, `build`).

### FitnessFuel — AI Fitness & Nutrition Companion
**Live:** [fitnessfuel.vercel.app](https://fitnessfuel.vercel.app/) · *Private repository*

- Cross-platform fitness and nutrition app built with **React 18**, **TypeScript**, **Vite**, **Supabase**, **Capacitor 8** (iOS/Android), and Workbox PWA.
- On-device camera form coach and automatic rep counter powered by **MediaPipe Tasks Vision**, paired with barcode-assisted (`barcode-detector`) meal and macro logging, generated workout/meal plans, and progress tracking.
- Conversational coach (`fuel-chat`) served via **Supabase Edge Functions** using **Groq** (`gpt-oss-120b`) and **Whisper** voice input, falling back to deterministic offline rule-based guidance over logged user data when LLM calls fail.

### SchoolVerse (Fabric) — Multi-Tenant AI School OS
*Private repository (no public deployment)*

- Multi-tenant school operating system built with **Next.js 16**, **React 19**, **TypeScript**, **Tailwind CSS v4**, and **Supabase PostgreSQL** with tenant-scoped Row-Level Security across 81 SQL migrations and 156 typed server actions (`defineAction`).
- Multi-provider AI layer built on the **Vercel AI SDK** (`ai` v7) supporting Anthropic, Google, Groq, and local Ollama models, integrated with live operational modules on `main`: attendance, timetable, fees and finance, assignments, exam seating, certificates and ID cards, library, WhatsApp notifications, visitor gate pass, and PTM/surveys.
- Automated test coverage spanning unit, database RLS, security escalation (Vitest), and end-to-end (Playwright) suites.

---

## Core Technical Stack

| Area | Technologies |
| --- | --- |
| **Applied AI & RAG** | PostgreSQL `pgvector` (HNSW + `tsvector` hybrid search), Vercel AI SDK, Gemini / OpenRouter / Groq / Anthropic / Ollama routing, MediaPipe Vision, Tesseract OCR, Langfuse, OpenTelemetry |
| **Full-Stack** | TypeScript, Next.js 16, React 18/19, Python (Flask, FastAPI), Node.js, Tailwind CSS, Capacitor 8, PWA, Zod, REST APIs |
| **Data & ETL** | SQL, PostgreSQL, SSIS, Python data automation, Unix/Linux shell scripting, data validation & reconciliation pipelines |
| **Infra, Security & Testing** | Supabase (Auth, RLS, Edge Functions, Migrations), Upstash Redis, Docker, GitHub Actions CI, Vitest, Playwright |

---

## Links

- **Portfolio:** [chhayankkashyap.vercel.app](https://chhayankkashyap.vercel.app/)
- **LinkedIn:** [linkedin.com/in/chhayankkashyap](https://www.linkedin.com/in/chhayankkashyap/)
- **Email:** [chayankkashyap2000@gmail.com](mailto:chayankkashyap2000@gmail.com)
