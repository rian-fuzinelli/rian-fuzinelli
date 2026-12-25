# Rian Fuzinelli

**Backend Software Engineer | Loyalty, Rewards & Marketplace Platforms | REST APIs, SQL Server & Event-Driven Systems | C#/.NET · TypeScript**

São Paulo, Brazil · UTC-3 · [LinkedIn](https://www.linkedin.com/in/rian-fuzinelli) · riancaiofuzinelli12@gmail.com

<p align="left">
    <img src="https://skillicons.dev/icons?i=cs,dotnet,ts,react,postgres,redis,rabbitmq,kafka,docker,aws,azure,githubactions" height="32" alt="C#, .NET, TypeScript, React, PostgreSQL, Redis, RabbitMQ, Kafka, Docker, AWS, Azure, GitHub Actions">
</p>

Building .NET backends for platforms where transactions and balances have to add up:
loyalty, rewards and marketplace systems at Coaliza, from business rules and REST APIs to
SQL Server performance. There, I cut the response time of a product catalog from about
**25 to 7 seconds** and automated the export of records to PDF, replacing manual work. At
UNISAGRADO, I helped launch two web applications in production, with API responses about
**30%** faster and about **20%** more frontend component reuse. On loyalty platforms,
consistency, data integrity and predictable behavior come before clever code: a wrong points
balance is a broken promise to a customer, not a cosmetic bug.

Coaliza's platform is multi-tenant and runs on AWS and Docker, so every change has to be safe
for more than one client at a time. Outside work, I go deeper into
the problems I find most interesting — modular monoliths, event-driven flows and systems
that recover from failure — through open-source projects, built the way I'd want them in
production: design decisions written down, performance claims backed by measurements, and
known limitations documented instead of hidden. The first three projects below are my own,
in the order I'd suggest reading them; the fourth is a team project running in production.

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

- Cut product catalog response time from about **25 to 7 seconds** by eliminating N+1 queries
  and improving SQL Server indexes and sorting in Dapper queries
- Automated the export of records to PDF, replacing documents that were put together by hand
  and saving time in the process
- Build and maintain REST APIs in C# and ASP.NET Core for loyalty, rewards and marketplace
  platforms
- Implement and evolve loyalty and rewards rules, keeping transactions and system flows
  consistent
- Model data and optimize SQL Server queries for integrity, performance and reliability
- Support a multi-tenant platform on AWS and Docker, and deliver through Azure DevOps
  and CI/CD pipelines

**UNISAGRADO** · Full-Stack Software Developer · Feb 2025 – Nov 2025

- Helped launch **2 web applications** in production: the SINPROBAU portal and the website of
  Zetec Serviços Contábeis
- Improved API response performance by about **30%** and frontend component reuse by about
  **20%**

## Education & Community

- **Bachelor's degree in Computer Science**, UNISAGRADO — Jan 2025 – Dec 2028 (expected)
- **Technical degree in Systems Development**, ETEC Comendador João Rays — Jul 2023 – Dec 2024
- University research, volunteer extension projects and VI SITEC (Technology Week)

## Stack

- **Backend:** C#/.NET, ASP.NET Core, Entity Framework Core, Dapper, SignalR
- **Architecture:** modular monolith, Clean Architecture, Vertical Slice Architecture, DDD,
  event-driven, Outbox
- **Data & messaging:** SQL Server, PostgreSQL, MongoDB, Redis, RabbitMQ, Apache Kafka
- **Testing:** xUnit, Moq, Testcontainers, Playwright
- **Cloud & delivery:** Docker, Kubernetes, AWS, Azure, Azure DevOps, GitHub Actions
- **Frontend:** TypeScript, React, Next.js

## What I Think About

The happy path of a backend is rarely the hard part. The interesting question is what
happens when the process stops halfway, the message arrives twice or the payment gateway
does not answer. That's what I work on in my projects, and what loyalty platforms demand:
points are only worth something if the numbers are right.
