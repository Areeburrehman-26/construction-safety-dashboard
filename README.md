# 🏗️ Construction Safety Dashboard

![Preview](preview.png)

A real-time construction site safety monitoring dashboard built with **React**, **TypeScript**, and **Convex**. Tracks inspections, safety metrics, alerts, and training across active job sites.

## Features

- **Live Monitoring** — Real-time safety status across all job sites
- **Inspection Management** — Log and review site inspections with detail views
- **Safety Trend Charts** — Visualize safety performance over time
- **Alerts & Actions** — Track and resolve safety alerts by priority
- **Training Gallery** — Browse and manage safety training materials
- **Reports** — Generate and export safety reports

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React, TypeScript, Vite |
| Backend/DB | Convex (real-time serverless) |
| UI | Tailwind CSS, Lucide Icons |
| Routing | React Router v6 |

## Quick Start

```bash
cd construction-dashboard
npm install
npm run dev
```

## Project Structure

```
construction-dashboard/
├── src/
│   ├── components/        # Reusable UI components
│   ├── pages/             # Page-level views
│   │   ├── LiveMonitoringPage.tsx
│   │   ├── InspectionDetailPage.tsx
│   │   ├── SafetyTrendsPage.tsx
│   │   ├── AlertsActionsPage.tsx
│   │   ├── TrainingGalleryPage.tsx
│   │   └── ReportsPage.tsx
│   └── App.tsx
└── convex/                # Convex backend functions
