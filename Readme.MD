<!-- Header -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=Mayank%20Mishra&fontSize=56&fontColor=ffffff&fontAlignY=36&desc=Head%20of%20Engineering%20%C2%B7%20Systems%20Architect%20%C2%B7%20AI%20Platform%20Builder&descAlignY=58&descSize=18&animation=fadeIn" alt="Mayank Mishra" />
</p>

<p align="center">
  <a href="https://github.com/mayank">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=3200&pause=900&color=36BCF7&center=true&vCenter=true&width=720&lines=Designing+distributed+systems+that+stay+boring+in+production;Shipping+agentic+AI+platforms+for+supply-chain+decisions;Kubernetes+%E2%80%A2+GitOps+%E2%80%A2+NestJS+%E2%80%A2+Next.js+%E2%80%A2+LLM+agents;Building+teams+that+ship+%E2%80%94+12%2B+years+of+code" alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <a href="https://navanta.ai/"><img src="https://img.shields.io/badge/Head%20of%20Engineering-Navanta%20AI-0A66C2?style=for-the-badge&logo=rocket&logoColor=white" /></a>
  <a href="https://www.linkedin.com/in/mayank2103/"><img src="https://img.shields.io/badge/LinkedIn-mayank2103-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:mayank2103@gmail.com"><img src="https://img.shields.io/badge/Email-Say%20hi-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
  <a href="https://mayank.github.io"><img src="https://img.shields.io/badge/Web-mayank.github.io-111111?style=for-the-badge&logo=googlechrome&logoColor=white" /></a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=mayank&label=Profile%20views&color=2c5364&style=flat-square" />
  <img src="https://img.shields.io/github/followers/mayank?label=Followers&style=flat-square&color=203a43" />
  <img src="https://img.shields.io/badge/GitHub%20since-2012-0f2027?style=flat-square&logo=github" />
</p>

---

### `$ whoami`

```typescript
const mayank: Engineer = {
  role:        "Head of Engineering @ Navanta AI",
  focus:       ["Distributed Systems", "Agentic AI Platforms", "Platform Engineering", "Decision Intelligence"],
  architecture:["Event-driven services", "Multi-tenant SaaS", "GitOps delivery", "LLM orchestration & MCP"],
  currently:   "Building AI decision engines for supply-chain & manufacturing at scale",
  leads:       "Engineering teams across backend, frontend, data & infra",
  philosophy:  "Make the right thing the easy thing — then automate it.",
  askMeAbout:  ["System design", "Kubernetes & GitOps", "NestJS at scale", "Shipping LLM agents to prod"],
};
```

---

### 🧭 What I architect

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>🤖 Agentic AI Platforms</h4>
      Multi-agent orchestration on Claude, tool use via <b>MCP</b> servers, evaluation loops, and guardrails — LLMs treated as unreliable dependencies with retries, tracing and fallbacks.
    </td>
    <td width="50%" valign="top">
      <h4>☸️ Platform & GitOps</h4>
      Kubernetes on Azure with <b>Terraform</b>, <b>Helm</b>, <b>Argo CD</b> and <b>Kargo</b> promotion pipelines — one-click environments, policy-as-code, multi-tenant client clusters.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>🧱 Backend Systems</h4>
      <b>NestJS</b> service meshes on PostgreSQL, Redis and BullMQ queues; contract-first APIs, RBAC/auth, idempotent workers and migration-safe schemas.
    </td>
    <td width="50%" valign="top">
      <h4>📊 Data & Decision Intelligence</h4>
      Lakehouse pipelines on <b>Databricks</b>, DuckDB-on-Postgres analytics, Superset, rule & scoring engines that turn raw ERP data into decisions.
    </td>
  </tr>
</table>

### 🏗️ How I think about a system

```mermaid
flowchart LR
    U([Users / Clients]) --> FE[Next.js Portals]
    FE --> GW{{API Gateway · Auth · RBAC}}
    GW --> SVC[NestJS Services]
    SVC --> Q[[BullMQ / Events]]
    Q --> AG[AI Agents · Claude + MCP tools]
    AG --> RE[Rule & Scoring Engine]
    SVC --> DB[(PostgreSQL)]
    RE --> LH[(Lakehouse · Databricks)]
    LH --> AG
    subgraph Platform [Kubernetes · Helm · Argo CD · Kargo · Terraform]
      SVC
      Q
      AG
      RE
    end
    OBS[[OpenTelemetry · SigNoz]] -.observes.-> Platform
```

---

### 🛠️ Tech stack

**Languages & Frameworks**

<p>
  <img src="https://skillicons.dev/icons?i=ts,js,nodejs,nestjs,nextjs,react,vite,tailwind,python,rust,php,java&perline=12" />
</p>

**Data, Cloud & Platform**

<p>
  <img src="https://skillicons.dev/icons?i=postgres,redis,mysql,docker,kubernetes,terraform,azure,githubactions,linux,git&perline=12" />
</p>

**AI & Ops**

<p>
  <img src="https://img.shields.io/badge/Claude-Anthropic-D97757?style=flat-square&logo=anthropic&logoColor=white" />
  <img src="https://img.shields.io/badge/MCP-Model%20Context%20Protocol-000000?style=flat-square" />
  <img src="https://img.shields.io/badge/OpenAI-API-412991?style=flat-square&logo=openai&logoColor=white" />
  <img src="https://img.shields.io/badge/Argo%20CD-GitOps-EF7B4D?style=flat-square&logo=argo&logoColor=white" />
  <img src="https://img.shields.io/badge/Kargo-Promotions-1E88E5?style=flat-square" />
  <img src="https://img.shields.io/badge/Helm-Charts-0F1689?style=flat-square&logo=helm&logoColor=white" />
  <img src="https://img.shields.io/badge/Databricks-Lakehouse-FF3621?style=flat-square&logo=databricks&logoColor=white" />
  <img src="https://img.shields.io/badge/DuckDB-Analytics-FFF000?style=flat-square&logo=duckdb&logoColor=black" />
  <img src="https://img.shields.io/badge/Superset-BI-20A6C9?style=flat-square&logo=apachesuperset&logoColor=white" />
  <img src="https://img.shields.io/badge/BullMQ-Queues-DC382D?style=flat-square&logo=redis&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenTelemetry-Tracing-425CC7?style=flat-square&logo=opentelemetry&logoColor=white" />
  <img src="https://img.shields.io/badge/SigNoz-Observability-F25733?style=flat-square" />
</p>

---

### 📐 Engineering principles I lead with

| | Principle | In practice |
|---|---|---|
| 🧩 | **Boring tech, sharp edges** | Postgres first. Add a new datastore only when the numbers demand it. |
| 🔁 | **Everything is GitOps** | If it isn't in Git, it doesn't exist — infra, config, dashboards and alerts. |
| 🛡️ | **Design for failure** | Timeouts, retries, idempotency and circuit breakers before features. |
| 🔭 | **Observable by default** | Traces, metrics and logs ship with the first PR, not after the first incident. |
| 🤝 | **Writing scales teams** | ADRs, RFCs and runbooks over tribal knowledge. |
| 🤖 | **AI-native delivery** | Agents in the SDLC — from spec to review to deploy — with humans on the decisions. |

---

### 📌 Open-source work

| Project | What it does | |
|---|---|---|
| [**dragoon-server**](https://github.com/mayank/dragoon-server) | NestJS pager-alert server — incoming calls, alert lifecycle, API-first | ![lang](https://img.shields.io/github/languages/top/mayank/dragoon-server?style=flat-square&color=2c5364) ![stars](https://img.shields.io/github/stars/mayank/dragoon-server?style=flat-square&color=203a43) |
| [**gphotos-uploader-cli**](https://github.com/mayank/gphotos-uploader-cli) | Command-line Google Photos uploader | ![lang](https://img.shields.io/github/languages/top/mayank/gphotos-uploader-cli?style=flat-square&color=2c5364) ![stars](https://img.shields.io/github/stars/mayank/gphotos-uploader-cli?style=flat-square&color=203a43) |
| [**antman**](https://github.com/mayank/antman) | Build Docker images faster with dependency-aware layering | ![lang](https://img.shields.io/github/languages/top/mayank/antman?style=flat-square&color=2c5364) ![stars](https://img.shields.io/github/stars/mayank/antman?style=flat-square&color=203a43) |
| [**que-flow**](https://github.com/mayank/que-flow) | Named promise chains with injectable sub-chains | ![lang](https://img.shields.io/github/languages/top/mayank/que-flow?style=flat-square&color=2c5364) ![stars](https://img.shields.io/github/stars/mayank/que-flow?style=flat-square&color=203a43) |
| [**check-that**](https://github.com/mayank/check-that) | Status page service — the only one you need | ![lang](https://img.shields.io/github/languages/top/mayank/check-that?style=flat-square&color=2c5364) ![stars](https://img.shields.io/github/stars/mayank/check-that?style=flat-square&color=203a43) |
| [**Atomos**](https://github.com/mayank/Atomos) | Chain Reaction — multiplayer browser game | ![lang](https://img.shields.io/github/languages/top/mayank/Atomos?style=flat-square&color=2c5364) ![stars](https://img.shields.io/github/stars/mayank/Atomos?style=flat-square&color=203a43) |

---

### 📈 GitHub analytics

<p align="center">
  <img src="https://raw.githubusercontent.com/mayank/mayank/master/profile-summary-card-output/tokyonight/0-profile-details.svg" width="100%" />
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/mayank/mayank/master/profile-summary-card-output/tokyonight/3-stats.svg" height="170" />
  <img src="https://raw.githubusercontent.com/mayank/mayank/master/profile-summary-card-output/tokyonight/2-most-commit-language.svg" height="170" />
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/mayank/mayank/master/profile-summary-card-output/tokyonight/1-repos-per-language.svg" height="170" />
  <img src="https://raw.githubusercontent.com/mayank/mayank/master/profile-summary-card-output/tokyonight/4-productive-time.svg" height="170" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=mayank&theme=tokyonight&hide_border=true&date_format=M%20j%5B%2C%20Y%5D" />
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/mayank/mayank/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/mayank/mayank/output/github-contribution-grid-snake.svg" />
    <img alt="contribution snake" src="https://raw.githubusercontent.com/mayank/mayank/output/github-contribution-grid-snake.svg" />
  </picture>
</p>

---

<p align="center">
  <i>"Architecture is the decisions that are expensive to change — so make fewer of them, and make them reversible."</i>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=110&section=footer" />
</p>
