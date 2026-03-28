# Admin Portal

![Vue 3](https://img.shields.io/badge/Vue-3.2-4FC08D?logo=vue.js&logoColor=white)
![Vuex](https://img.shields.io/badge/Vuex-4.0-35495E?logo=vue.js&logoColor=white)
![Element Plus](https://img.shields.io/badge/Element%20Plus-2.x-409EFF)

Administrative Vue 3 dashboard for compliance declaration oversight and work order management.

## User Role

**Administrator** — platform staff reviewing customer submissions and managing operations.

## Features

| Route | Description |
|-------|-------------|
| `/loginhome` | Admin login and main dashboard |
| `/vatdeclarationinformation` | View and manage customer VAT declarations |
| `/eprdeclarationinformation` | View and manage customer EPR declarations |
| `/vatrefund` | Process VAT refund applications |
| `/workorder` | Manage customer work orders |

## Tech Stack

- Vue 3.2 + Options API
- Vue Router 4
- Vuex 4 (state management)
- Element Plus (UI components)
- Axios (HTTP client)

## Prerequisites

- Node.js 16+
- npm 8+

## Setup

```bash
npm install
```

## Development

```bash
npm run serve
# Runs at http://localhost:8080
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
