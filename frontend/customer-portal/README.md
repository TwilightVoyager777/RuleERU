# Customer Portal

![Vue 3](https://img.shields.io/badge/Vue-3.2-4FC08D?logo=vue.js&logoColor=white)
![Element Plus](https://img.shields.io/badge/Element%20Plus-2.x-409EFF)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-3.x-06B6D4?logo=tailwindcss&logoColor=white)
![ECharts](https://img.shields.io/badge/ECharts-5.x-AA344D)

Customer-facing Vue 3 application for EU compliance workflows.

## User Role

**Customer** — company representatives submitting compliance declarations and managing work orders.

## Features

| Module | Description |
|--------|-------------|
| Staging | Manage company info, products, and initial work orders |
| Tax | Local tax policy lookup, VAT declaration (5-step wizard), payment, refund |
| EPR | Extended Producer Responsibility: service registration, declaration, payment |
| Product Compliance | Testing applications and document management |
| GDPR / Data | Data import for VAT, food, chemicals, machinery, raw materials |
| Customer Service | Work order tracking, AI chatbot (Google Dialogflow) |
| Training | Compliance training resources |

## Tech Stack

- Vue 3.2 + Composition API
- Vue Router 4
- Element Plus (UI components)
- ECharts (data visualizations)
- Tailwind CSS (utility styling)
- Axios (HTTP client)

## Prerequisites

- Node.js 16+
- npm 8+

## Setup

```bash
npm install
cp .env.example .env    # configure AI API keys
```

## Development

```bash
npm run serve
# Runs at http://localhost:5173
```

## Build

```bash
npm run build
# Output in dist/
```

## Backend Dependency

| Service | Local URL | Port |
|---------|-----------|------|
| compliance-api | `http://localhost:8081` | 8081 |
