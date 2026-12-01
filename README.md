<div align="center">

# 🚨 AvertIQ

### AI-Powered Disaster Impact Forecasting & Rescue Resource Optimisation

**Smarter Disaster Response. Better Resource Allocation. Safer Communities.**

*Every Minute Matters. Every Resource Counts.*

<p>
  <img src="https://img.shields.io/badge/Project-AvertIQ-0B7C8C?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Domain-Disaster%20Management-EF6C00?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Frontend-React%20%2B%20Vite-61DAFB?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Mapping-Leaflet-65A30D?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Prototype-8E44AD?style=for-the-badge" />
</p>

**See the Situation • Prioritise Fairly • Adapt the Plan**

</div>

---

## 📌 About The Project

**AvertIQ** is a disaster response decision-support platform designed to improve emergency resource allocation, disaster impact assessment and rescue planning.

During floods and other emergency situations, response teams must make critical decisions with limited resources, changing road conditions and incomplete information.

AvertIQ addresses these challenges by bringing disaster-affected communities, available resources, road conditions and response planning into one interactive platform.

The system uses transparent prioritisation logic to identify high-priority communities, allocate available resources based on priority, distance and capacity, and adapt rescue plans when road blockages occur.

AvertIQ aims to make disaster response planning more structured, explainable and adaptable.

---

## 🎯 Project Objectives

- Improve disaster response planning.
- Identify high-priority affected communities.
- Optimise limited emergency resources.
- Visualise affected areas and resource availability.
- Simulate road blockages and route disruptions.
- Automatically recalculate resource assignments.
- Compare original and updated rescue plans.
- Identify underserved communities.
- Support transparent and explainable decision-making.

---

## 🌟 Key Features

### 🗺️ 1. Interactive Disaster Map

A centralized map-based interface for understanding disaster situations.

- Visualise affected communities.
- Display disaster severity.
- Identify emergency resource hubs.
- Show available routes.
- Display affected locations and resource distribution.
- Interactive map markers and layers.

### 🚑 2. Smart Resource Allocation

A resource allocation mechanism designed to distribute limited emergency resources according to priority and availability.

- Priority-Based Community Selection.
- Distance-Based Resource Assignment.
- Resource Capacity Management.
- Remaining Need Assessment.
- Ambulance and Rescue Resource Planning.
- Relief Resource Distribution.

### 🚧 3. Road Blockage Simulation

Simulate disruptions in road connectivity to understand their impact on rescue operations.

- Block Critical Routes.
- Simulate Road Disruptions.
- Visualise Affected Routes.
- Identify Disrupted Assignments.
- Restore Blocked Roads.

### 🔄 4. Automatic Resource Reallocation

AvertIQ adapts the response plan when road conditions change.

- Recalculate Resource Assignments.
- Identify Affected Communities.
- Generate Updated Allocation Plans.
- Compare Original and Updated Plans.
- Highlight Changes in Resource Coverage.

### 📊 5. Response Dashboard

A centralized response control room for monitoring disaster response activities.

- Total Estimated Need.
- Population Coverage.
- Deployed Resources.
- Communities Awaiting Assistance.
- Interactive Disaster Map.
- Resource Allocation Controls.
- Road Blockage Simulation.
- Plan A vs Plan B Comparison.

---

## 🧠 Decision-Making & Allocation Logic

AvertIQ uses a transparent heuristic-based prioritisation approach for its prototype.

The system considers four major factors:

| Factor | Description |
|---|---|
| Severity | Level of disaster impact |
| Urgency | Immediate assistance requirement |
| Vulnerable Population | Percentage of vulnerable people |
| Isolation | Accessibility challenges faced by communities |

### Priority Score

The prototype uses the following illustrative formula:

```text
Priority Score =

25 × Severity
+ 20 × Urgency
+ 0.18 × Vulnerable Population (%)
+ 6 × Isolation
```

The resulting score helps prioritise communities requiring assistance.

### Resource Allocation Process

1. Calculate community priority scores.
2. Rank communities according to priority.
3. Identify available emergency resources.
4. Consider distance and remaining requirements.
5. Check resource capacity constraints.
6. Assign resources to prioritised communities.
7. Recalculate assignments when road conditions change.

**Note:** The formula uses demonstration weights and simplified assumptions. It is a heuristic-based decision mechanism, not a trained machine learning model.

---

## 🔄 System Workflow

AvertIQ follows a structured disaster response workflow.

```text
        INCIDENT DATA
             |
             ▼
    LOAD DEMO SCENARIO
             |
             ▼
     INTERACTIVE DISASTER MAP
             |
             ▼
    IDENTIFY AFFECTED COMMUNITIES
             |
             ▼
      CALCULATE PRIORITY
             |
             ▼
    SMART RESOURCE ALLOCATION
             |
             ▼
      GENERATE PLAN A
             |
             ▼
    ROAD BLOCKAGE SIMULATION
             |
             ▼
    RECALCULATE ASSIGNMENTS
             |
             ▼
      GENERATE PLAN B
             |
             ▼
    COMPARE RESPONSE PLANS
             |
             ▼
      UPDATED RESPONSE PLAN
```

---

## 🏗️ System Architecture

AvertIQ follows a modular frontend architecture.

### 1. Presentation Layer

Responsible for the user interface and interaction.

- React
- Vite
- CSS / Tailwind
- Interactive Dashboard
- Responsive UI Components

### 2. Interactive Mapping Module

Responsible for geographical visualisation.

- Leaflet
- OpenStreetMap
- Community Markers
- Resource Hub Markers
- Road and Route Layers

### 3. Resource Allocation Module

Responsible for prioritisation and resource distribution.

- Priority Scoring
- Distance-Based Assignment
- Capacity Constraints
- Remaining Need Calculation

### 4. Simulation Module

Responsible for modelling changing disaster conditions.

- Road Blockage Simulation
- Route Restoration
- Disruption Analysis
- Assignment Recalculation

### 5. Plan Comparison Module

Responsible for comparing different response scenarios.

- Original Plan (Plan A)
- Updated Plan (Plan B)
- Resource Coverage Comparison
- Allocation Changes

### 6. Data Layer

Manages prototype data and scenario state.

- Disaster Data
- Resource Inventory
- Road Status
- Scenario State
- Saved Plans using LocalStorage

### Future Backend Extensions

Potential backend capabilities include:

- REST APIs
- Secure Authentication
- Database Integration
- Verified Real-Time Disaster Feeds
- Advanced Machine Learning Models

These are future extensions and are not part of the current prototype architecture.

---

## 🛠️ Technology Stack

| Category | Technology |
|---|---|
| Frontend Framework | React |
| Build Tool | Vite |
| Programming Language | JavaScript |
| Styling | CSS / Tailwind |
| Interactive Mapping | Leaflet |
| Map Data | OpenStreetMap |
| Charts & Visualisation | Recharts |
| Prototype Data Storage | LocalStorage / JSON |
| Version Control | Git & GitHub |

---

## 📊 Performance & Evaluation Metrics

AvertIQ focuses on evaluating response planning through meaningful indicators.

### Coverage

Measures estimated people receiving assistance compared with the estimated population requiring assistance.

```text
Coverage (%) =

(People Served / People Needing Assistance) × 100
```

### Fairness

Evaluates resource distribution across different communities, including remote and underserved locations.

### Resilience

Compares resource allocation before and after simulated road disruptions.

### Resource Utilisation

Helps understand how available emergency resources are distributed across affected communities.

---

## 🔐 Responsible Design & Safety

Disaster response systems require reliable information and careful decision-making.

AvertIQ follows these prototype design principles:

- Transparent prioritisation logic.
- Explainable resource allocation.
- Visibility into underserved communities.
- Awareness of changing road conditions.
- Clear distinction between simulated and verified information.
- Avoiding unsupported claims about prediction accuracy.

**Safety Disclaimer:** AvertIQ is a decision-support prototype using simulated disaster data, illustrative locations and simplified distances. It is not a live emergency dispatch system and must not be used to direct real emergency responders.

---

## 🚀 Future Enhancements

Potential future developments include:

- Real-Time Disaster Data Integration.
- Advanced Flood Impact Prediction.
- AI-Based Disaster Severity Assessment.
- Intelligent Route Optimisation.
- Live Emergency Resource Tracking.
- Weather API Integration.
- GIS-Based Geographic Analysis.
- Backend API Development.
- Secure User Authentication.
- Database Integration.
- Advanced Machine Learning Models.
- Multi-Disaster Support.

*These are proposed enhancements, not claims of currently implemented functionality.*

---

## 🌍 Expected Impact

AvertIQ aims to improve how emergency response resources are planned and distributed during disasters.

By combining interactive mapping, transparent prioritisation, resource allocation and disruption simulation, the platform seeks to:

- Improve visibility of affected communities.
- Support faster response planning.
- Reduce inefficient resource allocation.
- Highlight underserved locations.
- Improve adaptability during road disruptions.
- Support more explainable emergency decisions.

### Our Vision

**To make disaster response planning smarter, more transparent and more resilient through technology.**

---

## 👨‍💻 Project Information

| Field | Details |
|---|---|
| Project Name | AvertIQ |
| Domain | Disaster Management |
| Category | Decision Support System |
| Project Type | Web-Based Prototype |
| Primary Focus | Disaster Impact Forecasting & Rescue Resource Optimisation |
| Development Approach | Modular Frontend Architecture |
| Data Approach | Simulated Disaster Scenarios |

---

## 📜 License

This project is developed for educational, research and demonstration purposes.

A suitable open-source license can be added according to the project's ownership and distribution permissions.

---

<div align="center">

# 🚨 AvertIQ

### Every Minute Matters. Every Resource Counts.

**See the Situation. Prioritise Fairly. Adapt the Plan.**

Built with Technology for Better Disaster Response.

</div>
