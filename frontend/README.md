# AquaVision AI — Frontend

The frontend is built with **React, TypeScript, and Vite**.

## Responsibilities

- Display the reservoir dashboard and forecast information returned by the backend.
- Show weather information, risk analytics, water-quality anomaly results, and what-if simulation views.
- Provide the project explanation assistant using predefined explanations and project data.
- Allow users to switch between the KRS case study and other clearly labelled demonstration reservoir options.

## Run locally

From this directory:

```powershell
npm install
npm run dev
```

To create a production build:

```powershell
npm run build
```

Vite prints the local development URL in the terminal.

## Backend connection

The frontend communicates with the FastAPI backend through the API service in `src/services/api.ts`. Start the backend separately before testing API-dependent dashboard features.

## Scope note

The four non-KRS reservoir options are prototype/demo data. They should not be presented as trained forecasts or live reservoir feeds.
