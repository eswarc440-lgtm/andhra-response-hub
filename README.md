# Andhra Response Hub

A frontend project scaffold for an Andhra Pradesh disaster-intelligence and emergency-response platform.

The product concept is to bring citizen reporting, emergency coordination, volunteers, partner organisations and disaster-management administrators into a unified experience. The current home route is still a placeholder, so the capabilities below describe the intended direction rather than completed functionality.

## Product vision

A unified platform concept for:
- Citizen emergency reporting
- Incident review and verification
- Role-specific portals and access control
- Shelter and resource coordination
- GIS-based situation awareness
- Disaster alerts and response tracking
- AI-assisted information triage with human oversight

## Current implementation status

The current root route renders a placeholder screen. Do not assume authentication, dashboards, maps, incident workflows, integrations or AI services are implemented until present and tested in the source.

## Technology

React 19, TypeScript, Vite, TanStack Start, TanStack Router, Tailwind CSS, Radix UI, React Query and Zod.

## Run locally

Prerequisites: Node.js and npm.

~~~bash
git clone https://github.com/eswarc440-lgtm/andhra-response-hub.git
cd andhra-response-hub
npm install
npm run dev
~~~

## Available scripts

| Command | Purpose |
|---|---|
| npm run dev | Start the development server |
| npm run build | Build the application |
| npm run build:dev | Build in development mode |
| npm run preview | Preview the production build |
| npm run lint | Run ESLint |
| npm run format | Format files with Prettier |

## Responsible-use principles

Emergency software must preserve human verification, protect personal information and display the provenance and freshness of critical information. Do not rely on unverified AI output for emergency decisions.
