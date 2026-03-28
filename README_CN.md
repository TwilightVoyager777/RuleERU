# RuleERU — 欧盟合规管理系统

[English](./README.md) | [中文](./README_CN.md)

![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.0.8-6DB33F?logo=springboot&logoColor=white)
![Vue 3](https://img.shields.io/badge/Vue-3.2-4FC08D?logo=vue.js&logoColor=white)
![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?logo=mysql&logoColor=white)
![Android](https://img.shields.io/badge/Android-Java-3DDC84?logo=android&logoColor=white)
![iOS](https://img.shields.io/badge/iOS-Swift-F05138?logo=swift&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

一套全栈欧盟合规管理平台，覆盖增值税申报、EPR 申报、HMRC 对接、产品合规及 AI 智能客服。

## 系统架构

```
                 ┌───────────────────────────────────────────┐
                 │                 客户端层                  │
                 │                                           │
                 │    客户门户（Vue 3）   管理后台（Vue 3）   │
                 │       端口 :5173          端口 :8080       │
                 │                                           │
                 │  iOS 应用（Swift）   Android 应用（Java）  │
                 └──────────────────────┬────────────────────┘
                                        │ HTTP REST
                                        ▼
               ┌────────────────────────────────────────────┐
               │          backend/compliance-api            │
               │        Spring Boot 3 · Java 17            │
               │              端口 :8081                   │
               │                                           │
               │  认证 │ 税务 │ EPR │ VAT │ 智能客服       │
               └──────────────────┬─────────────────────────┘
                                  │
            ┌─────────────────────┼──────────────────────┐
            ▼                     ▼                      ▼
        MySQL :3306        Elasticsearch           外部 API
                                                 · HMRC（英国税务局）
                                                 · 欧盟 VIES（VAT 验证）
                                                 · Google Dialogflow
                                                 · 百度内容审核 API
```

## 目录结构

```
RuleERU/
├── frontend/
│   ├── customer-portal/    # 客户端 — VAT、EPR、GDPR 等合规流程
│   └── admin-portal/       # 管理后台 — 申报审核、工单管理、退税处理
├── backend/
│   └── compliance-api/     # Spring Boot 3 REST API — 40+ 控制器，Java 17
├── mobile/
│   ├── android/            # Android 客户端 — Java + OkHttp
│   └── ios/                # iOS 客户端 — Swift + SwiftUI + Alamofire
├── .github/
│   ├── ISSUE_TEMPLATE/
│   └── PULL_REQUEST_TEMPLATE.md
├── README.md
├── README_CN.md
└── LICENSE
```

## 用户角色

| 角色 | 模块 | 职责 |
|------|------|------|
| 客户 | `frontend/customer-portal` | 提交 VAT/EPR 申报，管理产品，跟踪工单 |
| 管理员 | `frontend/admin-portal` | 审核申报，处理 VAT 退税，管理工单 |
| 移动端用户 | `mobile/android`, `mobile/ios` | 在移动端访问所有合规流程 |

## 快速启动

### 环境要求

- Java 17+, Maven 3.8+
- Node.js 16+, npm 8+
- MySQL 8.0+

### 1. 后端服务

```bash
cd backend/compliance-api
cp .env.example .env          # 填入数据库凭证和 API 密钥
export $(cat .env | xargs)    # 将环境变量加载到 Shell
mvn spring-boot:run
# API 地址：http://localhost:8081
```

### 2. 客户端门户

```bash
cd frontend/customer-portal
npm install
npm run serve
# 访问地址：http://localhost:5173
```

### 3. 管理后台

```bash
cd frontend/admin-portal
npm install
npm run serve
# 访问地址：http://localhost:8080
```

### 4. Android

用 Android Studio 打开 `mobile/android/`，在设备或模拟器上运行。

### 5. iOS

```bash
cd mobile/ios/rule_apple_demo
pod install
```

用 Xcode 打开 `rule_apple_demo.xcworkspace`，在设备或模拟器上运行。

## 技术栈

| 层级 | 技术 |
|------|------|
| 客户端前端 | Vue 3.2、Element Plus、ECharts、Tailwind CSS、Axios |
| 管理后台 | Vue 3.2、Vuex 4、Element Plus、Axios |
| 后端 | Spring Boot 3.0.8、Java 17、MyBatis-Plus 3.5.3 |
| 认证 | Spring Security + JWT |
| 数据库 | MySQL 8.0 |
| 搜索 | Spring Data Elasticsearch |
| Android | Java、OkHttp |
| iOS | Swift、SwiftUI、Alamofire、Moya |

## 许可证

本项目使用 [MIT License](./LICENSE)。
