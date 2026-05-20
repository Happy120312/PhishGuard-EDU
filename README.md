# 🎣 PhishGuard-EDU — Educational Phishing Simulation Tool

> **⚠️ FOR ACADEMIC / LAB USE ONLY — NOT FOR MALICIOUS PURPOSES**

A cybersecurity demonstration tool built for a college project that simulates a phishing attack using a fake **BGMI UC Top-Up** page. It captures credentials entered by users and displays them on a real-time admin dashboard — helping students understand how social engineering attacks work and why they're dangerous.

---

## 📸 What's Inside

| Page | URL | Description |
|------|-----|-------------|
| 🎮 **Phishing Page** | `http://localhost:3000` | Fake BGMI UC top-up page with login form |
| 📊 **Admin Dashboard** | `http://localhost:3000/admin` | Real-time dashboard showing captured credentials |
| ⏳ **Redirect Page** | *(auto)* | "Session Expired" page shown after form submission |

---

## ✨ Features

- **BGMI-themed phishing page** — UC top-up interface with selectable packages (60 UC to 8100 UC)
- **Admin Dashboard** — Live stats (visits, captures, conversion rate, unique IPs)
- **Credential Table** — Click-to-reveal passwords, timestamps, user agents, IP addresses
- **Export Data** — Download captured credentials as JSON
- **Auto-refresh** — Dashboard updates every 3 seconds
- **Clear Data** — One-click reset of all captured data
- **Responsive Design** — Works on desktop and mobile

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| **Node.js** | Backend runtime |
| **Express.js** | Web server & API |
| **HTML/CSS/JS** | Frontend (no frameworks) |
| **In-memory storage** | Credential storage (resets on server restart) |

---

## 🚀 How to Run

### Prerequisites
- **Node.js** installed on your PC ([download here](https://nodejs.org/))

### Steps

1. **Open a terminal** in this project folder:
   ```
   cd c:\Users\happy\OneDrive\Documents\PhishGuard-EDU
   ```

2. **Install dependencies** (first time only):
   ```
   npm install
   ```

3. **Start the server**:
   ```
   node server.js
   ```

4. **Open in browser**:
   - Phishing Page → [http://localhost:3000](http://localhost:3000)
   - Admin Dashboard → [http://localhost:3000/admin](http://localhost:3000/admin)

5. **Test it**: Enter fake credentials on the phishing page and watch them appear on the dashboard.

---

## 📂 Project Structure

```
PhishGuard-EDU/
├── server.js              # Express server (handles routes & credential capture)
├── package.json           # Project configuration & dependencies
├── README.md              # This file
├── node_modules/          # Installed dependencies
└── public/
    ├── phish.html         # BGMI UC Top-Up phishing page
    ├── admin.html         # Admin dashboard with live stats
    └── redirect.html      # "Session Expired" redirect page
```

---

## 🔄 How It Works

```
Victim visits phishing page (localhost:3000)
        ↓
Enters Player ID, Email & Password
        ↓
Form submits to /login (POST)
        ↓
Server captures & stores credentials in memory
        ↓
Victim is redirected to "Session Expired" page
        ↓
Attacker views captured data on Admin Dashboard (/admin)
```

---

## 📡 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/` | Serves the phishing page |
| `POST` | `/login` | Captures submitted credentials |
| `GET` | `/admin` | Serves the admin dashboard |
| `GET` | `/api/captures` | Returns all captured data as JSON |
| `POST` | `/api/clear` | Clears all captured data |
| `GET` | `/api/export` | Downloads captured data as JSON file |

---

## ⚠️ Legal Disclaimer

This tool is built **strictly for educational purposes** as part of a college cybersecurity project. It demonstrates how phishing attacks work to raise security awareness.

**DO NOT** use this tool to:
- Target real users without their explicit consent
- Collect actual credentials from unsuspecting victims
- Deploy on public servers or networks

Unauthorized use of phishing tools is **illegal** under the IT Act (India) and similar cybercrime laws worldwide. The developer is not responsible for any misuse.

---

## 👨‍💻 Author

Built as a college project to demonstrate social engineering concepts in cybersecurity.

---

*"The best way to defend against phishing is to understand how it works."*
