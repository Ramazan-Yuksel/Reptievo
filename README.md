<p align="center">
  <img src="assets/logo.png" width="170" alt="Reptievo Logo"/>
</p>

<h1 align="center">Reptievo</h1>

<p align="center">
<b>Train Smarter. Lift Better.</b>
</p>

<p align="center">
Smart fitness companion built with Python, Kotlin, Supabase and Oracle Cloud (previously AWS EC2).
</p>

<p align="center">
<a href="https://play.google.com/store/apps/details?id=com.ramazanyuksel.liftiq">
<img src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png" alt="Get it on Google Play" height="60"/>
</a>
</p>

<p align="center">
📱 <b>Available now on Google Play:</b>
<a href="https://play.google.com/store/apps/details?id=com.ramazanyuksel.liftiq">play.google.com/store/apps/details?id=com.ramazanyuksel.liftiq</a>
</p>

<p align="center">
<b>LinkedIn Company Page</b>
</p>

<p align="center">
<a href="https://www.linkedin.com/company/reptievo/?viewAsMember=true">linkedin.com/company/reptievo</a>
</p>

---

# Overview

Reptievo is a fitness assistant designed to remove the guesswork from strength training. Instead of manually calculating calories, protein intake, workout progression, and training volume, Reptievo automatically generates personalized workout plans and nutrition targets using a modern backend architecture.

The application combines native Android development with intelligent backend services to deliver a complete, end-to-end fitness companion — from onboarding to daily training to long-term progression.

---

## 📱 Screenshots

<p align="center">
  <img src="./screenshots/screenshot2.png" width="200"/>
  <img src="./screenshots/screenshot5.png" width="200"/>
  <img src="./screenshots/screenshot4.png" width="200"/>
  <img src="./screenshots/screenshot6.png" width="200"/>
  <img src="./screenshots/screenshot8.png" width="200"/>
</p>

<p align="center">
<i>Dashboard · Weekly Plan · Workout History · Stats · Reptievo AI</i>
</p>

---

## ✨ Features

### 🤖 Reptievo AI

Meet your pocket-sized digital fitness coach! Reptievo AI is integrated directly into the dashboard to guide your fitness journey and answer your questions.
* Powered by **Google Gemini 3.5 Flash Lite** for lightning-fast and highly accurate responses.
* Custom-trained via tailored context injection on the application's unique RPE philosophy, features, and mechanics.
* Context-Aware Memory: Maintains conversational context by remembering your recent messages within the active chat session, allowing for natural, multi-turn interactions and follow-up questions.
* Personalized Coaching: Uses your current profile—including your fitness goal, body measurements, and experience level—and workouts logged since Monday to provide tailored training and nutrition advice. Takes your recorded weights, sets, reps, and RPE scores into account, and recognizes when no workouts have been logged for the current week.
* Provides instant help with app navigation, workout mechanics, hypertrophy science, and macro nutrition.
* Strictly stays in character — it won't answer non-fitness related prompts! 🛡️
* Rate-limited to 40 messages per user per day to ensure fair usage and service stability.
* Advanced RAG Integration: Employs Retrieval-Augmented Generation using Google's multilingual `gemini-embedding-001` model and Supabase pgvector, so questions are matched to nutrition data by meaning, in any supported language.
* Dynamic Knowledge Base: Instantly retrieves highly accurate nutritional data from a seamlessly integrated database of 200+ food items to provide precise, science-based macro advice.

### 🧭 Smart Onboarding

* Personalized user profile
* Body measurements (height, weight, age)
* Goal selection (bulk, cut, maintain)
* Experience level (beginner → advanced)
* Activity level

### 🍎 Nutrition Calculator

Automatically calculates:

* BMR (Basal Metabolic Rate)
* TDEE (Total Daily Energy Expenditure)
* Daily calorie target
* Calorie and carbohydrate cycling for all goals: higher targets on scheduled workout days and lower targets on rest days, while preserving the weekly calorie budget and keeping protein and fat grams constant.

### 🏋️ Intelligent Workout Planning

* Personalized weekly workout plans
* Beginner / Intermediate / Advanced support
* Equipment-aware weight generation
* Science-based exercise ratios

### 📈 Progressive Overload

Reptievo automatically adjusts training intensity based on:

* RPE (Rate of Perceived Exertion) score
* Previous workout performance
* Weight progression over time
* Full performance history
* Cutting-aware progression: RPE 1–6 follows normal progression, while RPE 7–9 keeps weight and reps unchanged. At RPE 10, reps are reduced first; at 8 reps or fewer, weight is reduced where equipment limits allow. Sets remain unchanged.

### 🧠 Smart Exercise Memory

When an exercise is swapped, removed, and later re-added to the plan, Reptievo doesn't reset it to a generic baseline. It intelligently restores progress in this priority order:

1. **Current plan** — if the exercise already exists elsewhere in your active plan, its weight/reps/sets are reused
2. **Workout history** — if not in the current plan, the most recent logged performance is used, with progressive overload applied
3. **Baseline calculation** — only if the exercise has never been performed, a fresh baseline is generated from body stats and experience level

### 📝 Workout Tracking

Track every session in detail:

* Exercises
* Sets & repetitions
* Weight
* RPE

### 🏃 Cardio Tracking

Log cardio sessions with MET-based calorie calculations:

* Treadmill walking & running (speed and incline aware)
* Stationary bike
* Elliptical, stair climber, and rowing machine
* Automatic calorie burn calculation based on body weight and duration

### 🔧 Workout Customization

* Reorder exercises
* Override weights, sets, and reps
* Swap exercises for tier-ranked alternatives (equipment-quality-based ordering)
* Add or remove exercises from any day
* Real-time synchronization with the backend

### 📊 Weekly Summary & Analytics

* Reptievo automatically generates a detailed end-of-week breakdown to visualize your training progress. It compares your total weekly volume and completed sets against the previous week, calculating your exact volume progression with percentages. The summary automatically detects and highlights any new Personal Records (PRs) achieved during the week.Share your achievements with personalized PR cards featuring the exercise name, weight lifted, and record date. Share them through your favorite apps or save them to your gallery. Additionally, it features an 8-week volume trend line chart and a muscle group distribution bar chart to help you analyze exactly how much volume was allocated to each specific muscle group.
* Browse previous weeks to review your workout history and compare performance across weeks using weekly summaries, volume trends, and personal records.

### 🧾 Non-Destructive Profile Updates

Editing your profile (weight, goal, activity level, etc.) recalculates your nutrition targets without wiping out your progressive overload history — your weight/reps progression on each exercise stays intact instead of resetting to baseline.

### 🌙 Recovery Detection

If no workout is scheduled for today, Reptievo automatically displays a Recovery Day, encouraging rest as part of the training cycle.

### ⏰ Smart Workout Reminder

A scheduled daily alarm fires around 22:00 and checks your training status. If you have exercises planned for the day and at least one is still unlogged, Reptievo sends a gentle push notification to keep you accountable without being intrusive. The alarm re-arms itself every day and after a device reboot, and rest days never trigger a notification.

### 🌍 Multilingual Support

Fully localized interface supporting 8 languages out of the box:
* English
* Turkish
* German
* Spanish
* French
* Italian
* Portuguese
* Russian

Users can seamlessly switch languages on the fly without needing to restart the application.

### 🔒 Secure Communication

All traffic between the app and backend is encrypted end-to-end:

* Full HTTPS enforced via a free Let's Encrypt SSL certificate
* Nginx reverse proxy in front of the API with automatic HTTP → HTTPS redirection
* Certificates auto-renew, no manual maintenance required

### 🔄 Forced Update System

Reptievo checks the required minimum app version against the backend on every launch. If a device is running an outdated build, it's blocked with a full-screen prompt and redirected straight to the Google Play listing to update — ensuring all users stay on a consistent, supported version.

### 🔐 Seamless Session Handling

A proactive JWT refresh interceptor checks token expiry before every request and silently renews it in the background when needed. Users are never unexpectedly logged out mid-session, and a synchronized fallback mechanism prevents duplicate refresh calls when multiple requests fire at once.

### ⚙️ Account & Security

* Secure password change
* Email verification on signup with a custom branded confirmation page (instead of the default provider page)
* Token-based authentication with automatic rotation
* Clear, localized error messages (e.g. wrong password vs. account not found) shown in the language you selected
---

## 🛠 Tech Stack

**Android**

* Kotlin
* Jetpack Compose
* Material 3
* Retrofit
* Coroutines
* DataStore

**Backend**

* Python
* FastAPI
* PostgreSQL
* Supabase (Auth + Database)
* Google Gemini 3.5 Flash Lite API (AI)

**Infrastructure**

* Oracle Cloud Infrastructure (OCI) — previously hosted on AWS EC2
* Nginx (reverse proxy)
* Let's Encrypt SSL (HTTPS)
* DuckDNS (dynamic DNS)
* Brevo (transactional email)
* GitHub Actions (CI/CD — automated deployment on every push to main)


## 🧪 Testing

284 automated tests covering API contracts, data handling, and frontend UI flows. Testing identified 4 application bugs, all of which were subsequently fixed.

---

## 🏗 Architecture

```text
Android App (Kotlin / Jetpack Compose)
              │
              ▼
   HTTPS (Nginx + Let's Encrypt)
              │
              ▼
     REST API (FastAPI)
              │
              ▼
   Supabase (Auth + PostgreSQL)
```

---

## ✅ Current Features

* Reptievo AI (Intelligent fitness assistant powered by Gemini 3.5 Flash Lite)
* Personalized AI coaching based on your profile and current week's workout logs, including RPE scores
* Authentication & email verification (with custom branded confirmation page)
* User onboarding
* Nutrition calculator
* Baseline workout generator
* Progressive overload engine
* Smart exercise memory on re-add
* Cardio tracking with calorie calculation
* Workout history
* Exercise overrides & swaps (tier-ranked alternatives)
* Weekly summary & visual analytics (volume trends, muscle distribution)
* Automatic PR (Personal Record) tracking
* Shareable PR cards with gallery saving
* Recovery day detection
* Smart workout reminder (Sends a push notification around 22:00 if planned exercises are still unlogged)
* Multilingual support (English, Turkish, German, Spanish, French, Italian, Portuguese, Russian)
* Non-destructive profile updates
* Profile management
* Secure password change
* HTTPS-secured API communication
* Seamless session handling (proactive token refresh)
* Forced update enforcement
* Automated CI/CD deployment

---

## 📄 Legal

* [Privacy Policy](./PRIVACY_POLICY.md)
* [Terms & Conditions](./TERMS_AND_CONDITIONS.md)
* [License](./LICENSE) — this project is proprietary software.

---

## 👤 Author

**Ramazan Yüksel**
Computer Engineering Student · Backend Developer · Android Developer

[GitHub](https://github.com/Ramazan-Yuksel) · [LinkedIn (Reptievo)](https://www.linkedin.com/company/reptievo/)
