# Hi, I'm Anirban Gorai 👋

Electrical Engineering @ Jadavpur University (JUEE) · Building web systems & tools for **Convolution 2026**.

## Featured Project

### [24 Frames · Convolution 2026 Photography Voting System](https://github.com/Anirban-Gorai/convolution-24frames-voting)
Standalone photography competition public voting portal built with **Next.js 15 App Router**, **TypeScript**, **Zod**, **Vitest**, and **Tailwind CSS v4**.

![Convolution 2026 24 Frames](https://raw.githubusercontent.com/Anirban-Gorai/convolution-24frames-voting/main/docs/home-desktop.png)

- **Decoupled voting engine** (src/modules/voting/) with zero Next.js/React imports and a swappable VotingRepository (reference [PostgreSQL / Prisma schema](https://github.com/Anirban-Gorai/convolution-24frames-voting/blob/main/prisma/schema.prisma) included)
- **4 switchable voting mechanisms**: Single Choice, Multi-Select Approval, Ranked Choice (Borda + IRV comparison), and Category-Based voting
- **Fairness & security**: AES-256-GCM encrypted organizer/judge vault with scrypt hashing & lockout, CSRF/Origin guards, idempotent ballots, SHA-256 hash-chained ledger, blind voting mode, seeded shuffle, and live SSE vote counting
- **Tested & verified**: 41 Vitest tests including 1,000-voter simulations & exact count reconciliation

#### Quick Local Run ([Full Step-by-Step Guide](https://github.com/Anirban-Gorai/convolution-24frames-voting#step-by-step-guide-to-run-locally))
`ash
git clone https://github.com/Anirban-Gorai/convolution-24frames-voting.git
cd convolution-24frames-voting
npm install
npm test
npm run simulate
npm run build
npm start
`

## Tech Stack
- **Languages:** TypeScript, JavaScript, SQL
- **Frontend & API:** Next.js App Router, React, Tailwind CSS, Server-Sent Events
- **Validation & Testing:** Zod, Vitest
- **Data & Security:** PostgreSQL / Prisma, Node crypto (AES-256-GCM, scrypt, HMAC-SHA256, TOTP)
