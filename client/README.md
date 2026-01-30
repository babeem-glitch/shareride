# 📱 LetsGoRide - Flutter Mobile Client

Welcome to the **LetsGoRide** mobile application. This is a unified Flutter application that serves both **Customers** (Riders) and **Drivers** through a single codebase and a seamless role-switching interface.

## 🚀 Overview

The app uses **Clean Architecture** with **GetX** for state management to ensure a scalable, maintainable, and high-performance user experience.

- **Status:** Phase 2 (Development)
- **Backend:** Laravel REST API (Unified Endpoints)
- **Real-time:** Firebase Cloud Messaging (FCM) & WebSockets

## 🏗️ Architecture

We follow a layered Clean Architecture pattern:

1. **Presentation:** UI Screens, Widgets, and GetX Controllers.
2. **Domain:** Business logic, Entities, and Repository interfaces.
3. **Data:** API Clients (Dio), Models (JSON serialization), and Local Storage (GetStorage/Hive).

## 🔌 Unified API Integration

The app communicates with the backend via three core unified endpoints to minimize network overhead:

- `POST /api/auth/login`: Unified login for all user types.
- `GET /api/user/profile`: Fetches complete customer, driver, and vehicle data in one call.
- `GET /api/user/capabilities`: Determines if the "Switch to Driver" mode should be enabled.

## 🛠️ Tech Stack

- **Framework:** Flutter
- **State Management:** GetX
- **Networking:** Dio + Retrofit
- **Local Storage:** GetStorage (Cache), Hive (NoSQL)
- **Maps:** Google Maps Flutter
- **Location:** Geolocator

## 🚀 Getting Started

1. **Prerequisites:** Flutter SDK installed, Google Maps API Key, Firebase `google-services.json` / `GoogleService-Info.plist`.
2. **Installation:**
   ```bash
   flutter pub get
   flutter pub run build_runner build  # Generate JSON models
   ```
