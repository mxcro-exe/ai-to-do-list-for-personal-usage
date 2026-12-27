<div align="center">

<img src="assets/banner.svg" alt="Mxcro To Do List: Enterprise Suite v2.4" width="100%">

<br>

**A dark-first personal productivity suite featuring Atomic List View, a 4-column Kanban Matrix, Velocity Analytics, and an AI Diagnostics Hub.**

![HTML5](https://img.shields.io/badge/HTML5-DOM_Snapshot-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-Styled_UI-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Lucide](https://img.shields.io/badge/Icons-Lucide_SVG-6366F1?style=for-the-badge)
![Netlify](https://img.shields.io/badge/Hosted-Netlify-00C7B7?style=for-the-badge&logo=netlify&logoColor=white)
![Suite](https://img.shields.io/badge/Version-Enterprise_Suite_v2.4-7C3AED?style=for-the-badge)

[**💡 Overview**](#-overview) &nbsp;•&nbsp; [**🔄 Workflow**](#-productivity-workflow) &nbsp;•&nbsp; [**✨ Features**](#-features) &nbsp;•&nbsp; [**📸 Previews**](#-interface-previews) &nbsp;•&nbsp; [**🚀 Quick Start**](#-quick-start) &nbsp;•&nbsp; [**🧩 Architecture**](#-architecture)

</div>

---

## 💡 Overview

**Mxcro To Do List (Enterprise Suite v2.4)** is a personal productivity web workspace deployed at [`mxcro-to-do-list-ai.netlify.app`](https://mxcro-to-do-list-ai.netlify.app/). It unifies day-to-day task capture, four-stage Kanban execution, streak and XP analytics, and heuristic AI workload diagnostics inside a responsive sidebar shell.

> [!NOTE]
> This repository archives the captured DOM snapshot ([`Mxcro To Do List.html`](Mxcro%20To%20Do%20List.html)) and four full-screen UI captures (`Screenshot 2026-08-11 *.png`) from the live Netlify app. External bundled scripts referenced under `./Mxcro To Do List_files/` are not stored in this repo—use the live Netlify URL for full interactive execution.

---

## 🔄 Productivity Workflow

```mermaid
flowchart LR
    A(["⚡ Quick Add Objective"]) --> B(["📋 Atomic List and Priority"]) --> C(["🗂️ Kanban Matrix (4 Stages)"]) --> D(["📈 Analytics and XP Streak"]) --> E(["🧠 AI Diagnostics Audit"]) --> F(["💾 Export JSON State"])
    classDef blue fill:#2563eb,stroke:#93c5fd,color:#fff
    classDef violet fill:#7c3aed,stroke:#c4b5fd,color:#fff
    classDef teal fill:#0f766e,stroke:#5eead4,color:#fff
    classDef amber fill:#d97706,stroke:#fcd34d,color:#fff
    class A,B blue
    class C,D violet
    class E amber
    class F teal
```

---

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

#### 📋 Atomic List View
Quick-capture input (`Press Enter` + `+ Quick Add`), circular SVG completion rings (`0%`–`100%`), pin/star markers, priority pills (`Critical`, `High`, `Medium`, `Low`), category badges (`GENERAL`, `ENGINEERING`, `DEPLOYMENT`, `AI CORE`, `ANALYTICS`), inline status selectors, and per-task `Optimize with AI Core` triggers.

</td>
<td width="50%" valign="top">

#### 🗂️ Kanban Board Matrix
Four-column workflow matrix (**Pending**, **In Progress**, **Waiting**, **Completed**) with live column counters, concise task descriptions, priority indicators, and inline status dropdowns.

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 📊 Analytics Engine
Tracks **Completion Matrix**, **Current Streak** (Days), **Ecosystem Efficiency** (`%`), and gamified **Experience Level** (`LVL` + `XP`), paired with a Mon–Sun **Chronological Efficiency Performance** curve and a **Task Allocation Priority Breakdown** chart (`Active` vs `Completed`).

</td>
<td width="50%" valign="top">

#### 🧠 AI Diagnostics Hub
Features the **Predictive Cognitive AI Suite** (`V2.4 ACTIVE`) with **Run Full AI Audit**, mode tabs (**Diagnostic Audits** and **Interactive AI Query Assistant**), **Full Workload Audit**, **Critical Path Analysis**, and **Velocity Telemetry**.

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🔍 Search, Filtering & Themes
Global top-bar filter (`Filter current view space...`), priority selector (`All Priorities`, `Critical Only`, `High`, `Medium`, `Low`), Light/Dark mode toggle, and `⌘K` command palette shortcut indicator.

</td>
<td width="50%" valign="top">

#### 💾 State Export & Import
Dedicated sidebar controls for **Export System State** and **Import Data Matrix** (`.json` files) to back up or migrate workspace tasks.

</td>
</tr>
</table>

---

## 📸 Interface Previews

| Atomic List View | Kanban Board Matrix |
| :---: | :---: |
| ![Atomic List View](Screenshot%202026-08-11%20223859.png) | ![Kanban Board Matrix](Screenshot%202026-08-11%20223904.png) |
| **Analytics Engine** | **AI Diagnostics Hub** |
| ![Analytics Engine](Screenshot%202026-08-11%20223911.png) | ![AI Diagnostics Hub](Screenshot%202026-08-11%20223916.png) |

---

## 🚀 Quick Start

### 1️⃣ Launch the Live Web App
Open the deployed Netlify application directly in your browser:
- **Live URL:** `https://mxcro-to-do-list-ai.netlify.app/`

### 2️⃣ Browse the Archived Snapshot Locally

```bash
git clone https://github.com/mxcro-exe/ai-to-do-list-for-personal-usage.git
cd ai-to-do-list-for-personal-usage
python -m http.server 8080
```

Then open `http://localhost:8080/Mxcro%20To%20Do%20List.html` (or view the four PNG previews directly).

---

## 🧩 Architecture

```mermaid
flowchart LR
    HDR["🔍 Top Header (Search, Priority Filter, Theme Toggle)"] --> NAV["🧭 Sidebar Navigation (⌘K Command Hint)"]
    NAV --> V1["📋 Atomic List View"]
    NAV --> V2["🗂️ Kanban Board Matrix"]
    NAV --> V3["📊 Analytics Engine"]
    NAV --> V4["🧠 AI Diagnostics Hub"]
    V1 <--> JSON["💾 Export System State / Import JSON Matrix"]
    V2 <--> JSON
    V3 <--> JSON
    V4 <--> JSON
    classDef ui fill:#2563eb,stroke:#93c5fd,color:#fff
    classDef views fill:#7c3aed,stroke:#c4b5fd,color:#fff
    classDef ai fill:#d97706,stroke:#fcd34d,color:#fff
    classDef data fill:#0f766e,stroke:#5eead4,color:#fff
    class HDR,NAV ui
    class V1,V2,V3 views
    class V4 ai
    class JSON data
```

<details>
<summary><b>📁 Project Structure</b></summary>

<br>

```text
ai-to-do-list-for-personal-usage/
├── assets/
│   └── banner.svg                       # Repository SVG header banner
├── Mxcro To Do List.html                # Captured DOM snapshot from mxcro-to-do-list-ai.netlify.app
├── Screenshot 2026-08-11 223859.png     # Atomic List View screenshot
├── Screenshot 2026-08-11 223904.png     # Kanban Board Matrix screenshot
├── Screenshot 2026-08-11 223911.png     # Analytics Engine screenshot
├── Screenshot 2026-08-11 223916.png     # AI Diagnostics Hub screenshot
└── README.md                            # Repository documentation
```

</details>
