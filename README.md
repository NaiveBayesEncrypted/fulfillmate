# FulfillMate

Fulfillment command center for order queues, packing exceptions, and SLA risk.

## Why I Built It

Small operations teams need earlier warning when order queues, address issues, and packing exceptions threaten delivery promises.

I built this as a focused portfolio project for e-commerce fulfillment teams. The goal is to show practical product thinking: clear data, clear decisions, visible risk, and a workflow someone could imagine using at work.

## What It Does

- Shows a realistic operating dashboard for the project domain.
- Highlights the metrics that matter: SLA risk, exception count, picker load, on-time forecast.
- Lets a reviewer switch between scenarios and inspect the recommended action.
- Keeps the interface simple enough to understand quickly while still feeling like a real internal tool.

## Tech Stack

- React
- TypeScript
- Vite
- CSS
- Local sample data and deterministic scoring

## Run Locally

`ash
npm install
npm run dev
`

## Build

`ash
npm run build
`

## Project Structure

`	ext
src/
  main.tsx      application UI, scenario data, and interaction state
  styles.css    dashboard styling
README.md       project explanation and setup
`

## Current Limitations

This is a front-end demo with local sample data. The next version would add an API, persisted data, authentication, and integrations with the relevant source systems.

## What I Would Improve Next

- Add a small backend with real CRUD endpoints.
- Persist events and decisions in Postgres.
- Add auth and role-based access.
- Add import/export for operational data.
- Add Playwright smoke tests.
- Deploy the app and add screenshots to this README.
