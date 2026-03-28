# Android App

![Android](https://img.shields.io/badge/Android-Java-3DDC84?logo=android&logoColor=white)
![OkHttp](https://img.shields.io/badge/OkHttp-4.x-blue)

Android client for the RuleERU EU compliance platform.

## Features

- VAT, EPR, and product compliance workflows
- Work order submission and status tracking
- Tax declaration data entry on mobile

## Tech Stack

- Java
- OkHttp (HTTP networking)
- Android Data Binding

## Prerequisites

- Android Studio Hedgehog (2023.1) or newer
- Android SDK 26+

## Setup

1. Open `mobile/android/` in Android Studio.
2. Configure backend URL in `app/src/main/java/zjc/edu/util/MyHttpUtil.java`:
   ```java
   private static final String BASE_URL = "http://localhost:8081/";
   ```
3. Sync Gradle, then run on a device or emulator.

> **Note:** The app permits cleartext HTTP traffic (`network_security_config.xml`). Only use on trusted local networks or configure HTTPS on the backend before production deployment.

## Backend Dependency

| Service | URL | Port |
|---------|-----|------|
| compliance-api | `http://localhost:8081` | 8081 |
