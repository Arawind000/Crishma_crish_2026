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


screen shots 
<img width="1326" height="635" alt="Screenshot 2026-12-15 143932" src="https://github.com/user-attachments/assets/96b79b18-494f-4e44-9750-d05d7916280d" />
<img width="591" height="609" alt="Screenshot 2026-12-15 144150" src="https://github.com/user-attachments/assets/d590b57a-78ab-402d-bb11-8029804024cf" />
<img width="1319" height="626" alt="Screenshot 2026-12-15 144129" src="https://github.com/user-attachments/assets/fbff8985-480c-4558-89a3-8de261d29a11" />
<img width="1325" height="637" alt="Screenshot 2026-12-15 144001" src="https://github.com/user-attachments/assets/303d4a3d-61fb-4e62-b624-d8da8497f10c" />
