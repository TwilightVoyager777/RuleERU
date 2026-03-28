# iOS App

![iOS](https://img.shields.io/badge/iOS-Swift-F05138?logo=swift&logoColor=white)
![SwiftUI](https://img.shields.io/badge/SwiftUI-blue?logo=swift&logoColor=white)
![Alamofire](https://img.shields.io/badge/Alamofire-5.x-orange)

iOS client for the RuleERU EU compliance platform.

## Features

- VAT, EPR, and product compliance workflows
- Work order submission and status tracking
- Native SwiftUI interface with modular view architecture

## Tech Stack

- Swift + SwiftUI
- Alamofire (HTTP networking)
- Moya (type-safe API abstraction)
- CocoaPods (dependency management)

## Prerequisites

- Xcode 15+
- iOS 16+ deployment target
- CocoaPods: `sudo gem install cocoapods`

## Setup

```bash
cd mobile/ios/rule_apple_demo
pod install
```

Open `rule_apple_demo.xcworkspace` (not `.xcodeproj`) in Xcode.

Configure the backend URL in `rule_apple_demo/API/BaseURL.swift`:

```swift
let baseURL = "http://localhost:8081"
```

Run on a device or simulator.

## Backend Dependency

| Service | URL | Port |
|---------|-----|------|
| compliance-api | `http://localhost:8081` | 8081 |
