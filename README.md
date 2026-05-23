# 🏥 HealthDash - Personal Health & Wellness Dashboard

[![PHP Version](https://img.shields.io/badge/PHP-8.2%2B-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net/)
[![Database](https://img.shields.io/badge/SQLite-3-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![Docker](https://img.shields.io/badge/Docker-Enabled-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![Render](https://img.shields.io/badge/Render-Deployed-46E3B7?style=for-the-badge&logo=render&logoColor=white)](https://render.com/)
[![License](https://img.shields.io/badge/License-MIT-brightgreen?style=for-the-badge)](https://opensource.org/licenses/MIT)

An elegant, secure, and fully-featured **Personal Health & Wellness Dashboard** designed to empower individuals on their wellness journey. Keep track of daily nutrition, hydration, exercise, and weight trends in one central, beautiful interface. Features an integrated **AI-Powered Health Assistant Chatbot** to provide personalized guidance on calorie deficits, muscle building, hydration goals, and training advice.

Built with **Vanilla PHP 8.2 (OOP/PDO)**, **SQLite3**, **Modern Vanilla CSS (Glassmorphism & Flexbox/Grid)**, and fully **Dockerized** with Apache for rapid, reliable cross-platform deployment.

---

## 🎯 Key Features

### 👤 1. Secure Authentication & Profile Management
*   **Cryptographic Security**: Native PHP password hashing (`password_hash` with Argon2/bcrypt algorithms) and session-based access controllers (`auth.php`).
*   **Personalization Engine**: Tailored tracking profiles with gender, height, birthdate, and real-time age calculations.

### 📊 2. Dynamic Health Tracking Modules
*   **Weight Tracker**: Log and monitor weight changes over time, establishing baseline targets.
*   **Hydration Tracker**: Set water goals (aggregate mL tracked daily) with quick-log triggers and comprehensive history tables.
*   **Calorie & Nutrition Log**: Log meals (breakfast, lunch, dinner, snacks) and calorie consumption (kcal) to track daily deficits or surpluses.
*   **Exercise Log**: Log workout activities, durations, and estimated calories burned. Displays your most recent session right on the main dashboard.

### 💬 3. Integrated AI Health Assistant Chatbot
*   **Instant Guidance**: Accessible directly from a slide-up floating widget on the dashboard.
*   **Contextual Help**: Get immediate feedback regarding weight-loss strategies, daily water intake goals, hydration metrics, exercise guidelines, and calorie budgets.
*   **Interactive Simulation**: Implements responsive, instant typing-simulated AI messaging to support user engagement.

### 🥗 4. Calorie Deficit Volumetric Food Guide
*   **High-Volume, Low-Calorie**: A dedicated nutritional lookup page detailing calorie-dense vs. volumetric-dense filling foods.
*   **Macronutrient Details**: Shows category, calories per 100g, protein values, and health benefits of superfoods like spinach, chicken breast, egg whites, Greek yogurt, and zucchini.

### 🐳 5. DevOps & Cloud Ready
*   **Multi-Stage Dockerization**: Packaged inside a custom PHP 8.2 Apache Docker container with integrated SQLite extensions and secure Apache write permissions.
*   **Render-Ready Deployment**: Includes `render.yaml` orchestration with persistent volume directory support to preserve the SQLite database across redeployments.

---

## 🛠️ Tech Stack & Architecture

### **Frontend**
*   **Core**: HTML5, Vanilla CSS3 (Custom variables, glassmorphism, fluid responsive layouts), and modern ES6+ Javascript (asynchronous UI state manipulation).
*   **Typography**: Clean & premium modern typography using the Google Font **Outfit** (weights 300, 400, 500, 600, 700).
*   **Visualizations**: Scalable vector graphics (SVGs), custom emojis, and built-in hooks for **Chart.js** library integration.

### **Backend & Database**
*   **Server Logic**: Vanilla PHP 8.2 (Modular design, session management, secure routing controls).
*   **Database Interface**: PHP Data Objects (PDO) with prepared statements to mitigate SQL injection vectors.
*   **Storage**: Lightweight and lightning-fast **SQLite3** database (`database.sqlite`) needing zero separate server overhead.

---

## 📐 System Architecture & Flow

```mermaid
graph TD
    User([User Client]) <-->|HTTPS / HTTP| Router{Apache / PHP Server}
    Router <-->|Session Checked| Auth[Auth Guard: includes/auth.php]
    Auth -->|Access Granted| Dashboard[Dashboard: dashboard.php]
    Auth -->|Guest Mode| Home[Landing Page: index.php]
    
    subgraph Data Tracking Modules
        Dashboard <--> Weight[Weight Logs: weight-history.php]
        Dashboard <--> Water[Water Logs: water-history.php]
        Dashboard <--> Calories[Calorie Logs: calories-history.php]
        Dashboard <--> Exercise[Exercise Logs: exercise-history.php]
        Dashboard --> FoodGuide[Volumetric Food Guide: deficit-foods.php]
        Dashboard --> Profile[Profile Management: profile.php]
    end

    subgraph Intelligent Assistant
        Dashboard <--> Chatbot[Floating AI Chatbot Widget]
    end

    subgraph Storage Layer
        Weight & Water & Calories & Exercise & Profile <-->|PDO Prepared Statements| DB[(SQLite Database: database.sqlite)]
    end
```

---

## 📁 Repository Structure

```text
personal-health-dashboard-main/
│
├── personal-health-dashboard-main/  # Core Application Subfolder
│   ├── assets/
│   │   └── style.css                # Custom CSS Design System (Glassmorphism, Variable Tokens)
│   │
│   ├── includes/
│   │   ├── auth.php                 # Authentication Controls & Session Security
│   │   ├── config.php               # PDO DB Connections & DB Auto-Initialization 
│   │   ├── database.sqlite          # Flat-File SQLite Database
│   │   ├── footer.php               # Shared Semantic HTML Footer
│   │   └── header.php               # Shared Navigation Header (Outfits Google Font, Chart.js)
│   │
│   ├── calories-history.php         # Calories & Meal Nutrition Tracker
│   ├── dashboard.php                # Master Dashboard UI (Metrics, Emojis, AI Chatbot Widget)
│   ├── deficit-foods.php            # Volumetric Eating Food Guide
│   ├── Dockerfile                   # PHP 8.2 Apache + SQLite Container Build Instructions
│   ├── exercise-history.php         # Physical Activity Logs
│   ├── index.php                    # Hero Landing Page
│   ├── login.php                    # Secure User Login Form
│   ├── logout.php                   # Secure Session Destruction
│   ├── profile.php                  # User Demographics & Health Profile Form
│   ├── registration.php             # New User Registration Page
│   ├── render.yaml                  # Infrastructure-as-Code for Render Cloud Deployments
│   ├── water-history.php            # Daily Hydration Logger
│   └── weight-history.php           # Body Weight Tracker
│
└── README.md                        # Project Documentation
```

---

## 💾 Database Schema

The system initializes automatically upon the first database connection. The SQLite database consists of 5 related tables:

```sql
-- 1. User Profiles & Credentials
CREATE TABLE IF NOT EXISTS users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    username TEXT UNIQUE NOT NULL,
    password_hash TEXT NOT NULL,
    birthdate DATE,
    height REAL,
    gender TEXT
);

-- 2. Weight Logging History
CREATE TABLE IF NOT EXISTS weight_logs (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER,
    weight REAL NOT NULL,
    log_date DATE NOT NULL,
    FOREIGN KEY(user_id) REFERENCES users(id)
);

-- 3. Daily Hydration History
CREATE TABLE IF NOT EXISTS water_logs (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER,
    amount_ml INTEGER NOT NULL,
    log_date DATE NOT NULL,
    FOREIGN KEY(user_id) REFERENCES users(id)
);

-- 4. Nutritional Meal Logging
CREATE TABLE IF NOT EXISTS calories_logs (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER,
    calories INTEGER NOT NULL,
    meal_type TEXT,
    log_date DATE NOT NULL,
    FOREIGN KEY(user_id) REFERENCES users(id)
);

-- 5. Physical Activity Logging
CREATE TABLE IF NOT EXISTS exercise_logs (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER,
    activity TEXT NOT NULL,
    duration_mins INTEGER NOT NULL,
    calories_burned INTEGER,
    log_date DATE NOT NULL,
    FOREIGN KEY(user_id) REFERENCES users(id)
);
```

---

## ⚡ Deployment & Local Installation

### 💻 Option 1: Local PHP Development Server
To run the project locally without Docker:
1. Make sure you have **PHP 8.2+** and **SQLite3** installed on your operating system.
2. Clone the repository and navigate to the application folder:
   ```bash
   git clone https://github.com/rajuyuvaraj/personal-health-dashboard-main.git
   cd personal-health-dashboard-main/personal-health-dashboard-main
   ```
3. Start the PHP built-in web server:
   ```bash
   php -S localhost:8000
   ```
4. Open your browser and navigate to `http://localhost:8000` to start tracking!

---

### 🐳 Option 2: Run with Docker (Recommended)
Running with Docker packages everything inside an Apache-based container:
1. Clone the repository and navigate to the application folder:
   ```bash
   git clone https://github.com/rajuyuvaraj/personal-health-dashboard-main.git
   cd personal-health-dashboard-main/personal-health-dashboard-main
   ```
2. Build the Docker image:
   ```bash
   docker build -t health-dashboard .
   ```
3. Run the container:
   ```bash
   docker run -d -p 8080:80 --name health-dash-app health-dashboard
   ```
4. Access the application on `http://localhost:8080`.

---

### ☁️ Option 3: Deploying to Render
The repository is fully optimized to be deployed to **Render** with persistent SQLite database storage:
1. Connect your GitHub repository to Render.
2. Create a new **Web Service**.
3. Choose the **Docker** runtime environment.
4. Render will automatically parse the `render.yaml` configuration file.
5. Set up a **Persistent Disk** (size `1 GB` is plenty) and mount it to `/var/www/html` or declare a disk path environment variable `RENDER_DISK_PATH` to ensure your database logs are persistent and never wiped during redeployments!

---

## 🛡️ Security Implementations
*   **Parameterized SQL Queries**: Fully prevents SQL Injection (SQLi) using PHP PDO prepared statements.
*   **Cryptographic Password Security**: Uses secure, high-entropy hashing (`password_hash`) to avoid storing plain passwords.
*   **XSS Protection**: Secure rendering of user content via `htmlspecialchars()` encoding before outputting to HTML.
*   **Session Guards**: Restricted page access using custom auth middleware (`auth.php`), redirecting unauthorized users instantly back to login views.

---

## 📜 License
Distributed under the **MIT License**. See `LICENSE` for more details.

---

## 👨‍💻 Developer
*   **Rajuyuvaraj** - *Creator & Lead Maintainer* - [@rajuyuvaraj](https://github.com/rajuyuvaraj)
