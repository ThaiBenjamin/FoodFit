# 🥗 FoodFit

An Android health and fitness app built by four high school students in about two months, and submitted to the 2023 Congressional App Challenge. Point a camera at your food, browse recipes, set goals, and read curated health guides.

![Java](https://img.shields.io/badge/Java-Android-ED8B00?logo=java&logoColor=white)
![Android](https://img.shields.io/badge/Android-API_24%2B-3DDC84?logo=android&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Auth-FFCA28?logo=firebase&logoColor=black)
![Gradle](https://img.shields.io/badge/Gradle-Build_Tool-02303A?logo=gradle&logoColor=white)

---

## 📱 Demo

[![Watch the demo](https://img.shields.io/badge/YouTube-Demo_Video-FF0000?logo=youtube&logoColor=white)](https://youtu.be/g4tDquv13TQ?si=G4sGuxvuXbFavCMp)

---

## 👥 Team

Shawn Gazin, Minh Tran, Matthew Dinh, and Benjamin Thai. I was one of two project leads and worked mostly on the frontend — the screen designs, and the recipes, goals, and resources pages. A teammate owned the food recognition work.

---

## ✨ Features

- **User Authentication** — Sign-in and registration via Firebase Authentication, with the session checked on launch so a signed-in user skips the login screen
- **Goal Tracking** — Add goals to a list and long-press to complete them (held in memory for the life of the screen; see Limitations)
- **Recipes** — Six curated recipes that open in your browser on AllRecipes
- **Health Information** — A benefits screen of general health and fitness guidance
- **Additional Resources** — Tappable links out to external health and fitness websites
- **Food Recognition** — Capture a photo and send it to a recognition service (see Limitations)

---

## ⚠️ Limitations

This was a two-month first project and it stops short in places worth naming up front:

- **No nutrition data.** The calorie and macro information the app was conceived around never got built. Recipes link out; they carry no nutritional facts of their own.
- **Goals do not persist.** They live in an `ArrayList` behind an `ArrayAdapter`, so leaving the screen or rotating the device clears them.
- **Food recognition is not wired up in this repo.** `APIActivity` posts the captured image to a placeholder endpoint and prints the raw response into a `TextView`. No key is committed, and nothing parses the reply.
- **The capture uses the camera intent's thumbnail**, not a full-resolution photo — a few hundred pixels being sent to something asked to identify food.
- **Leftover scaffolding.** `APIActivity` is still locked to landscape and still carries the Android TV banner and "Leanback APIActivity" label from the template it was generated from, and `StartScreenActivity` has no manifest entry.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Java | Primary language |
| Android SDK (API 24+, target 33) | Mobile platform |
| Android Studio | IDE |
| Firebase Authentication | User sign-in & registration |
| Unirest Java | HTTP calls from the recognition screen |
| Gradle | Build system |

---

## 🚀 Setup & Running

### Prerequisites
- Android Studio (Flamingo or newer)
- Java 17+ (JDK)
- An Android device or emulator running API 24+

### Installation

```bash
git clone https://github.com/ThaiBenjamin/FoodFit.git
```

1. Open Android Studio
2. Select **Open an existing project** and choose the `FoodFit` folder
3. Wait for Gradle sync to complete
4. Run on an emulator or connected device via the **Run** button

> **Note:** Firebase configuration (`google-services.json`) is included in the repo. If you fork this project, replace it with your own Firebase project config.

> **Note:** The recognition screen needs an endpoint and an API key, neither of which is committed. Supply them at build time — a `buildConfigField` fed from the gitignored `local.properties` is the usual way.

---

## 🧠 What I Built and Why

FoodFit came out of one question: what if your phone could look at your meal and tell you what was in it? I'd started paying attention to what I ate, and when our class was assigned a group software project, that became the thing we chased.

It was my first time working on a development team, leading part of a project, using version control, and building an app from the ground up rather than to an assignment spec. Firebase taught me what a managed backend buys you — auth took an afternoon instead of a week. Splitting the work across four people taught me that dividing responsibilities doesn't remove the need to talk to each other.

The honest lesson is the one in the Limitations section. We tried to build everything — recognition, calories, recipes, goals, to-do lists, accounts — and each idea was really a project. We finished the breadth and ran out of the two months before any single feature was done, including the one the app was named for. Given it again, I'd ship food recognition working end to end and nothing else.

A longer write-up: [FoodFit: My First Journey into Mobile Development](https://medium.com/@25bthai52/foodfit-my-first-journey-into-mobile-development-48a80a064615)
