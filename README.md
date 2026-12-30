# Hi, I'm Nimat 👋

**Senior DevOps Engineer at Allegheny County | Full Stack, Cloud & AI Tooling**

I build and run production web services end to end: React and Next.js front ends, Python and Node.js backends, and the cloud infrastructure under them. 12+ years in, I'm now focused on Kubernetes platforms and tooling for AI coding agents.

📍 Pittsburgh, PA · 🎓 AWS Certified AI Practitioner · 🌐 [nimat.dev](https://nimat.dev)

---

## 🔭 What I'm working on

| Project | What it is | Built with |
| --- | --- | --- |
| [**FocusGuard**](https://github.com/nimatrazmjo/focus-gaurd) ([App Store](https://apps.apple.com/us/app/focusguard-block-apps/id6842749385)) | iOS app that blocks distracting apps and websites, on demand or on a schedule | Swift, SwiftUI, Screen Time API |
| [**agent-skills-kit**](https://github.com/nimatrazmjo/agent-skills-kit) ([guide](https://nimat.dev/resources/guides/agent-skills-kit)) | One set of skills, rules and subagents for Claude Code, Copilot, Codex and Antigravity | Python, pytest, GitHub Actions |
| [**harness-bootstrap**](https://github.com/nimatrazmjo/harness-bootstrap) ([guide](https://nimat.dev/resources/guides/harness-bootstrap)) | Build harness for coding agents: state kept in the repo, an independent check per feature, and git hooks that block bad commits | Markdown, Python, Shell |
| [**ephemeral-environments**](https://github.com/nimat-dev/ephemeral-environments) | Per-branch preview environments on AKS that scale to zero and wake on request | Kubernetes, Helm, KEDA, Flux, OpenTofu, Azure |
| [**argus**](https://github.com/nimatrazmjo/argus) | Self-hosted Kubernetes observability reference platform with alerting, anomaly detection and alert correlation | OpenTelemetry, ClickHouse, SigNoz, Helm, Terraform |
| [**ShellMind**](https://github.com/nimat-dev/ShellMind) | Drive Claude Code on your own machine from your phone | TypeScript, React Native, Expo, WebSockets |
| [**DiagramHQ**](https://github.com/nimatrazmjo/DiagramHQ) | Model-first C4 architecture diagram editor (in progress) | Next.js, React Flow, NestJS, Prisma |
| [**ai-clinical-scribe**](https://github.com/nimatrazmjo/ai-clinical-scribe) | Take-home project: streams a structured SOAP note from a visit transcript | NestJS, React, Claude API, PostgreSQL, AWS ECS |

---

## 👀 A closer look

<table>
  <tr>
    <td align="center"><img src="assets/focusguard-lock.jpg" height="380" alt="FocusGuard home screen with blocking locked on until a set time"></td>
    <td align="center"><img src="assets/focusguard-sites.jpg" height="380" alt="FocusGuard list of blocked apps and websites"></td>
    <td align="center"><img src="assets/diagramhq.jpg" width="480" alt="DiagramHQ canvas showing the services of an online shop and the calls between them"></td>
  </tr>
  <tr>
    <td align="center" colspan="2"><b>FocusGuard</b>: lock blocking on until a time you choose</td>
    <td align="center"><b>DiagramHQ</b>: container view of a microservices shop</td>
  </tr>
</table>

**How ephemeral-environments wakes a sleeping preview:** idle branches run zero pods. The first request is held while KEDA starts one.

```mermaid
flowchart LR
    B[Browser] --> I[Ingress]
    I --> K[KEDA HTTP interceptor]
    K -->|pod running| A[Preview app]
    K -->|zero pods| H[Hold request]
    H -->|scale 0 to 1| A
```

---

## 💼 Career highlights

- **Korn Ferry:** built a FastAPI pipeline that feeds third-party job-competency data to both the product and an ML model, and sped up the main page with caching and query work
- **Draft Nation:** led a live sports platform that polls several score feeds at once and pushes updates over WebSockets
- **EliteBrains:** built a coding-assessment platform that runs and scores candidate code automatically
- **NETLINKS:** led a job portal's move from a PHP monolith to microservices, and built an education portal serving 1M+ users

---

## 🛠️ Tech stack

**Languages:** `TypeScript` `Python` `Swift` `Bash` `SQL`

**Frontend & mobile:** `React` `Next.js` `Angular` `React Native` `SwiftUI`

**Backend:** `Node.js` `NestJS` `Express` `FastAPI` `Django`

**Data:** `PostgreSQL` `MongoDB` `MySQL` `SQL Server`

**Cloud & DevOps:** `AWS` `Azure` `Kubernetes` `Docker` `Helm` `Terraform / OpenTofu` `Flux` `OpenTelemetry` `GitHub Actions`

**AI engineering:** `Claude API` `Tool use` `MCP` `Agent skills & subagents` `Evals`

---

## ✍️ Writing

- [Automating Real Projects with Ansible and Docker](https://nimatrazmjo.substack.com/p/automating-real-projects-with-ansible)
- [Introducing Bun 1.0: A Game-Changing Toolkit for JavaScript and TypeScript Developers](https://medium.com/swlh/introducing-bun-1-0-a-game-changing-toolkit-for-javascript-and-typescript-developers-19776aeb9c8)
- [Git config with Multiple Email Addresses](https://nimatrazmjo.medium.com/git-config-with-multiple-email-addresses-c83886dfbb87)

---

## 📚 Guides and learning resources

Step-by-step guides with screenshots and one example you can follow along:

- [Set up a build harness for your coding agent](https://nimat.dev/resources/guides/harness-bootstrap)
- [Give your coding agent skills and guardrails](https://nimat.dev/resources/guides/agent-skills-kit)

Courses, books, docs and repos that helped me learn, with a note on why: [nimat.dev/resources](https://nimat.dev/resources) · [GitHub repo](https://github.com/nimatrazmjo/learning-resources)

---

## 🌱 Currently learning

- The Grafana observability stack: Prometheus, Loki and Tempo
- LLM foundations: tokenizers, structured outputs and evaluation

---

## 📫 Connect

[Website](https://nimat.dev) · [LinkedIn](https://linkedin.com/in/nimatrazmjo) · [Newsletter](https://nimatrazmjo.substack.com) · [Medium](https://medium.com/@nimatrazmjo) · [Email](mailto:nimatullah.razmjo@gmail.com)
