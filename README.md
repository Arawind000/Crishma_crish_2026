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
