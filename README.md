<img src="assets/header.svg" width="100%" alt="João Victor da Silva — data & AI engineer for agtech">

<p align="center">
  <a href="https://github.com/joaovictorss04/PARSEC"><img src="https://img.shields.io/badge/flagship-PARSEC-34D399?style=flat-square&labelColor=0B1220" alt="PARSEC"></a>
  <img src="https://img.shields.io/badge/domain-agtech%20%C2%B7%20climate%20%C2%B7%20ERP-60A5FA?style=flat-square&labelColor=0B1220" alt="domain">
  <img src="https://img.shields.io/badge/workflow-AI--first%20%C2%B7%20human--in--the--loop-FBBF24?style=flat-square&labelColor=0B1220" alt="workflow">
  <img src="https://img.shields.io/badge/based%20in-S%C3%A3o%20Paulo%2C%20BR%20(UTC--3)-94A3B8?style=flat-square&labelColor=0B1220" alt="location">
</p>

```yaml
whoami:
  name:      João Victor da Silva
  role:      Planning & Climate Intelligence · Data / Software Engineer
  domain:    6 years in Brazil's sugar-energy sector — inputs, field ops, work orders, fleet, weather
  builds:    water-balance engines · climate data pipelines · ERP modules · multi-agent systems
  thesis:    the hard part is rarely the model — it's getting scattered operational data
             into a shape that systems and people can trust
  workflow:  AI writes fast; I own the business rules, the tests and the decisions
```

---

## ⚙️ Featured engineering

### 💧 [PARSEC](https://github.com/joaovictorss04/PARSEC) — water-balance engine for field operations

> *Can machines enter this farm tomorrow without compacting the soil?* PARSEC answers that per unit, from rain, evapotranspiration and soil water capacity.

Sequential daily water balance (**Thornthwaite–Mather, 1955**), computed strictly in `(unit, day)` order — state never leaks between farms:

```math
NEG\_AC_t = NEG\_AC_{t-1} + (P_t - ETP_t) \quad\text{when } P_t < ETP_t
```

```math
ARM_t = CAD \cdot e^{\,NEG\_AC_t / CAD} \qquad ETR_t = P_t + |ALT_t| \qquad DEF_t = ETP_t - ETR_t
```

```mermaid
flowchart LR
    A[CHIRPS v3<br/>Earth Engine] --> Q
    B[NASA POWER<br/>ETP] --> Q
    C[NOAA NMME<br/>anomalies] --> F
    Q[QC & gap-fill<br/>unit → region → day] --> E[[Thornthwaite–Mather<br/>sequential engine]]
    F[seasonal rain<br/>forecast] --> E
    E --> O[ARM · ALT · ETR<br/>DEF · EXC]
    O --> W{trafficability<br/>rules}
    W --> D[workable days<br/>per farm]
```

```python
from balance import Observation, simulate

rows = [Observation(unit="farm_01", day=d, rain=r, etp=e, cad=100.0) for d, r, e in series]
for b in simulate(rows):          # sorted by (unit, day), ARM starts at CAD per unit
    print(b.day, b.arm, b.deficit, b.excess)
```

`Python` `dataclasses` `pytest` `CLI (CSV in → CSV out)` · **Status:** engine, CLI and tests in the repo · ingestion, forecast and workable-days layer in progress

---

### 🤖 Driven — multi-agent climate intelligence office *(private · WIP)*

A desktop office (isometric voxel 3D) where specialized AI agents run a weather-intelligence workflow — each with a role, a work day and a review gate. No fixed script: agents act on real needs, test before proposing and ask a human for approval.

```mermaid
flowchart LR
    DD[Data Driven<br/>quality · ensembles · sources] --> CD[Code Driven<br/>Python · APIs · ERA5/CHIRPS]
    WD[Weather Driven<br/>dry windows · ENSO] --> ID
    CD --> ID[Insight Driven<br/>bulletins · water balance · BI]
    ID --> DM{Decision Driven<br/>evidence gate}
    DM -- rework --> DD
    DM -- approve? --> H((human))
```

---

### 🏭 Vorion — modular ERP for farm operations

Started as **E-STOK** (Python · Tkinter · SQLite), a desktop tool that replaced paper-based input withdrawals at a sugarcane mill — every withdrawal tied to a work order and blocked above **110 %** of planned quantity. Now migrating to a multi-module web platform; the stock module runs in production.

```mermaid
flowchart LR
    SC[Purchase request] --> RFQ --> PO[Purchase order] --> GR[Goods receipt] --> ST[(Stock)]
    ST --> WD[Withdrawal ≤ 110% of WO] --> WO[Work order]
```

`Node.js` `Express` `React` `Vite` `PostgreSQL (Neon)` · multi-tenant schema planned

---

### 📦 [Controle-Materiais](https://github.com/joaovictorss04/Controle-Materiais)

Desktop materials control: goods inbound, reservations and PDF receipts. `Python` `Tkinter` `SQLite`

---

## 🧰 Stack

| Layer | Tools |
|---|---|
| **Languages** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![DAX](https://img.shields.io/badge/DAX%20·%20M-F2C811?style=flat-square&logo=powerbi&logoColor=black) |
| **Data engineering** | ![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![Azure Synapse](https://img.shields.io/badge/Synapse%20·%20Data%20Lake-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![SSIS](https://img.shields.io/badge/SSIS-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white) |
| **Databases** | ![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) |
| **Web** | ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) |
| **BI** | ![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black) star schema · RLS · advanced Excel |
| **ERP / AgTech** | ![SAP](https://img.shields.io/badge/SAP%20S%2F4HANA%20MM%2FPM-0FAAFF?style=flat-square&logo=sap&logoColor=white) TOTVS · PIMS · SAP Datasphere |
| **Climate & geo** | ![Earth Engine](https://img.shields.io/badge/Earth%20Engine-4285F4?style=flat-square&logo=google&logoColor=white) CHIRPS · NASA POWER · NOAA NMME · ERA5 · GOES-19 |
| **AI** | LLM agents · multi-agent orchestration · prompt engineering · AI-assisted development |

---

## 📐 Engineering rules I don't break

```text
01  State belongs to its unit.      Farm A never inherits farm B's last value.
02  Pipelines don't stop on gaps.   Missing ETP → unit mean → region mean → day mean.
03  Every number reconciles.        Python output is checked against an Excel formula, row by row.
04  Business rules live in code.    110 % of the work order is a constraint, not a suggestion.
05  AI proposes, humans approve.    Agents test before they ask; nothing ships without review.
```

<p align="center"><sub><b>Turning data into decisions.</b> · <a href="https://www.linkedin.com/in/joaovictorslv">LinkedIn</a></sub></p>
