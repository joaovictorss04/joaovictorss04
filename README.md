<img src="assets/header.svg" width="100%" alt="Codex Hydrologicus — João Victor da Silva, data & AI engineer for agtech">

<p align="center">
  <a href="https://github.com/joaovictorss04/PARSEC"><img src="https://img.shields.io/badge/opus%20magnum-PARSEC-6B8E5A?style=flat-square&labelColor=3B2A1A" alt="opus magnum: PARSEC"></a>
  <img src="https://img.shields.io/badge/domain-agtech%20%C2%B7%20climate%20%C2%B7%20ERP-8B5A2B?style=flat-square&labelColor=3B2A1A" alt="domain">
  <img src="https://img.shields.io/badge/workflow-AI--first%20%C2%B7%20human--in--the--loop-A67C2E?style=flat-square&labelColor=3B2A1A" alt="workflow">
  <img src="https://img.shields.io/badge/based%20in-S%C3%A3o%20Paulo%2C%20BR%20(UTC--3)-7A6A55?style=flat-square&labelColor=3B2A1A" alt="location">
</p>

<p align="center"><img src="assets/divider.svg" width="60%" alt=""></p>

## Praefatio &nbsp;<sub><i>— whoami</i></sub>

```yaml
whoami:
  name: João Victor da Silva
  role: Planning & Climate Intelligence · Data / Software Engineer
  domain: 6 years in Brazil's sugar-energy sector — inputs, field ops, work orders, fleet, weather
  builds: water-balance engines · climate data pipelines · ERP modules · multi-agent systems
  thesis: the hard part is rarely the model — it's getting scattered operational data
             into a shape that systems and people can trust
  workflow: AI writes fast; I own the business rules, the tests and the decisions
```

<p align="center"><img src="assets/divider.svg" width="60%" alt=""></p>

## Liber I · Opera &nbsp;<sub><i>— featured engineering</i></sub>

### Folio I &nbsp;·&nbsp; [PARSEC](https://github.com/joaovictorss04/PARSEC) — water-balance engine for field operations

> ***Quaestio.*** *Can machines enter this farm tomorrow without compacting the soil?* PARSEC answers that per unit, from rain, evapotranspiration and soil water capacity.

Sequential daily water balance (**Thornthwaite–Mather, 1955**), computed strictly in `(unit, day)` order — state never leaks between farms:

```math
NEG\_AC_t = NEG\_AC_{t-1} + (P_t - ETP_t) \quad\text{when } P_t < ETP_t
```

```math
ARM_t = CAD \cdot e^{\,NEG\_AC_t / CAD} \qquad ETR_t = P_t + |ALT_t| \qquad DEF_t = ETP_t - ETR_t
```

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Palatino Linotype, Book Antiqua, Palatino, Georgia, serif','primaryColor':'#F1E3C2','primaryTextColor':'#3B2A1A','primaryBorderColor':'#6B4F2E','secondaryColor':'#EADBB8','tertiaryColor':'#EADBB8','lineColor':'#A0784A','edgeLabelBackground':'#EADBB8'}}}%%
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
for b in simulate(rows): # sorted by (unit, day), ARM starts at CAD per unit
    print(b.day, b.arm, b.deficit, b.excess)
```

`Python` `dataclasses` `pytest` `CLI (CSV in → CSV out)` · **Status:** engine, CLI and tests in the repo · ingestion, forecast and workable-days layer in progress

### Folio II &nbsp;·&nbsp; Driven — multi-agent climate intelligence office &nbsp;<sub><i>(private · WIP)</i></sub>

A desktop office (isometric voxel 3D) where specialized AI agents run a weather-intelligence workflow — each with a role, a work day and a review gate. No fixed script: agents act on real needs, test before proposing and ask a human for approval.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Palatino Linotype, Book Antiqua, Palatino, Georgia, serif','primaryColor':'#F1E3C2','primaryTextColor':'#3B2A1A','primaryBorderColor':'#6B4F2E','secondaryColor':'#EADBB8','tertiaryColor':'#EADBB8','lineColor':'#A0784A','edgeLabelBackground':'#EADBB8'}}}%%
flowchart LR
    DD[Data Driven<br/>quality · ensembles · sources] --> CD[Code Driven<br/>Python · APIs · ERA5/CHIRPS]
    WD[Weather Driven<br/>dry windows · ENSO] --> ID
    CD --> ID[Insight Driven<br/>bulletins · water balance · BI]
    ID --> DM{Decision Driven<br/>evidence gate}
    DM -- rework --> DD
    DM -- approve? --> H((human))
```

### Folio III &nbsp;·&nbsp; Vorion — modular ERP for farm operations

Started as **E-STOK** (Python · Tkinter · SQLite), a desktop tool that replaced paper-based input withdrawals at a sugarcane mill — every withdrawal tied to a work order and blocked above **110 %** of planned quantity. Now migrating to a multi-module web platform; the stock module runs in production.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Palatino Linotype, Book Antiqua, Palatino, Georgia, serif','primaryColor':'#F1E3C2','primaryTextColor':'#3B2A1A','primaryBorderColor':'#6B4F2E','secondaryColor':'#EADBB8','tertiaryColor':'#EADBB8','lineColor':'#A0784A','edgeLabelBackground':'#EADBB8'}}}%%
flowchart LR
    SC[Purchase request] --> RFQ --> PO[Purchase order] --> GR[Goods receipt] --> ST[(Stock)]
    ST --> WD[Withdrawal ≤ 110% of WO] --> WO[Work order]
```

`Node.js` `Express` `React` `Vite` `PostgreSQL (Neon)` · multi-tenant schema planned

### Folio IV &nbsp;·&nbsp; [Controle-Materiais](https://github.com/joaovictorss04/Controle-Materiais)

Desktop materials control: goods inbound, reservations and PDF receipts. `Python` `Tkinter` `SQLite`

<p align="center"><img src="assets/divider.svg" width="60%" alt=""></p>

## Liber II · Instrumenta &nbsp;<sub><i>— stack</i></sub>

| Ars | Instrumenta |
|---|---|
| **Languages** | ![Python](https://img.shields.io/badge/Python-4A3424?style=flat-square&logo=python&logoColor=E8D5A9) ![SQL](https://img.shields.io/badge/SQL-4A3424?style=flat-square&logo=postgresql&logoColor=E8D5A9) ![JavaScript](https://img.shields.io/badge/JavaScript-4A3424?style=flat-square&logo=javascript&logoColor=E8D5A9) ![Java](https://img.shields.io/badge/Java-4A3424?style=flat-square&logo=openjdk&logoColor=E8D5A9) ![DAX](https://img.shields.io/badge/DAX%20·%20M-4A3424?style=flat-square&logo=powerbi&logoColor=E8D5A9) |
| **Data engineering** | ![PySpark](https://img.shields.io/badge/PySpark-5C4033?style=flat-square&logo=apachespark&logoColor=E8D5A9) ![pandas](https://img.shields.io/badge/pandas-5C4033?style=flat-square&logo=pandas&logoColor=E8D5A9) ![Azure Synapse](https://img.shields.io/badge/Synapse%20·%20Data%20Lake-5C4033?style=flat-square&logo=microsoftazure&logoColor=E8D5A9) ![SSIS](https://img.shields.io/badge/SSIS-5C4033?style=flat-square&logo=microsoftsqlserver&logoColor=E8D5A9) |
| **Databases** | ![SQL Server](https://img.shields.io/badge/SQL%20Server-4A3424?style=flat-square&logo=microsoftsqlserver&logoColor=E8D5A9) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4A3424?style=flat-square&logo=postgresql&logoColor=E8D5A9) ![SQLite](https://img.shields.io/badge/SQLite-4A3424?style=flat-square&logo=sqlite&logoColor=E8D5A9) |
| **Web** | ![React](https://img.shields.io/badge/React-5C4033?style=flat-square&logo=react&logoColor=E8D5A9) ![Node.js](https://img.shields.io/badge/Node.js-5C4033?style=flat-square&logo=nodedotjs&logoColor=E8D5A9) ![Vite](https://img.shields.io/badge/Vite-5C4033?style=flat-square&logo=vite&logoColor=E8D5A9) ![Git](https://img.shields.io/badge/Git-5C4033?style=flat-square&logo=git&logoColor=E8D5A9) |
| **BI** | ![Power BI](https://img.shields.io/badge/Power%20BI-4A3424?style=flat-square&logo=powerbi&logoColor=E8D5A9) star schema · RLS · advanced Excel |
| **ERP / AgTech** | ![SAP](https://img.shields.io/badge/SAP%20S%2F4HANA%20MM%2FPM-5C4033?style=flat-square&logo=sap&logoColor=E8D5A9) TOTVS · PIMS · SAP Datasphere |
| **Climate & geo** | ![Earth Engine](https://img.shields.io/badge/Earth%20Engine-4A3424?style=flat-square&logo=google&logoColor=E8D5A9) CHIRPS · NASA POWER · NOAA NMME · ERA5 · GOES-19 |
| **AI** | LLM agents · multi-agent orchestration · prompt engineering · AI-assisted development |

<p align="center"><img src="assets/divider.svg" width="60%" alt=""></p>

## Liber III · Regulae &nbsp;<sub><i>— engineering rules I don't break</i></sub>

```text
I.   SVVM CVIQVE              State belongs to its unit. Farm A never inherits farm B's last value.
II.  NVLLA DIES SINE DATIS    Pipelines don't stop on gaps. Missing ETP → unit mean → region mean → day mean.
III. RATIO REDDENDA           Every number reconciles. Python output is checked against an Excel formula, row by row.
IV.  LEX IN CODICE            Business rules live in code. 110 % of the work order is a constraint, not a suggestion.
V.   MACHINA PROPONIT,        AI proposes, humans approve. Agents test before they ask;
     HOMO DISPONIT            nothing ships without review.
```

<p align="center"><img src="assets/divider.svg" width="60%" alt=""></p>

<p align="center"><img src="assets/seal.svg" width="110" alt="Ex datis ad consilia"></p>

<p align="center"><sub><i>Ex datis ad consilia</i> — <b>Turning data into decisions.</b> · <a href="https://www.linkedin.com/in/joaovictorslv">LinkedIn</a></sub></p>

<p align="center"><sub><i>Finis.</i></sub></p>
