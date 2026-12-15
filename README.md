# Chrisma Chris 2026

A festive classroom Secret Santa web application built with React, TypeScript, TanStack Start, Tailwind CSS and Supabase.

## Features
- Animated gift reveal and Christmas-themed interface
- One-way gift assignments and organizer dashboard
- Database-backed reveal tracking, authentication and event controls
- Responsive layout and unit tests

## Portfolio edition
This copy removes the real roster, original allocations, organizer email and production backend configuration. SQL seed data uses fictional participants and a deterministic one-way cycle. The live event is not connected to this copy.

## Local development
Install Bun, run `bun install`, copy `.env.example` to `.env.local` and configure a separate Supabase test project. Run `bun run dev`, `bun run test` or `bun run build`.

The exported SQL migrations are historical and do not include the newer date-of-birth RPCs called by the frontend. A complete backend setup requires implementing those RPCs and configuring organizer authentication before use. This edition is source-code reference, not a verified deployable demo. Never use real student birth dates for a public demo.

## Privacy
All seeded names and assignments are fictional. Demo rolls 01–58 participate; 59–65 do not. No production backend or real participant data should be added. The original event URL is intentionally not configured. Use a separate test database only.

Screen Shots 

<img width="1325" height="637" alt="Screenshot 2026-12-15 144001" src="https://github.com/user-attachments/assets/34ca0af5-d3d3-45f0-bb92-c2a6616a76bf" />
<img width="1326" height="635" alt="Screenshot 2026-12-15 143932" src="https://github.com/user-attachments/assets/159d9c98-f60c-42a7-8c4d-7ac83794e062" />
<img width="591" height="609" alt="Screenshot 2026-12-15 144150" src="https://github.com/user-attachments/assets/d2a969ff-579b-4b7a-bee6-9b0cc672e493" />
<img width="1319" height="626" alt="Screenshot 2026-12-15 144129" src="https://github.com/user-attachments/assets/84ae7d19-58b5-4c0d-a13a-848db97b6961" />


