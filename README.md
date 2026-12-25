# Rian Fuzinelli

**Backend Software Engineer | Loyalty, Rewards & Marketplace Platforms | REST APIs, SQL Server & Event-Driven Systems | C#/.NET · TypeScript**

São Paulo, Brazil · UTC-3 · [LinkedIn](https://www.linkedin.com/in/rian-fuzinelli) · riancaiofuzinelli12@gmail.com

<p align="left">
    <img src="https://skillicons.dev/icons?i=cs,dotnet,ts,js,html,css,react,nextjs,tailwind,vite,nodejs" height="32" alt="C#, .NET, TypeScript, JavaScript, HTML, CSS, React, Next.js, Tailwind CSS, Vite, Node.js">
    <br>
    <img src="https://skillicons.dev/icons?i=docker,kubernetes,aws,azure,vercel,githubactions,bash,powershell" height="32" alt="Docker, Kubernetes, AWS, Azure, Vercel, GitHub Actions, Bash, PowerShell">
    <br>
    <img src="https://skillicons.dev/icons?i=git,github,bitbucket,postman,vscode,visualstudio,rider,figma" height="32" alt="Git, GitHub, Bitbucket, Postman, VS Code, Visual Studio, Rider, Figma">
    <br>
    <img src="https://skillicons.dev/icons?i=postgres,mysql,mongodb,redis,sqlite,rabbitmq,kafka" height="32" alt="PostgreSQL, MySQL, MongoDB, Redis, SQLite, RabbitMQ, Kafka">
</p>

Backend engineer with 2+ years in C# and .NET, working on loyalty, rewards and marketplace
platforms at Coaliza, where transactions and balances have to stay consistent. Computer
Science student at UNISAGRADO.

Outside work, I build open-source systems that behave predictably when something fails:
modular monoliths, queues and event-driven flows. Three of them come first below, followed
by a team project running in production.

## Pipely

**[github.com/rianfuzinelli/Pipely](https://github.com/rianfuzinelli/Pipely)**
· MIT · [live playground](https://rianfuzinelli.github.io/Pipely/)

Solo-built project. Self-hosted workflow automation: you draw a flow on a visual canvas, and
it runs on a schedule, a folder change, a webhook or a click. .NET 10, Next.js, RabbitMQ and
SQLite.

Executions are saved, queued on RabbitMQ and run by a separate Worker, which confirms the
message only when the run ends. If the Worker stops, the execution continues after the last
node that finished. A manual run starts in **19 ms at p95**, measured over 100 sequential
runs, against a requirement of under 2 s.

## RelayFox

**[github.com/rianfuzinelli/RelayFox](https://github.com/rianfuzinelli/RelayFox)**
· MIT · [live page](https://rianfuzinelli.github.io/RelayFox/)

Solo-built project. A self-hostable lab for testing and debugging HTTP APIs and webhooks:
capture inboxes, a mock server, replay and a real-time timeline. .NET 10, PostgreSQL,
SignalR and React 19.

A modular monolith in vertical slices, where each module owns its PostgreSQL schema and talks
to the others only through contracts and integration events. Secrets are encrypted at rest,
and outbound requests go through a guarded client that reduces SSRF exposure.

## QueryLet

**[github.com/rianfuzinelli/QueryLet](https://github.com/rianfuzinelli/QueryLet)**
· MIT · [use it online](https://rianfuzinelli.github.io/QueryLet/)

Solo-built project. A SQL formatter for seven dialects that runs entirely in the browser, so
your SQL never leaves your machine. React 19 and TypeScript, with an optional .NET 10 API.

After every format, a lexical scanner compares input and output and warns if anything other
than whitespace and keyword case changed. 9 ADRs explain the design.

## SINPROBAU

**[sinprobauru.com.br](https://sinprobauru.com.br/)**
· in production · university extension project

Team project, built through UNISAGRADO. The portal of the teachers' union of Bauru, Brazil,
with news, collective agreements, membership and a virtual member card, on Laravel and MySQL.
I contributed to its development and production launch in 2025 as a full-stack developer.

## Also public

- **[Subscribely](https://github.com/rianfuzinelli/Subscribely)** — multi-tenant subscription
  billing in .NET 10: one PostgreSQL database per customer, a transactional outbox,
  idempotent charges and 300+ .NET tests.
- **[RefitKeycloak](https://github.com/rianfuzinelli/RefitKeycloak)** — a .NET 10 API that
  validates Keycloak tokens, tested against a real Keycloak in a container.
- **[Draftlet](https://github.com/rianfuzinelli/Draftlet)** — a local-first Markdown editor
  that runs in the browser. [Try it](https://rianfuzinelli.github.io/Draftlet/).
- **[e-commerce-platform](https://github.com/rianfuzinelli/e-commerce-platform)** — a product
  catalog API in .NET 10, the first module of a platform in progress.
- **[ZETEC](https://github.com/rianfuzinelli/ZETEC)** — the website of an accounting office in
  three languages. [See it live](https://rianfuzinelli.github.io/ZETEC/).

## Production Context

**Coaliza** · .NET Software Developer · Dec 2024 – Present

- Cut product catalog response time from about **30 to 10 seconds** by eliminating N+1 queries
  and improving SQL Server indexes and sorting in Dapper queries
- Build and maintain REST APIs in C# and ASP.NET Core for loyalty, rewards and marketplace
  platforms
- Implement and evolve loyalty and rewards rules, keeping transactions and system flows
  consistent
- Model data and optimize SQL Server queries for integrity, performance and reliability
- Support applications on AWS, Docker and microservices, and deliver through Azure DevOps
  and CI/CD pipelines

**UNISAGRADO** · Full-Stack Software Developer · Feb 2025 – Nov 2025

- Helped launch **2 web applications** in production: the SINPROBAU portal and the website of
  Zetec Serviços Contábeis
- Improved API response performance by about **30%** and frontend component reuse by about
  **20%**

**LL Tecnologia Solar** · IT Intern · Jul 2024 – Oct 2024

- Handled customer requests, quotes and administrative routines

## Education & Community

- **Bachelor's degree in Computer Science**, UNISAGRADO — Jan 2025 – Dec 2028 (expected)
- **Technical degree in Systems Development**, ETEC Comendador João Rays — Jul 2023 – Dec 2024
- University research, volunteer extension projects and VI SITEC (Technology Week)

## Stack

- **Primary:** C#/.NET, ASP.NET Core, Entity Framework Core, Dapper
- **Frontend:** React, Next.js, TypeScript, JavaScript, Node.js, HTML, CSS, Tailwind CSS
- **APIs:** REST, OpenAPI/Swagger, SignalR, webhooks
- **Architecture:** Clean Architecture, modular monolith, Vertical Slice Architecture, DDD,
  event-driven, Outbox, ADR
- **Data & messaging:** SQL Server, PostgreSQL, MySQL, MongoDB, Redis, SQLite, RabbitMQ,
  Apache Kafka
- **Testing:** xUnit, Moq, Testcontainers, Vitest, Playwright, Postman, Hoppscotch
- **Infra:** Docker, Kubernetes, AWS, Azure, Azure DevOps, GitHub Actions, CI/CD, Vercel
- **Practices:** SOLID, Clean Code, Design Patterns, Scrum
- **Tooling:** Git, GitHub, Bitbucket, Visual Studio, Rider, VS Code, Bash, PowerShell, Figma

## What I Think About

The happy path of a backend is rarely the hard part. The interesting question is what
happens when the process stops halfway, the message arrives twice or the payment gateway
does not answer. That's what I work on in my projects, and what loyalty platforms demand:
points are only worth something if the numbers are right.
