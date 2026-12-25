# JB³ Executive Suite

**Prototype executive dashboard for lead briefings and outbound sponsorship workflows.**

## Overview

This repository contains a React/TypeScript single-page dashboard with two visible areas:

- **Inbound Leads & AI Briefings:** currently a placeholder.
- **SponsorFlow Outbound:** a more developed interface with campaign cards, contact triage and metrics, currently driven by **mock data**.

There is **no backend service or production integration implemented in this repository**. The presentation should not be mistaken for live CRM, sponsorship automation, or connected analytics.

## Technology

- React 19, TypeScript, Vite
- Tailwind CSS, Recharts, Firebase and Lucide listed as dependencies
- A Google Apps Script fetch helper exists, but is not currently integrated into the dashboard

## Local development

The agent notes in `AGENTS.md` specify Node.js 20 and npm 10.

```bash
npm ci
npm run dev
```

The repository includes the following checks:

```bash
npm run lint
npm run build
```

These commands are taken from the repository documentation and `package.json`; they were not run during this README update.

## Known development limitations

The existing `AGENTS.md` reports that Tailwind dependencies are installed but the plugin and CSS import are not configured, which may leave the interface unstyled. It also documents placeholder inbound content, duplicated mock datasets and unused shared components.

Review `AGENTS.md` before making interface or integration changes. Keep real credentials in local, ignored files and do not use real sponsor/customer information in mock datasets.

## Status

**Prototype — mock-data UI, not production-ready.**

## JB³ and OS³

The Executive Suite belongs to the JB³ business automation portfolio. It may connect to wider OS³ workflows in future, but a functioning OS³ integration has not been verified.

[Explore JB³ projects](https://github.com/JB3Ai/JB3Ai)
