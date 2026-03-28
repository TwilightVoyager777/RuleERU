# RuleERU — EU Compliance Management System

[English](./README.md) | [中文](./README_CN.md)

![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.0.8-6DB33F?logo=springboot&logoColor=white)
![Vue 3](https://img.shields.io/badge/Vue-3.2-4FC08D?logo=vue.js&logoColor=white)
![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?logo=mysql&logoColor=white)
![Android](https://img.shields.io/badge/Android-Java-3DDC84?logo=android&logoColor=white)
![iOS](https://img.shields.io/badge/iOS-Swift-F05138?logo=swift&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

A full-stack EU regulatory compliance platform covering VAT filing, EPR declarations, HMRC integration, product compliance, and AI-powered customer service.

## Architecture

```
                 ┌───────────────────────────────────────────┐
                 │               Client Layer                │
                 │                                           │
                 │  Customer Portal        Admin Portal      │
                 │  Vue 3  :5173           Vue 3  :8080      │
                 │                                           │
                 │  iOS App (Swift)   Android App (Java)     │
                 └──────────────────────┬────────────────────┘
                                        │ HTTP REST
                                        ▼
               ┌────────────────────────────────────────────┐
               │          backend/compliance-api            │
               │        Spring Boot 3 · Java 17            │
               │               Port :8081                  │
               │                                           │
               │  Auth │ Tax │ EPR │ VAT │ Chatbot         │
               └──────────────────┬─────────────────────────┘
                                  │
            ┌─────────────────────┼──────────────────────┐
            ▼                     ▼                      ▼
        MySQL :3306        Elasticsearch         External APIs
                                                 · HMRC (UK Tax)
                                                 · EU VIES (VAT)
                                                 · Google Dialogflow
                                                 · Baidu Content API
```

## Directory Structure

```
RuleERU/
├── frontend/
│   ├── customer-portal/    # Customer app — VAT, EPR, GDPR, compliance workflows
│   └── admin-portal/       # Admin dashboard — declarations, work orders, refunds
├── backend/
│   └── compliance-api/     # Spring Boot 3 REST API — 40+ controllers, Java 17
├── mobile/
│   ├── android/            # Android client — Java + OkHttp
│   └── ios/                # iOS client — Swift + SwiftUI + Alamofire
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── PULL_REQUEST_TEMPLATE.md
├── README.md
├── README_CN.md
└── LICENSE
```

## User Roles

| Role | Module | Responsibilities |
|------|--------|-----------------|
| Customer | `frontend/customer-portal` | Submit VAT/EPR declarations, manage products, track work orders |
| Administrator | `frontend/admin-portal` | Review declarations, process VAT refunds, manage work orders |
| Mobile User | `mobile/android`, `mobile/ios` | Mobile access to all compliance workflows |

## Quick Start

### Requirements

- Java 17+, Maven 3.8+
- Node.js 16+, npm 8+
- MySQL 8.0+

### 1. Backend

```bash
cd backend/compliance-api
cp .env.example .env          # fill in DB credentials and API keys
export $(cat .env | xargs)    # load env vars into shell
mvn spring-boot:run
# API available at http://localhost:8081
```

### 2. Customer Portal

```bash
cd frontend/customer-portal
npm install
npm run serve
# Available at http://localhost:5173
```

### 3. Admin Portal

```bash
cd frontend/admin-portal
npm install
npm run serve
# Available at http://localhost:8080
```

### 4. Android

Open `mobile/android/` in Android Studio and run on device or emulator.

### 5. iOS

```bash
cd mobile/ios/rule_apple_demo
pod install
```

Open `rule_apple_demo.xcworkspace` in Xcode and run on device or simulator.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Customer Frontend | Vue 3.2, Element Plus, ECharts, Tailwind CSS, Axios |
| Admin Frontend | Vue 3.2, Vuex 4, Element Plus, Axios |
| Backend | Spring Boot 3.0.8, Java 17, MyBatis-Plus 3.5.3 |
| Authentication | Spring Security + JWT |
| Database | MySQL 8.0 |
| Search | Spring Data Elasticsearch |
| Mobile Android | Java, OkHttp |
| Mobile iOS | Swift, SwiftUI, Alamofire, Moya |

## License

This project is licensed under the [MIT License](./LICENSE).
