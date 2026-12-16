# Vehicle Service Management (`Vehicle-Service`)

Enterprise low-code automotive service workflow and case lifecycle architecture built with **Pega Blueprint** and **Pega App Studio** (`Blueprint ID: BP-2418280`).

[![Platform](https://img.shields.io/badge/Platform-Pega_Infinity_%2724.1-006BB6?style=flat-square)](#)
[![Blueprint](https://img.shields.io/badge/Pega_Blueprint-BP--2418280-1F538D?style=flat-square)](#)
[![UI](https://img.shields.io/badge/UI-Pega_App_Studio-0F172A?style=flat-square)](#)
[![License](https://img.shields.io/badge/License-Proprietary-DC2626?style=flat-square)](LICENSE.md)

---

## Visual Preview

![VehicleServiceManagement Work Portal Preview](screenshots/FINAL_CASE_RUN_RESOLVED_COMPLETED.png)

```mermaid
flowchart LR
    Intake["1. Service Request Intake & Validation"] --> Inspection["2. Vehicle Inspection & Condition Rating"]
    Inspection --> Estimate["3. Cost Estimate (Labor + Parts)"]
    Estimate --> Approval{"4. Customer Approval"}
    Approval -->|Approved| Routing{"5. Vehicle Type Routing"}
    Approval -->|Rejected| Closed["Resolved (Rejected)"]
    Routing -->|Heavy Vehicle| HeavyQ["HeavyVehicleQueue"]
    Routing -->|Other Types| LightQ["LightVehicleQueue"]
    HeavyQ --> Exec["6. Auto-Assigned Technician Execution"]
    LightQ --> Exec
    Exec --> Notify["7. Case Resolution & Customer Notification"]
```

- **Repository Artifacts**: [Pega Blueprint Overview PDF](Pega%20Blueprint%20-%20Vehicle%20Service%20Management.pdf) · [Technical Architecture Report](REPORT.pdf) · [Walkthrough Video](video/VehicleServiceManagement_Demo_Tharunkumar_K.webm) · [UI & Story Screenshots](screenshots/) · [Blueprint Export](Vehicle%20Service%20Management%2020260829T165023927%20GMT.blueprint)

---

## Existing Solutions & Critical Gaps

- **Fragmented Intake & Unvalidated Requests**: Traditional service-center workflows rely on manual paper forms or disconnected spreadsheets, leading to missing `Vehicle ID`, `Vehicle Model`, `Vehicle Type`, or `Issue Description` fields at intake.
- **Unsequenced Inspections & Manual Costing**: Without enforced stage gates, estimates are often quoted before a formal `Vehicle Inspection` (`Inspection Notes` and `Condition Rating`) is completed, and labor/parts totals are calculated manually with high error rates.
- **Informal Customer Approvals**: Verbal or ad-hoc estimate approvals create billing disputes and leave rejected requests in ambiguous states without clean case resolution.
- **Static Technician Assignment & No SLA Governance**: Manual dispatch fails to separate heavy-vehicle workloads from light-vehicle bays and lacks automated deadline tracking, causing overdue jobs to go unflagged and unescalated.

---

## Proposed Solution

`Vehicle-Service` (`VehicleServiceManagement`, Pega Blueprint `BP-2418280`) models the entire automotive service lifecycle as a structured **Pega Infinity '24.1** case type (`Vehicle Service Request`):

- **Validated Intake & Sequenced Stages**: Enforces required vehicle and issue metadata at submission, then gates `Service Estimate` generation behind completed `Vehicle Inspection` records.
- **Automated Costing & Approval Gate**: Computes `Total Cost = Labor Cost + Parts Cost` automatically and routes itemized estimates to the customer for explicit `Approval Status` before any repair work begins.
- **Queue-Based Routing & Auto-Assignment**: Routes approved cases to `HeavyVehicleQueue` or `LightVehicleQueue` based on `Vehicle Type` and auto-assigns technicians.
- **Built-In SLA Escalation & Completion Alerts**: Enforces a **2-day Goal** (flagging) and **3-day Deadline** (priority escalation) while persisting 7 local data objects and dispatching completion summaries.

---

## Technical Approach & System Architecture

The application orchestrates 6 personas/channels, 7 local Pega System of Record (SOR) data objects, rule-based work queues, and SLA timers within **Pega App Studio**:

```mermaid
flowchart TD
    Customer["Customer / Intake Channel"] -->|"Submit Request"| Case["Vehicle Service Request Case"]
    Case -->|"Stage 1: Validate"| Intake["Intake & Data Validation"]
    Intake -->|"Stage 2: Assign Advisor"| Inspection["Vehicle Inspection (Notes & Condition Rating)"]
    Inspection -->|"Stage 3: Compute Total Cost"| Estimate["Service Estimate (Labor + Parts)"]
    Estimate -->|"Stage 4: Approval Gate"| Approval{"Customer Approval Status"}
    Approval -->|"Rejected"| ResolvedRejected["Resolved - Rejected"]
    Approval -->|"Approved"| Router{"Vehicle Type Router"}
    Router -->|"Heavy Vehicle"| HeavyQ["HeavyVehicleQueue"]
    Router -->|"Other Types"| LightQ["LightVehicleQueue"]
    HeavyQ -->|"Auto-Assign Technician"| Exec["Service Execution & Status"]
    LightQ -->|"Auto-Assign Technician"| Exec
    Exec -->|"Stage 5: Resolve"| Notify["Service Completion Notification"]
    SLA["SLA Governance (2-Day Goal / 3-Day Deadline)"] -.->|"Flag & Escalate Priority"| Case
    SOR[("7 Local Pega Data Objects")] <-->|"Persist History"| Case
```

---

## Impact

- **Eliminates Intake & Estimation Errors**: Mandatory field validation, sequenced inspection-before-estimate gating, and automated `Total Cost` calculation remove manual handoff gaps.
- **Accelerates Bay Dispatch**: Rule-based routing between `HeavyVehicleQueue` and `LightVehicleQueue` with automatic technician assignment reduces idle queue time.
- **Enforces Accountability & Auditability**: The 2-day Goal / 3-day Deadline SLA prevents stalled cases, while 7 linked local data objects (`Customer`, `Vehicle`, `Vehicle Service Request`, `Vehicle Inspection`, `Service Estimate`, `Service Assignment`, `Service Completion Notification`) maintain a complete service history.

---

## Key Features

- **End-to-End Case Lifecycle (`Vehicle Service Request`)**: Automates automotive service operations from initial customer submission (validating `Vehicle ID`, `Vehicle Model`, `Vehicle Type`, and `Issue Description`) through inspection, estimation, approval, execution, and case resolution.
- **Sequenced Inspection & Automated Cost Estimation**: Enforces completion of `Vehicle Inspection` (`Inspection Notes` and `Condition Rating`) by a Service Advisor prior to generating a `Service Estimate`, automatically computing `Total Cost = Labor Cost + Parts Cost`.
- **Customer Estimate Approval Gate**: Captures explicit `Approval Status` from the customer on itemized labor and parts costs—advancing approved requests to service execution and resolving rejected requests cleanly.
- **Rule-Based Queue Routing & Auto-Assignment**: Automatically routes cases during service execution by vehicle class (`HeavyVehicleQueue` for heavy vehicles and `LightVehicleQueue` for all other vehicle types) while auto-assigning technicians and tracking `Service Status` and `Service Summary`.
- **SLA Governance & Escalation**: Applies a Service-Level Agreement with a **2-day Goal** (flagging cases approaching deadline) and a **3-day Deadline** (automatically escalating case priority when breached).
- **Reusable Data Objects & Completion Alerts**: Links 7 local Pega data objects (`Customer`, `Vehicle`, `Vehicle Service Request`, `Vehicle Inspection`, `Service Estimate`, `Service Assignment`, `Service Completion Notification`) across 6 personas/channels to preserve vehicle service history and dispatch completion summaries (`Case ID`, `Vehicle ID`, `Vehicle Model`, `Service Summary`, `Total Cost`).

---

## Tech Stack

| Layer | Technology / Component | Purpose |
| :--- | :--- | :--- |
| **Case Management Platform** | Pega Infinity '24.1 / Pega Blueprint (`BP-2418280`) | Low-code case lifecycle orchestration (`VehicleServiceManagement`) |
| **Workflow & Routing** | `Vehicle Service Request` Case Type, `HeavyVehicleQueue`, `LightVehicleQueue` | Multi-stage service workflow, vehicle-type routing, and automatic technician assignment |
| **Data Model (Local SOR)** | `Customer`, `Vehicle`, `Vehicle Service Request`, `Vehicle Inspection`, `Service Estimate`, `Service Assignment`, `Service Completion Notification` | Reusable entity tracking and service history persistence |
| **SLA & Personas** | 2-Day Goal / 3-Day Deadline SLA; 6 Personas & Channels | Deadline flagging, priority escalation, and role-based participation |
| **Documentation & Evidence** | Pega `.blueprint`, `REPORT.pdf`, `docs/`, `screenshots/`, `video/` | Exported blueprint definition, technical report, user story captures (`US-001`–`US-010`), and demo recording |

---

## Author & Links

<table border="0" itemscope itemtype="https://schema.org/Person">
  <tr>
    <td width="130" align="center" valign="middle">
      <img src="https://github.com/Tharun4743.png" width="105" style="border-radius: 6px;" alt="Tharunkumar K — Full Stack Developer & AI Systems Engineer at V.S.B. Engineering College" title="Tharunkumar K — V.S.B. Engineering College (VSBEC)" itemprop="image" />
    </td>
    <td>
      <h3 itemprop="name">Tharunkumar K</h3>
      <p>
        <b itemprop="jobTitle">Full-Stack Systems Engineer &amp; AI/ML Developer</b> | <b>V.S.B. Engineering College (VSBEC)</b><br/>
        🎓 <b>B.Tech in Information Technology</b> — <b>V.S.B. Engineering College, Karur</b> (Batch 2024–2028)<br/>
        💼 <b>Full-Stack Engineering Intern</b> — <b>Neura Global</b> (Certificate ID: <code>NG/SIP/2026/015</code>) · <b>Software Intern</b> — <b>Infosys Springboard</b><br/>
        🏆 <b>1st Place Winner</b> — <b>Code Thugs 2K26</b> | 🥉 <b>3rd Prize</b> — <b>Neural Minds AI/ML Hackathon</b><br/>
        🇮🇳 <b>National Finalist</b> — <b>Odoo × NMIT 2026 &amp; India Innovates 2026</b> | 🚀 <b>SIH 2025 &amp; 2026 Top 50 Nominee</b>
      </p>
      <p>
        🚀 <b>Flagship Engineering Systems:</b><br/>
        • ⚡ <b>GOAT Code Editor (GOAT-CE)</b> — Real-Time Collaborative Web IDE, WebRTC Voice Mesh &amp; AI &nbsp;<a href="https://github.com/Tharun4743/GOAT-CE"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://goatcode-editor.onrender.com"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        • 🏛️ <b>VSBEC IT Vault (TaskManager)</b> — Institutional Task Governance, Coding Sandbox &amp; LeetCode/GitHub Sync &nbsp;<a href="https://github.com/Tharun4743/taskmanager"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://taskmanagervsbec.vercel.app/"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        <a href="https://tharunkumark4743.netlify.app/"><img src="https://img.shields.io/badge/Portfolio-0284c7?style=flat-square&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>&nbsp;
        <a href="https://github.com/Tharun4743"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>&nbsp;
        <a href="https://www.linkedin.com/in/tharunkumark4743"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>&nbsp;
        <a href="https://leetcode.com/u/Tharunkumar__K/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=flat-square&logo=leetcode&logoColor=white" alt="LeetCode" /></a>&nbsp;
        <a href="mailto:tharunkumark42007@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
      </p>
    </td>
  </tr>
</table>

---

## License

This repository and its associated architectural specifications, Pega Blueprint artifacts, documentation, and media are governed by the proprietary terms in [LICENSE.md](LICENSE.md).

<!--
SEO & Recruiter Metadata:
Project: Vehicle-Service (Vehicle Service Management)
Platform: Pega Infinity '24.1, Pega Blueprint (BP-2418280), Pega App Studio
Domain: Enterprise Low-Code Workflow, Case Lifecycle Management, Automotive Service Operations
Core Concepts: Case Types, SLA Escalation, Queue-Based Routing (HeavyVehicleQueue, LightVehicleQueue), Local Data Objects, Automated Cost Estimation, Approval Workflows
Author: Tharunkumar K (V.S.B. Engineering College, Karur | GitHub: Tharun4743)
-->