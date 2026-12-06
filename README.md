<div align="center">

# Muhammad Zamil

**Backend-focused Software Developer · Computer Science Student · Indonesia**

I design and ship reliable web software: typed APIs, relational data models, tested domain logic,
and products that solve real problems for Indonesian users.

[![GitHub](https://img.shields.io/badge/GitHub-zamil1986-181717?style=for-the-badge&logo=github)](https://github.com/zamil1986)
[![JobShift Live](https://img.shields.io/badge/JobShift-Live_Demo-000000?style=for-the-badge&logo=vercel)](https://job-shift-navy.vercel.app)

</div>

---

## About Me

- 🎓 Computer Science student based in Indonesia
- ⚙️ Building full-stack products with a backend core: **TypeScript, Next.js, Express, Prisma, PostgreSQL/MySQL**
- 🧪 I write tests, document decisions (ADRs, PRDs, domain glossaries), and keep business logic separate from frameworks
- 🤖 Applying AI pragmatically: LLM features with schema validation, timeouts, and rule-based fallbacks
- 🌏 Working toward contributing to engineering teams that build products at scale

## Featured Projects

### 🛡️ [JobShift](https://github.com/zamil1986/JobShift) — job-scam risk checker · [Live](https://job-shift-navy.vercel.app)

A no-login web app that scores the scam risk of job offers received via WhatsApp, Telegram, or social media,
before a job seeker pays money or sends personal data.

- Deterministic **rule engine** (18 rules) combined with an **LLM layer** (Groq) that is validated with Zod and falls back to rules-only on timeout or failure
- Personal data (email, NIK, phone, bank account) is **masked before** any text reaches the AI
- **In-browser OCR** (Tesseract.js, Indonesian + English) so users can check a screenshot directly
- Evaluation pipeline that reports recall, precision, and false positives on a held-out dataset
- Accessibility considered: `aria-live` results, focus management, no `dangerouslySetInnerHTML`

`Next.js` `React` `TypeScript` `Zod` `Groq API` `Tesseract.js` `Vitest`

### 💰 [Monetra](https://github.com/zamil1986/monetra) — personal finance tracker (web + Android)

Two clients, one account: a Next.js web app that doubles as the sync server, and an **offline-first Flutter Android app**
that keeps a local database and syncs when back online.

- Shared domain logic ported to Dart, with shared test fixtures to keep both clients consistent
- Outbox-based **sync engine**, plus end-to-end tests that simulate two phones syncing through the server
- Authentication with Better Auth, PostgreSQL via Prisma, deployed on Vercel with Neon
- Architecture decisions recorded as ADRs (client-generated IDs, integer Rupiah amounts, offline sync)
- Automated APK release on version tags

`Next.js` `TypeScript` `Prisma` `PostgreSQL` `Flutter` `Dart` `Drift` `Tailwind CSS` `Vitest`

### 🍽️ [Restaurant API](https://github.com/zamil1986/Restaurant-API) — layered REST API

A RESTful CRUD API for restaurant menus with a clear **Controller → Service → Repository** architecture,
input validation, and full `PUT`/`PATCH` semantics.

`TypeScript` `Express` `Bun` `Prisma` `MySQL/MariaDB`

### More Projects

| Project | Description | Tech |
| --- | --- | --- |
| [Playfair Cipher](https://github.com/zamil1986/Playfair-Cipher) | Playfair encryption/decryption with a custom alphabet, auto-sized matrix, and strict validation | Python |
| [Todo API](https://github.com/zamil1986/Todo-API) | REST API demonstrating HTTP methods, validation, and consistent error responses | TypeScript, Express, Bun |
| [Physics Work Simulation](https://github.com/zamil1986/physics_work_simulation) | Interactive desktop simulation of mechanical work, force vectors, and springs | Python, Tkinter |
| [Traffic Density Monitor](https://github.com/zamil1986/traffic_density_monitor) | CLI app with validated input, classification, searching, sorting, and statistics | C++ |

## Tech Stack

**Languages**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)

**Backend & Data**

![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)
![Bun](https://img.shields.io/badge/Bun-000000?style=flat-square&logo=bun&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white)

**Frontend & Mobile**

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)

**Testing, DevOps & Tools**

![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)

## How I Work

- **Design first** — write a PRD and domain glossary, then record key decisions as ADRs
- **Keep the core pure** — business rules live in framework-free modules that are easy to test
- **Validate at the boundaries** — schema validation for requests, AI output, and datasets
- **Measure, don't guess** — automated tests and evaluation scripts before claiming something works
- **Respect users' data** — mask personal information and avoid logging sensitive input

## Currently Focused On

- System design and API design for production workloads
- Offline-first sync and data consistency
- Evaluating and hardening LLM features
- Data structures, algorithms, and machine learning fundamentals

---

<div align="center">

**Learning deeply, building consistently, and shipping one project at a time.**

</div>
