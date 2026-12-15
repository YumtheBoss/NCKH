# HUMG AI Chatbot Mobile App (NCKH)

A cross-platform mobile application built with **Flutter (Dart)** that integrates an AI-powered chatbot to assist students and users of **Hanoi University of Mining and Geology (HUMG)** with instant information lookup and interactive Q&A.

---

## 👨‍💻 My Role & Contributions
* **Mobile Client Development:** Designed and implemented the responsive cross-platform UI/UX for Android and iOS using **Flutter & Dart**.
* **API Integration (`ChatbotService`):** Built the service layer to connect the mobile client with the external AI backend/API, handling asynchronous requests, JSON parsing, loading states, and error handling.
* **Chat Experience:** Implemented real-time message rendering, conversation flow management, and clean visual formatting for user prompts and bot responses.

*(Note: The underlying AI model/backend service was developed by a teammate; my primary responsibility focused on mobile client architecture and API integration.)*

---

## 🛠️ Tech Stack
* **Framework:** Flutter
* **Language:** Dart
* **Architecture & Integration:** RESTful API / AI Service Integration, Asynchronous State Management
* **Supported Platforms:** Android, iOS

---

## 📂 Project Structure
```text
├── android/          # Android native build configuration
├── ios/              # iOS native build configuration
├── assets/           # App icons, images, and static resources
├── lib/              # Core Dart source code (UI screens, models, API services)
└── test/             # Widget and unit tests
