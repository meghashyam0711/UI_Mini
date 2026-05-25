# 🏋️‍♂️ FitGen-Z — The Strength Training Companion for Gen-Z

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![HTML5](https://img.shields.io/badge/HTML5-supported-orange.svg)](#)
[![CSS3](https://img.shields.io/badge/CSS3-custom-blue.svg)](#)
[![React](https://img.shields.io/badge/React-18-blue.svg)](#)
[![GSAP](https://img.shields.io/badge/GSAP-Animations-green.svg)](#)

FitGen-Z is a responsive, highly interactive static web application designed to take the guesswork out of strength training. Tailored for the Gen-Z lifestyle, it provides curated exercise guides, interactive progress tracking, tailored workout schedules, and structured nutritional plans. Built with high-fidelity animations, a modern dark-mode aesthetic, and client-side state management, FitGen-Z allows users to seamlessly plan, track, and optimize their fitness journey.

---

## ✨ Key Features

*   **🏡 Dynamic Homepage & Navigation**
    *   Interactive, auto-sliding carousel detailing application mechanics, backed by rich GSAP (GreenSock Animation Platform) transitions.
    *   An elegant, responsive side navigation bar that adapts based on user login states.
*   **💪 Complete Exercise & Equipment Directory**
    *   Comprehensive exercise catalogs grouped by **Muscle Groups** (Chest, Triceps, Biceps, Abs, Back, Quads, Glutes, Shoulders, Trapezius, Forearms, Adductors, Abductors, Calves, and Lower Back).
    *   Filtered lists based on available **Gym Equipment** (Dumbbells, Barbells, Kettlebells, Lat Pulldown, Cable Crossover, Hi-Lo Pulley Cable, Row Cable, Rope Cable, BOSU® Balance Trainer, TRX, Resistance Bands, Swiss Ball, and Pull-up Bar).
*   **📊 React-Powered Gym Tracker**
    *   Log workout name, weight (kg), sets, and reps.
    *   Real-time data visualization via **Chart.js** line graph showcasing your strength trends.
    *   Favorite workouts pinning system (starred workouts).
    *   Local persistence so history remains intact across page refreshes.
*   **📅 Personalized Workout Schedules**
    *   Interactive accordion schedules for different fitness levels:
        *   *Beginner*: Weekly single-muscle split with warmups and safety-focused exercises.
        *   *Intermediate*: Increased volume, compound lifts, and detailed active recovery.
        *   *Expert*: High-intensity two-muscle density splits, advanced muscle building techniques, and core workouts.
*   **🥗 Structured Diet & Nutrition Plans**
    *   Custom nutritional roadmaps split by dietary preferences (Vegetarian and Non-Vegetarian) and experience levels (Beginner, Intermediate, Expert).
    *   Macro breakdowns (proteins, carbs, fats), caloric targets, and specific guidelines for pre- and post-workout nutrition.
*   **👤 Account Management & Fitness Profiles**
    *   Client-side user registration and authentication flow.
    *   Personal dashboard tracking monthly weight fluctuations, body fat percentages, consistency streaks, program completion progress bars, and recent achievements.

---

## 🛠️ Technology Stack

FitGen-Z leverages modern client-side web technologies for a zero-installation, fast-loading, offline-first experience:

*   **Core**: HTML5 (Semantic elements), CSS3 (Custom styling, variables, modern grid, flexbox layout).
*   **Styling & Utility Framework**: [TailwindCSS](https://tailwindcss.com/) (loaded via CDN) for responsive utility layouts.
*   **Interactivity & Logic**: [React.js](https://react.dev/) v18 (loaded via CDN with Babel compilation) powering the dynamic tracking page, diet plans, schedule planner, and login dashboard.
*   **Animations**: [GSAP (GreenSock)](https://gsap.com/) for fluid transitions, micro-animations, slide-ins, and menu toggles.
*   **Data Visualization**: [Chart.js](https://www.chartjs.org/) for beautiful, responsive progress charting.
*   **Storage**: HTML5 `localStorage` for lightweight, client-side persistence of registered user accounts and logged workout logs.

---

## 📂 Project Structure

```text
mini project/
├── static/                      # Static assets and custom stylesheets
│   └── css/                     # Folder reserved for modular stylesheets
├── uid_final_project/           # Main source folder containing pages and media
│   ├── home page main.html      # Landing page / Main hub
│   │
│   │── Core Workspaces
│   ├── login.html               # User Login Form (React + LocalStorage)
│   ├── create-account.html      # Registration Form (React + LocalStorage)
│   ├── profile.html             # User dashboard, body stats, and achievements
│   ├── tracker.html             # React-powered Gym Tracker & Chart.js graph
│   ├── schedule.html            # Workout schedules (Beginner, Intermediate, Expert)
│   ├── diet.html                # Diet plans (Vegetarian, Non-Vegetarian)
│   ├── help.html                # FAQ and Customer Support links
│   │
│   │── Exercise Pages (By Muscle Group)
│   │   ├── Chest.html, Back.html, Shoulder.html, Biceps.html, Triceps.html,
│   │   ├── Abs.html, Quads.html, Glutes.html, Hamstring.html, Calves.html,
│   │   ├── Forearms.html, Trapezius.html, Adductor.html, Abductor.html,
│   │   └── Lower back.html
│   │
│   │── Equipment Pages (By Equipment Type)
│   │   ├── Dumbbells.html, Barbells.html, Kettlebells.html, LatPulldown.html,
│   │   ├── CableCrossover.html, HiLoPulleyCable.html, RowCable.html, RopeCable.html,
│   │   ├── BosuBall.html, TRX.html, HandleBands.html, LoopBands.html,
│   │   ├── MiniLoopBands.html, MedicineBall.html, SwissBall.html, and PullUpBar.html
│   │
│   └── Assets & Media
│       └── [Images/JPGs/PNGs for exercises, equipment, and carousel mockups]
└── README.md                    # Project documentation (this file)
```

---

## 🚀 Getting Started

Since FitGen-Z is fully client-side and serverless, there is no setup or build process required. 

### Option 1: Direct File Launch
1. Clone or download this repository to your local machine.
2. Navigate to the `uid_final_project/` folder.
3. Double-click [home page main.html](file:///d:/SEM%204/UI/mini%20project/uid_final_project/home%20page%20main.html) to launch the app directly in your preferred web browser.

### Option 2: Live Server (Recommended)
To ensure all relative pathways load optimally and prevent potential CORS limitations, run the app using a local HTTP server:
*   **VS Code**: Install the **Live Server** extension, open the project root directory, and click **Go Live**.
*   **Python Server**: Run the following command in the project root directory:
    ```bash
    python -m http.server 8000
    ```
    Then open your browser and navigate to `http://localhost:8000/uid_final_project/home%20page%20main.html`.

---

## 📖 How to Use

1.  **Sign Up & Sign In**: Go to the sidebar menu, click **Create Account**, register a username and password, then login.
2.  **Explore Workouts**: Navigate to the **Exercises** tab. Choose your target muscle group or filter by the equipment available at your gym.
3.  **Formulate a Schedule**: Click **Schedule** and choose between Beginner, Intermediate, and Expert splits. Tap on any training day to reveal the list of target exercises.
4.  **Adopt a Nutrition Plan**: Select **Diet Plans** and read the macro requirements, suggested meal guides, and supplements designed to match your experience and dietary preferences.
5.  **Log Your Workouts**: Go to the **Tracker** page, enter your lifts (exercise name, weight in kg, sets, and reps), and hit **Add Workout**. See your metrics immediately plotted on the visual progress line graph!
