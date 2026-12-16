<h1 align="center">Hi, I'm Pedro Ribeiro 👋</h1>

<p align="center">
  <b>Final-year CS student at ISEP · Backend Engineer · Industrial IoT enthusiast</b><br/>
  Clean Architecture · Domain-Driven Design · PostgreSQL · NestJS · C#/.NET<br/>
  📍 Porto, Portugal
</p>

<p align="center">
  <a href="mailto:pedroribeiro4702@gmail.com"><img src="https://img.shields.io/badge/Email-pedroribeiro4702@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>
  <a href="https://linkedin.com/in/pedroribeiro47"><img src="https://img.shields.io/badge/LinkedIn-pedroribeiro47-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="https://github.com/1241244-PedroRibeiro"><img src="https://img.shields.io/badge/GitHub-1241244--PedroRibeiro-181717?style=for-the-badge&logo=github&logoColor=white" /></a>
</p>

---

### 👨‍💻 About me

- 🎓 Final-year **B.Sc. in Computer Science / Informatics Engineering** at **ISEP** (Porto).
- 🔧 I build backend systems for industrial problems using **Clean Architecture, DDD, PostgreSQL and automated testing**.
- 🏭 Building an integrated industrial ecosystem with **FlowGuard**, **OEE-Sentinel** and **FlowGuard-OEE-Bridge**.
- ⚡ Interested in real-time telemetry, industrial analytics, event-driven integration and resilient backend services.
- 🌐 **Cisco-certified network technician** — comfortable with IPv4/IPv6, subnetting and industrial networking.
- 🎶 Co-founder and clarinetist at **PIMBAND** when I'm not writing code.
- 🤖 I use AI to accelerate engineering work, with documented requirements, domain validation, tests and human review.

---

### 🚀 Featured Projects

#### 🏭 Industrial Intelligence Ecosystem

Three complementary applications covering real-time monitoring, production analytics and reliable system integration.

<p align="center">
  <img src="https://img.shields.io/badge/FlowGuard-Real--Time_Telemetry-E0234E?style=for-the-badge" />
  <img src="https://img.shields.io/badge/OEE--Sentinel-Production_Analytics-512BD4?style=for-the-badge" />
  <img src="https://img.shields.io/badge/OEE_Bridge-System_Integration-0A66C2?style=for-the-badge" />
</p>

<table>
<tr>
<td width="50%" valign="top">

#### [FlowGuard](https://github.com/1241244-PedroRibeiro/flow-guard-engine)

*Industrial IoT telemetry & anomaly detection*

A real-time backend for industrial conveyor monitoring. Processes sensor readings, maintains statistical sliding windows and detects mechanical anomalies.

**Key features**

- Moving median and IQR-based spike filtering
- Efficient window statistics and restart recovery
- Transactional anomaly alerts and webhook outbox
- HMAC-SHA256 signed event delivery
- Optimistic concurrency and PostgreSQL row locking
- Prometheus metrics and REST API validation

`NestJS` `TypeScript` `PostgreSQL` `Jest` `Bruno`

</td>
<td width="50%" valign="top">

#### [OEE-Sentinel](https://github.com/1241244-PedroRibeiro/oee-sentinel)

*Industrial OEE & production analytics*

An industrial analytics engine that transforms production logs into actionable Overall Equipment Effectiveness metrics.

**Key features**

- Streaming CSV ingestion and automated folder processing
- Availability, Performance and Quality calculation
- Immutable historical shift configuration
- Downtime analysis and weekly Pareto dashboards
- PDF reporting and authenticated REST endpoints
- JWT, role-based access and Prometheus metrics

`C#/.NET 10` `Blazor Server` `PostgreSQL` `EF Core` `xUnit`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

#### [FlowGuard-OEE-Bridge](https://github.com/1241244-PedroRibeiro/flowguard-oee-bridge)

*Industrial event integration & correlation service*

A dedicated integration service connecting FlowGuard's real-time anomaly alerts with OEE-Sentinel's production shifts. It provides durable event ingestion, authenticated API communication and traceable temporal correlation.

**Key features**

- HMAC-SHA256 webhook verification and event deduplication
- PostgreSQL-backed inbox with atomic worker leases
- Automatic line-to-machine mapping and shift correlation
- Bounded retries, failure recovery and manual replay
- Authenticated operational API and Prometheus metrics
- OpenAPI contracts, Bruno workflows and container deployment

`Node.js` `TypeScript` `Express` `PostgreSQL` `Docker` `Bruno`

**Validation** · 16 unit/HTTP tests · 2 PostgreSQL integration tests · 8 Bruno requests passed locally. OEE integration tests use a local HTTP stub.

</td>
</tr>
</table>

#### How the ecosystem fits together

```mermaid
flowchart LR
    S["Industrial sensors"] --> F["FlowGuard"]
    L["Production logs"] --> O["OEE-Sentinel"]
    F -->|"Signed anomaly events"| B["FlowGuard-OEE-Bridge"]
    B -->|"Authenticated shift reads"| O
    B --> C["Correlated alerts and shift snapshots"]
    F --> R["Operational monitoring"]
    O --> D["OEE dashboards and reports"]
    C --> R
    C --> D
```

FlowGuard detects operational anomalies. OEE-Sentinel measures production effectiveness. The Bridge links alerts to the corresponding production shifts, preserving evidence for investigation.

A temporal correlation supports root-cause analysis while leaving production facts and causal conclusions to the responsible systems and engineers.

---

#### 🍕 [LaPrizza](https://github.com/1241244-PedroRibeiro)

*Enterprise restaurant backend*

Clean/Onion backend for restaurant order management developed in ISEP's LAPR5 / ARQSI context. Features NestJS modules, repository abstractions, bidirectional data mappers, JWT/RBAC, Joi validation and a normalized PostgreSQL schema.

`NestJS` `TypeScript` `PostgreSQL` `PlantUML`

---

#### 🧩 Other things I've built

- **[Logistics On Rails](https://github.com/Departamento-de-Engenharia-Informatica/sem3-pi-25-26-g094-repo)** — Java, C/RISC-V and PL/SQL railway platform. Spatial indexing, graph algorithms and IoT safety modules.
- **[Facial Reconstruction](https://github.com/1241244-PedroRibeiro/1stsemester_project)** — Eigenfaces in Java, eigendecomposition, covariance optimization and reconstruction error analysis.
- **[PIMBAND Budget Engine](https://github.com/1241244-PedroRibeiro/orcamentador-pimband)** — Automated PDF contract generation with TypeScript, REST APIs and DGEG fuel-price integration.
- **[GMEA](https://github.com/1241244-PedroRibeiro/gmea.github.io)** — Institutional web portal for a music academy.

---

### 🛠 Tech stack

**Languages**  
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=dotnet&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![RISC-V](https://img.shields.io/badge/RISC--V-283272?style=flat-square)

**Backend & frameworks**  
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Blazor](https://img.shields.io/badge/Blazor_Server-512BD4?style=flat-square&logo=blazor&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)

**Databases & persistence**  
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle_DBMS-F80000?style=flat-square&logo=oracle&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![EF Core](https://img.shields.io/badge/EF_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white)

**Testing, DevOps & observability**  
![Jest](https://img.shields.io/badge/Jest-C21325?style=flat-square&logo=jest&logoColor=white)
![xUnit](https://img.shields.io/badge/xUnit-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Supertest](https://img.shields.io/badge/Supertest-388E3C?style=flat-square)
![Bruno](https://img.shields.io/badge/Bruno_API_Client-FF6B35?style=flat-square)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![PlantUML](https://img.shields.io/badge/PlantUML-2B579A?style=flat-square)
![OpenAPI](https://img.shields.io/badge/OpenAPI-6BA539?style=flat-square&logo=openapiinitiative&logoColor=white)

**Architecture & engineering**  
`Clean / Onion Architecture` · `Domain-Driven Design` · `Ports & Adapters` · `REST APIs` · `CQRS Read Models` · `Transactional Outbox` · `Durable Inbox` · `JWT / RBAC` · `HMAC-SHA256` · `Event Correlation` · `Human-in-the-loop AI`

---

### 🧭 Engineering principles

- **Domain first** — model business invariants explicitly.
- **Contract first** — define requirements, diagrams and API schemas before implementation.
- **Test driven** — cover domain behavior, HTTP boundaries and persistence.
- **Resilient integrations** — design for retries, duplicates and process failures.
- **Operational visibility** — expose health checks, metrics and recovery procedures.
- **Maintainable delivery** — use focused Conventional Commits and architecture decision records.

---

## 📊 GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=1241244-PedroRibeiro&show_icons=true&theme=tokyonight&hide_border=true&v=3" height="170"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=1241244-PedroRibeiro&layout=compact&theme=tokyonight&hide_border=true&v=3" height="170"/>
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=1241244-PedroRibeiro&theme=tokyonight&hide_border=true" />
</p>

---

### 📫 Get in touch

- 📧 **Email** — [pedroribeiro4702@gmail.com](mailto:pedroribeiro4702@gmail.com)
- 💼 **LinkedIn** — [linkedin.com/in/pedroribeiro47](https://linkedin.com/in/pedroribeiro47)
- 🐙 **GitHub** — [github.com/1241244-PedroRibeiro](https://github.com/1241244-PedroRibeiro)
- 📍 **Location** — Porto, Portugal
- 💼 **Open to** — Junior Backend Engineering, Industrial IoT and Distributed Systems opportunities

---

<p align="center">
  <i>“The math is the product. Everything else is a delivery mechanism.”</i>
</p>
