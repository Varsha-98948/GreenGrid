# 🧩 GreenGrid

### Your coding journey, growing one commit at a time.

> **Every problem solved. Every approach explored. Every revision saved. One place to see how far you've come.**

GreenGrid is a developer growth dashboard that brings your coding practice, GitHub activity, and progress together in one place.

A developer's journey is more than a contribution graph. It's the problems you solve, the different approaches you experiment with, the improvements you make, and the consistency you build along the way.

GreenGrid helps you capture those little milestones and turn them into a visible record of your growth.

---

## 🌱 What Makes GreenGrid?

| Feature | What it does |
| --- | --- |
| 🧠 **Problem Tracking** | Save coding problems with difficulty levels, tags, and personal notes. |
| 📝 **Solution Revisions** | Keep multiple versions of a solution and track how your approach evolves. |
| ⚡ **LeetCode Auto-Capture** | Detect accepted LeetCode submissions and save them to GreenGrid with one click. |
| 🐙 **GitHub Sync** | Commit saved solutions and revisions directly to your GitHub repository. |
| 📅 **Progress Dashboard** | Visualize coding activity, consistency, and contribution history. |
| 👥 **Friends & Progress** | Connect with friends and follow each other's coding journeys. |
| 🔐 **Flexible Authentication** | Sign in using GitHub OAuth or email and password. |

---

## ⚡ From LeetCode to GreenGrid

### The GreenGrid Chrome Extension

Manually copying every accepted solution into a tracker interrupts the problem-solving process.

The **GreenGrid Chrome Extension** removes that extra step by connecting LeetCode directly to your GreenGrid account.

Built with Chrome's Manifest V3, the extension detects accepted submissions and lets you save them without leaving the problem page.

### How It Works

1. **Connect** — Open the GreenGrid extension and sign in using GitHub OAuth or your email and password.
2. **Code** — Solve and submit problems on [LeetCode](https://leetcode.com/problems/) as you normally would.
3. **Detect** — The extension monitors the submission status and recognizes when a solution is accepted.
4. **Save** — A small confirmation card appears in the bottom-right corner. Select **Yes, Save** to send your solution and language information to GreenGrid.
5. **Track & Sync** — GreenGrid creates a new problem entry or adds a revision to an existing one. The solution is then committed to your connected GitHub repository.

### Under the Hood

- **Smart Deduplication:** Avoids repeated save prompts when pages refresh or LeetCode dynamically re-renders content.
- **Isolated Interface:** Uses a Shadow DOM-based floating card to prevent styling conflicts with LeetCode.
- **Environment Switching:** Switch between production and local development directly from the extension popup.

| Environment | Backend |
| --- | --- |
| 🌐 Production | `https://greengrid-byh0.onrender.com` |
| 💻 Local | `http://localhost:8080` |

---

## 🧠 More Than a List of Solved Problems

GreenGrid doesn't just remember that you solved a problem. It helps preserve **how you solved it**.

Every problem can be organized using difficulty levels and tags, while its solutions can evolve through revisions.

### Solution History

- Edit an existing revision or save a completely new one.
- Preserve previous implementations instead of overwriting your work.
- Revisit older approaches and compare improvements.
- Commit any saved revision directly to GitHub.

Think of it as a development journal for your problem-solving journey.

---

## 🐙 Your Code, Connected to GitHub

GreenGrid connects your coding practice with your GitHub identity.

### GitHub Integration

- **GitHub OAuth 2.0:** Sign in using your GitHub account.
- **JWT Authentication:** Manage authenticated sessions across the web application and Chrome extension.
- **Repository Sync:** Commit coding problems and their revisions directly to your connected repository.
- **Contribution Activity:** Fetch GitHub profile information and contribution history for your dashboard.

Your solutions stay connected to your GitHub workflow instead of getting lost in a separate tracker.

---

## 📊 Progress You Can Actually See

Consistency is easier to maintain when you can see it.

GreenGrid turns your coding activity into a visual record of your progress.

### Contribution Calendar

Explore your daily coding activity, identify patterns, and keep track of your consistency through a contribution-style calendar.

### Friends & Progress

Coding doesn't have to be a solo journey.

- Send and accept friend requests.
- View your friends' coding progress.
- Compare contribution calendars.
- Stay motivated through shared progress and accountability.

---

## 🏗️ How GreenGrid Works

GreenGrid follows a client-server architecture with a central **Spring Boot backend** connecting the web application and Chrome extension to its external services.

### System Architecture

```mermaid
flowchart TB
    subgraph Clients["CLIENTS"]
        Web["🌐 Web Application<br/>HTML · CSS · JavaScript"]
        Ext["🧩 Chrome Extension<br/>React · TypeScript"]
    end

    API["⚙️ Spring Boot Backend<br/>Java · Maven · REST APIs"]

    subgraph Services["INTEGRATIONS & DATA"]
        DB[("🗄️ Supabase<br/>PostgreSQL")]
        GH["🐙 GitHub APIs<br/>OAuth · Repository Sync"]
        App["🧠 Application Services<br/>Authentication · Problems<br/>Revisions · Friends"]
    end

    Web --> API
    Ext --> API
    API --> App
    App --> DB
    App --> GH
```

### Architectural Breakdown

| Component | Responsibility |
| --- | --- |
| **Web Frontend** | Displays the dashboard, problem editor, contribution calendar, and friends interface. |
| **Chrome Extension** | Detects accepted LeetCode submissions, extracts solution code and metadata, and communicates with the backend. |
| **Spring Boot Backend** | Handles authentication, problem management, solution revisions, GitHub commits, and application logic. |
| **Supabase / PostgreSQL** | Stores application data and persistent records. |
| **GitHub Integration** | Handles OAuth authentication, repository operations, and contribution data. |

---

## 🛠️ Technology Stack

| Layer | Technologies |
| --- | --- |
| **Web Frontend** | HTML5, CSS3, JavaScript |
| **Chrome Extension** | Manifest V3, React 18, TypeScript, Vite |
| **Backend** | Java, Spring Boot, Maven, JWT |
| **Authentication** | GitHub OAuth 2.0 |
| **Database** | Supabase, PostgreSQL, Flyway |
| **Integrations** | GitHub API, REST APIs |
| **CI/CD** | GitHub Actions |
| **Deployment** | GitHub Pages, Render |

---

## 🚀 Run the Chrome Extension Locally

Want to try the extension in your own Chrome browser? Follow these steps.

### 1. Build the Extension

Open a terminal in the project directory and run:

```bash
cd extension
npm install
npm run build
```

This installs the dependencies and compiles the React and TypeScript application into:

```text
extension/dist/
```

### 2. Load It into Chrome

1. Open `chrome://extensions` in Google Chrome.
2. Enable **Developer mode** using the toggle in the top-right corner.
3. Click **Load unpacked**.
4. Select the `extension/dist` folder.
5. Pin the GreenGrid extension to your Chrome toolbar.

### 3. Start Using GreenGrid

Open the extension, sign in to your account, and head over to LeetCode.

Solve a problem, get an accepted submission, and let GreenGrid take care of the tracking.

---

## 🌐 Live Deployment

| Service | Link |
| --- | --- |
| **GreenGrid Web Application** | [Open GreenGrid](https://varsha-98948.github.io/GreenGrid/) |
| **Backend API** | [GreenGrid Backend](https://greengrid-byh0.onrender.com) |

---

## 🤝 The People Behind GreenGrid

GreenGrid is built through collaboration, ideas, and a shared interest in making developer progress easier to track.

**[Varsha Jairam](https://github.com/Varsha-98948)**  
*Creator & Developer*

**[Atharva Deshmukh](https://github.com/DeadShotKira)**  
*Contributor* — Contributed to **Friends & Progress** feature and Developed the **Chrome Extension**.

---

<p align="center">
  <b>🧩 Every small step adds up.</b>
  <br/>
  Track your progress. Preserve your solutions. Keep growing.
  <br/><br/>
  <i>Built for developers, one problem at a time.</i>
</p>
