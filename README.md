# FLOW - never late

A deterministic transit simulation app designed to demonstrate proactive journey recovery.

FLOW monitors your connections, calculates connection confidence in real-time, and secures alternative routes proactively when disruptions occur, ensuring you are never late.

## Features

- **Journey Tracking**: Real-time tracking of your transit route and connection confidence.
- **Demo Mode**: Deterministic transit simulation for testing disruption scenarios.
- **Disruption Simulation**: Inject cumulative delays to simulate connection failures and observe how FLOW reacts.
- **Route Recovery**: Proactively identifies and recommends alternative routes when your current connection is at risk.
- **Simulation Results Comparison**: Compares the outcome of the FLOW-recovered journey against the fastest route baseline, demonstrating the time saved and prediction lead time.

## Getting Started

Follow these steps to set up and run the project locally.

### Prerequisites

Ensure you have Node.js (version 20 or later recommended) and cp .env.example .env
npm cied.

### Installation

1. Clone the repository and install dependencies:

```bash
npm install
```

2. Push the Prisma schema to the database:

```bash
npx prisma db push
```

3. Seed the database with the initial demo data:

```bash
npx prisma db seed
```

4. Start the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## Try a disruption and recovery

1. Start the app with the seeded local database and open the dashboard.
2. Start a simulated journey, inject a delay, and check the resulting connection status.
3. Open the recovery view and compare the proposed fallback.
4. Use the demo reset to return to the synthetic baseline before another run.

The local database and environment file are ignored. Use the seed command to recreate demo data on a clean clone.

## Tech Stack

- **Framework**: [Next.js](https://nextjs.org/) (App Router)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/)
- **Icons**: [Lucide React](https://lucide.dev/)
- **Database**: [Prisma](https://www.prisma.io/) with libSQL (SQLite)
- **Data Fetching**: [SWR](https://swr.vercel.app/)
