# Trip Planning App

iPhone app for planning trips: a clear itinerary the user can trust, with AI that checks the plan and suggests fixes.

**Stack:** Expo (React Native, TypeScript) app; FastAPI and Postgres backend; app types generated from the API schema; Rust itinerary checker from release 2.

## Docs

- [Notion home page](https://app.notion.com/p/440ede9475e9815cbac6e0f912bfb29f): goals, release loop, and links to the product brief, PRDs and RFCs
- [Decision log](https://app.notion.com/p/440ede9475e981038763e916baccd598): check before proposing a plan or design
- Linear project "Trip Planning App" (P-SAA-1): tickets and status

## Workflow

- For each ticket: write a plan, wait for the user's approval, then code and open a PR. The user reviews and merges.
- Stay inside the current release's scope. Raise other ideas instead of building them.
- Do not reopen an active decision unless the user asks or new facts break it.
- When a decision is made, offer to add it to the decision log right away.
- Discuss a brief, PRD or RFC with the user before writing it, and get approval before editing any Notion doc.

## Git

- Never commit directly to `main`. Branch from `main` and open every PR against `main`.
- Use Conventional Commits for commit messages and PR titles, such as `feat: add trip list`.
- Name branches `type/short-summary`, such as `feat/trip-list`.
