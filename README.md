<div align="center">

<img src="assets/banner.svg" alt="Mxcro To Do List: Enterprise Suite v2.4" width="100%">

<br>

**A dark-first productivity suite unifying Atomic task capture, a 4-stage Kanban matrix, XP velocity analytics, and an AI Diagnostics Hub.**

[**Launch Live App**](https://mxcro-to-do-list-ai.netlify.app/) &nbsp;&bull;&nbsp; [**Inspect Snapshot**](Mxcro%20To%20Do%20List.html) &nbsp;&bull;&nbsp; [**App Gallery**](#-interface-gallery) &nbsp;&bull;&nbsp; [**State Flow**](#-workspace-state-flow)

</div>

---

## Interface Gallery

Every view captured directly from the live deployment at [`mxcro-to-do-list-ai.netlify.app`](https://mxcro-to-do-list-ai.netlify.app/):

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="Screenshot%202026-08-11%20223859.png">
        <img src="Screenshot%202026-08-11%20223859.png" alt="Atomic List View showing Quick Add bar, completion rings, priority pills, and AI Core actions" width="100%">
      </a>
      <p align="center">
        <strong>1. Atomic List View</strong><br>
        <sub>Quick-capture input (<code>Press Enter</code> / <code>+ Quick Add</code>), circular 0%–100% progress rings, priority pills (<code>Critical</code>, <code>High</code>, <code>Medium</code>, <code>Low</code>), category badges, and per-task <code>Optimize with AI Core</code>.</sub>
      </p>
    </td>
    <td width="50%" valign="top">
      <a href="Screenshot%202026-08-11%20223904.png">
        <img src="Screenshot%202026-08-11%20223904.png" alt="Kanban Board Matrix with Pending, In Progress, Waiting, and Completed columns" width="100%">
      </a>
      <p align="center">
        <strong>2. Kanban Board Matrix</strong><br>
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
        <strong>3. Analytics Engine</strong><br>
        <sub>Tracks <b>Completion Matrix</b>, <b>Current Streak</b>, <b>Ecosystem Efficiency</b>, and <b>Experience Level</b> (<code>LVL</code> + <code>XP</code>) alongside a Mon–Sun efficiency curve and Active vs. Completed bar breakdown.</sub>
      </p>
    </td>
    <td width="50%" valign="top">
      <a href="Screenshot%202026-08-11%20223916.png">
        <img src="Screenshot%202026-08-11%20223916.png" alt="AI Diagnostics Hub showing Predictive Cognitive AI Suite v2.4 audit tools" width="100%">
      </a>
      <p align="center">
        <strong>4. AI Diagnostics Hub</strong><br>
        <sub><b>Predictive Cognitive AI Suite</b> (<code>V2.4 ACTIVE</code>) with <code>Run Full AI Audit</code>, <b>Diagnostic Audits</b> &amp; <b>Interactive AI Query Assistant</b> tabs, Full Workload Audit, Critical Path Analysis, and Velocity Telemetry.</sub>
      </p>
    </td>
  </tr>
</table>

---

## Workspace State Flow

Tasks transition seamlessly across list capture, Kanban execution, gamified telemetry, and cognitive workload audits inside the sidebar shell:

```mermaid
stateDiagram-v2
    [*] --> AtomicList
    state "Atomic List View" as AtomicList
    state "Kanban Board Matrix" as KanbanBoard
    state "Analytics Engine" as Analytics
    state "AI Diagnostics Hub" as AIDiagnostics

    AtomicList --> KanbanBoard : Move across 4 columns
    KanbanBoard --> AtomicList : Inline priority or filter
    AtomicList --> Analytics : Completion updates XP
    KanbanBoard --> Analytics : Stage velocity telemetry
    Analytics --> AIDiagnostics : Run workload audit
    AIDiagnostics --> AtomicList : Optimize with AI Core
```

---

## Suite Surface Specification

| Module / Control | Interactive Elements Verified in `Mxcro To Do List.html` |
| --- | --- |
| **Atomic List View** | Quick Add input, checkbox completion toggle, pin/star markers, SVG ring (`0%`–`100%`), Sparkles AI trigger, status select (`Pending`, `In Progress`, `Completed`, `Waiting`), delete |
| **Kanban Board Matrix** | Four-column matrix (`Pending`, `In Progress`, `Waiting`, `Completed`) with live counts and inline status switches |
| **Analytics Engine** | 4 KPI cards (`Completion Matrix`, `Current Streak`, `Ecosystem Efficiency`, `Experience Level`), Mon–Sun efficiency curve, priority allocation breakdown |
| **AI Diagnostics Hub** | `Run Full AI Audit`, `Diagnostic Audits` & `Interactive AI Query Assistant` tabs, `Full Workload Audit`, `Critical Path Analysis`, `Velocity Telemetry` |
| **Global Header & Sidebar** | Top search (`Filter current view space...`), priority dropdown (`All`, `Critical Only`, `High`, `Medium`, `Low`), Light/Dark toggle, `⌘K` command hint, `Export System State` & `Import Data Matrix` (`.json`) |

---

## Launch & Local Snapshot

- **Live Web App (Full Interactive Runtime):** [`https://mxcro-to-do-list-ai.netlify.app/`](https://mxcro-to-do-list-ai.netlify.app/)
- **Archived DOM Snapshot:** [`Mxcro To Do List.html`](Mxcro%20To%20Do%20List.html)

```bash
git clone https://github.com/mxcro-exe/ai-to-do-list-for-personal-usage.git
cd ai-to-do-list-for-personal-usage
python -m http.server 8080
# Open http://localhost:8080/Mxcro%20To%20Do%20List.html
```

> [!NOTE]
> This repository preserves the captured DOM snapshot (`Mxcro To Do List.html`) and four full-screen UI screenshots (`Screenshot 2026-08-11 *.png`). External compiled assets referenced under `./Mxcro To Do List_files/` are not checked into this archive—launch [`mxcro-to-do-list-ai.netlify.app`](https://mxcro-to-do-list-ai.netlify.app/) for live client-side execution.
