<div align="center">

<img src="assets/banner.svg" alt="Mxcro To Do List: Enterprise Suite v2.4" width="100%">

<br><br>

**A dark-first AI productivity suite uniting Atomic task capture, a 4-stage Kanban matrix, XP velocity analytics, and a Predictive Cognitive AI Diagnostics Hub.**

[![Live App](https://img.shields.io/badge/Live_Demo-Netlify_CDN-00C7B7?style=for-the-badge&logo=netlify&logoColor=white)](https://mxcro-to-do-list-ai.netlify.app/)
[![Suite Version](https://img.shields.io/badge/Suite-v2.4_Active-7C3AED?style=for-the-badge)](#)
[![Command Palette](https://img.shields.io/badge/Shortcuts-%E2%8C%98K_Command_Bar-F59E0B?style=for-the-badge)](#)
[![Data Sync](https://img.shields.io/badge/Backup-JSON_State_Matrix-2563EB?style=for-the-badge)](#)

[**🚀 Launch Live App**](https://mxcro-to-do-list-ai.netlify.app/) &nbsp;•&nbsp; [**🖼️ UI Gallery**](#-interface-gallery) &nbsp;•&nbsp; [**🔄 State Flow**](#-workspace-state-flow) &nbsp;•&nbsp; [**🧰 Suite Tools**](#-suite-surface--tooling-specification) &nbsp;•&nbsp; [**📦 Local Preview**](#-launch--local-snapshot)

</div>

---

## 🖼️ Interface Gallery

Every view captured directly from the live production deployment at [`mxcro-to-do-list-ai.netlify.app`](https://mxcro-to-do-list-ai.netlify.app/):

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="Screenshot%202026-08-11%20223859.png">
        <img src="Screenshot%202026-08-11%20223859.png" alt="Atomic List View showing Quick Add bar, completion rings, priority pills, and AI Core actions" width="100%">
      </a>
      <p align="center">
        <strong>1. ⚡ Atomic List View</strong><br>
        <sub>Quick-capture input (<code>Press Enter</code> / <code>+ Quick Add</code>), circular <code>0%–100%</code> progress rings, priority pills (<code>Critical</code>, <code>High</code>, <code>Medium</code>, <code>Low</code>), category badges, and per-task <code>Optimize with AI Core</code>.</sub>
      </p>
    </td>
    <td width="50%" valign="top">
      <a href="Screenshot%202026-08-11%20223904.png">
        <img src="Screenshot%202026-08-11%20223904.png" alt="Kanban Board Matrix with Pending, In Progress, Waiting, and Completed columns" width="100%">
      </a>
      <p align="center">
        <strong>2. 📋 Kanban Board Matrix</strong><br>
        <sub>Four live workflow columns (<code>PENDING</code>, <code>IN PROGRESS</code>, <code>WAITING</code>, <code>COMPLETED</code>) with per-column item counters, priority pills, and inline status dropdowns.</sub>
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="Screenshot%202026-08-11%20223911.png">
        <img src="Screenshot%202026-08-11%20223911.png" alt="Analytics Engine featuring KPI cards, Mon-Sun efficiency curve, and priority bar chart" width="100%">
      </a>
      <p align="center">
        <strong>3. 📊 Analytics Engine</strong><br>
        <sub>Tracks <b>Completion Matrix</b>, <b>Current Streak</b>, <b>Ecosystem Efficiency</b>, and <b>Experience Level</b> (<code>LVL</code> + <code>XP</code>) alongside a Mon–Sun efficiency curve and Active vs. Completed bar breakdown.</sub>
      </p>
    </td>
    <td width="50%" valign="top">
      <a href="Screenshot%202026-08-11%20223916.png">
        <img src="Screenshot%202026-08-11%20223916.png" alt="AI Diagnostics Hub showing Predictive Cognitive AI Suite v2.4 audit tools" width="100%">
      </a>
      <p align="center">
        <strong>4. 🤖 AI Diagnostics Hub</strong><br>
        <sub><b>Predictive Cognitive AI Suite</b> (<code>V2.4 ACTIVE</code>) with <code>Run Full AI Audit</code>, <b>Diagnostic Audits</b> &amp; <b>Interactive AI Query Assistant</b> tabs, Full Workload Audit, Critical Path Analysis, and Velocity Telemetry.</sub>
      </p>
    </td>
  </tr>
</table>

---

## 🔄 Workspace State Flow

Tasks transition seamlessly across quick capture, Kanban execution, gamified XP telemetry, and cognitive workload audits:

```mermaid
stateDiagram-v2
    [*] --> AtomicList
    state "⚡ Atomic List View" as AtomicList
    state "📋 Kanban Board Matrix" as KanbanBoard
    state "📊 Analytics Engine" as Analytics
    state "🤖 AI Diagnostics Hub" as AIDiagnostics

    AtomicList --> KanbanBoard : Drag / Move across 4 columns
    KanbanBoard --> AtomicList : Inline priority & search filter
    AtomicList --> Analytics : Completion awards XP & streak
    KanbanBoard --> Analytics : Stage velocity telemetry
    Analytics --> AIDiagnostics : Trigger Full Workload Audit
    AIDiagnostics --> AtomicList : Optimize with AI Core
```

---

## 🧰 Suite Surface & Tooling Specification

| Module / Surface | Core Controls & Architecture Verified in `Mxcro To Do List.html` |
| --- | --- |
| **⚡ Atomic List View** | Quick Add bar, SVG progress ring (`0%`–`100%`), pin/star priorities, Sparkles AI optimization trigger, status selector (`Pending`, `In Progress`, `Completed`, `Waiting`) |
| **📋 Kanban Matrix** | 4-column board (`Pending`, `In Progress`, `Waiting`, `Completed`), live badge totals, priority tags (`Critical`, `High`, `Medium`, `Low`) |
| **📊 Analytics Engine** | 4 KPI telemetry cards (`Completion Matrix`, `Current Streak`, `Ecosystem Efficiency`, `Experience Level`), Mon–Sun trend curve, Active vs. Completed bars |
| **🤖 AI Diagnostics Hub** | `Predictive Cognitive AI Suite v2.4`, `Run Full AI Audit`, `Interactive AI Query Assistant`, Critical Path Analysis, Velocity Telemetry |
| **🌐 Shell, Search & Sync** | Live search (`Filter current view space...`), Priority filter, Light/Dark theme switch, `⌘K` command bar, `Export System State` & `Import Data Matrix` (`.json`) |

---

## 🚀 Launch & Local Snapshot

- 🌐 **Live Production Runtime:** [`https://mxcro-to-do-list-ai.netlify.app/`](https://mxcro-to-do-list-ai.netlify.app/)
- 📄 **Captured DOM Snapshot:** [`Mxcro To Do List.html`](Mxcro%20To%20Do%20List.html)

```bash
git clone https://github.com/mxcro-exe/ai-to-do-list-for-personal-usage.git
cd ai-to-do-list-for-personal-usage
python -m http.server 8080
# Open http://localhost:8080/Mxcro%20To%20Do%20List.html
```

> [!NOTE]
> **Archive Transparency:** This repository preserves the captured DOM snapshot (`Mxcro To Do List.html`) and four full-screen UI screenshots (`Screenshot 2026-08-11 *.png`). External compiled JS/CSS chunks referenced under `./Mxcro To Do List_files/` are hosted live on [`mxcro-to-do-list-ai.netlify.app`](https://mxcro-to-do-list-ai.netlify.app/).
