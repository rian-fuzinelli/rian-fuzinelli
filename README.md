# Rian Fuzinelli

**Backend Software Engineer | Loyalty, Rewards & Marketplace Platforms | REST APIs, SQL Server & Event-Driven Systems | C#/.NET · TypeScript**

São Paulo, Brazil · UTC-3 · [LinkedIn](https://www.linkedin.com/in/rian-fuzinelli) · riancaiofuzinelli12@gmail.com

<p align="left">
    <img src="https://skillicons.dev/icons?i=cs,dotnet,ts,js,html,css,react,nextjs,nodejs,tailwind,vite,vitest" height="32" alt="C#, .NET, TypeScript, JavaScript, HTML, CSS, React, Next.js, Node.js, Tailwind CSS, Vite, Vitest">
    <br>
    <img src="https://skillicons.dev/icons?i=docker,kubernetes,aws,azure,githubactions,git,github,bitbucket,postman,visualstudio,rider,vscode" height="32" alt="Docker, Kubernetes, AWS, Azure, GitHub Actions, Git, GitHub, Bitbucket, Postman, Visual Studio, Rider, VS Code">
    <br>
    <img src="https://skillicons.dev/icons?i=postgres,mysql,mongodb,redis,sqlite,rabbitmq,kafka" height="32" alt="PostgreSQL, MySQL, MongoDB, Redis, SQLite, RabbitMQ, Kafka">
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

Solo-built project. A self-hosted workflow automation tool: you draw a flow on a visual
canvas, publish it as an immutable version, and it runs on a schedule, a folder change, a
webhook or a click. The API saves each execution before queueing it on RabbitMQ, and a
separate .NET 10 Worker walks the graph in topological order, recording the input, output
and logs of every node and streaming progress to a Next.js interface over SignalR.

This is the project about asynchronous execution, where `RelayFox` below is about module
boundaries and security. The Worker acknowledges a message only when the run ends, so an
execution interrupted by a crash is delivered again and continues after the last node that
finished. The cost is documented rather than hidden: the interrupted node runs again, so an
HTTP POST can happen twice. Nodes retry with exponential backoff, credentials are encrypted
at rest, and new node types plug in through a .NET SDK. SQLite keeps the installation free of
a database server, at the price of a single Worker per host.

Reviewing the failure paths exposed real bugs, each now fixed and covered by a test: a saved
execution that was never queued if the caller disconnected, malformed messages that could
hold a slot until the Worker stopped, and a webhook body limit that chunked requests
bypassed. CI runs 126 .NET tests and 17 Playwright tests against the full Docker stack, then
a latency benchmark that fails the build above 2 s: a manual run starts in **19 ms at p95**
over 100 sequential runs.

## RelayFox

**[github.com/rianfuzinelli/RelayFox](https://github.com/rianfuzinelli/RelayFox)**
· MIT · [live page](https://rianfuzinelli.github.io/RelayFox/)

Solo-built project. A self-hostable lab for testing, monitoring and debugging HTTP APIs and
webhooks: public inboxes that capture any request byte for byte, a request studio, a
rule-based mock server, replay against your own machine, and a real-time timeline that links
each event to what it caused. .NET 10 and PostgreSQL on the backend, React 19 and TypeScript
on the frontend.

It is a modular monolith in vertical slices: nine modules, each owning its endpoints, domain
and PostgreSQL schema, talking to each other only through contracts and in-process
integration events. The timeline is built from those events instead of reading other modules'
tables, and a unique index makes duplicate deliveries harmless. The TypeScript client is
generated from the OpenAPI document, and CI fails when the two drift apart. SignalR scales out
through a Redis backplane.

This is the project to read for security decisions. A tool that sends requests on a user's
behalf is an SSRF risk, so checking the URL is not enough: the connection itself resolves DNS,
validates every returned address and connects only to a validated one, which closes the door
to DNS rebinding and unsafe redirects. A later fix stopped credentials from following a
redirect to another origin. Secrets are encrypted at rest and masked in the history. **623
.NET tests** cover it, with integration tests against real PostgreSQL and Redis containers.

## QueryLet

**[github.com/rianfuzinelli/QueryLet](https://github.com/rianfuzinelli/QueryLet)**
· MIT · [use it online](https://rianfuzinelli.github.io/QueryLet/)

Solo-built project. A SQL formatter for seven dialects, including T-SQL, PostgreSQL and
PL/SQL, that runs entirely in the browser: formatting happens in a Web Worker, and the SQL
never leaves your machine. Built with React 19 and TypeScript, with an optional .NET 10 API
for saving and sharing queries.

Where the two projects above are about distributed work and boundaries, this one is about not
trusting a dependency blindly. A formatter that silently changes a string or drops a comment
is worse than none, so every result goes through a lexical scanner that compares input and
output and warns if anything beyond whitespace and keyword case changed. The check itself had
a blind spot: `- -1` could become `--1`, turning code into a comment. The scanner now compares
the kind of each segment, and the case is pinned by a test.

The API keeps four modules in a single PostgreSQL database, so deleting an account removes
queries, collections and share links in one transaction; an architecture test fails the build
if a module reaches past another's contracts. It has 230 tests, 106 of them integration tests
on real PostgreSQL. 9 ADRs record each decision with the alternatives rejected, and the known
limitations are listed in the README.

## SINPROBAU

**[sinprobauru.com.br](https://sinprobauru.com.br/)**
· in production · university extension project

Team project, built through UNISAGRADO. The institutional portal of the teachers' union of
Bauru, Brazil, running on Laravel and MySQL. Teachers follow union news, look up the
collective agreements for five categories, from basic to higher education, apply for
membership through a multi-step form and access a virtual member card. The union publishes
its own content through the portal.

This is the project about real users. Where the three above are mine from the first commit,
this one meant working with a team on software that an organization relies on. I contributed
to its development and production launch in 2025 as a full-stack developer, taking part in
testing, deployment, maintenance and continuous improvement.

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

**Bachelor's degree in Computer Science** · UNISAGRADO · Jan 2025 – Dec 2028 (expected)

- **Undergraduate research (Iniciação Científica)** in software engineering and applied
  technology
- **VI SITEC (Technology Week):** presented work and helped organize the event
- **Extension projects:** software for real organizations in São Paulo state: the SINPROBAU
  portal for the teachers' union of Bauru and the trilingual website of
  [Zetec](https://rianfuzinelli.github.io/ZETEC/), an accounting office

**Technical degree in Systems Development** · ETEC Comendador João Rays · Jul 2023 – Dec 2024

- Web applications and APIs in C#, alongside databases and
  front-end development

**FDevs, back-end track** · UPPER · completed

- Training program in C#, SOLID, MVC and relational databases, with practical challenges

**Selected courses**

- **Azure Data Fundamentals: Explore non-relational data in Azure** — Microsoft Learn, 2026
- **[Docker for .NET Developer](https://udemy-certificate.s3.amazonaws.com/image/UC-6e1c6ca5-2269-40eb-a076-2607c027b42a.jpg)**
  — Udemy, 2025
- **[Generative AI for .NET Developers with Google AI](https://udemy-certificate.s3.amazonaws.com/image/UC-dc5b7636-3ca8-4329-838d-66257284480e.jpg)**
  — Udemy, 2025

## Stack

- **Backend:** C#/.NET, ASP.NET Core, Entity Framework Core, Dapper, SignalR
- **Architecture:** modular monolith, Clean Architecture, Vertical Slice Architecture, DDD,
  event-driven, Outbox
- **Data & messaging:** SQL Server, PostgreSQL, MySQL, MongoDB, Redis, SQLite, RabbitMQ,
  Apache Kafka
- **Testing:** xUnit, Moq, Testcontainers, Vitest, Playwright, Postman
- **Cloud & delivery:** Docker, Kubernetes, AWS, Azure, Azure DevOps, GitHub Actions
- **Frontend:** TypeScript, JavaScript, React, Next.js, Node.js, HTML, CSS, Tailwind CSS, Vite
- **Tooling:** Git, GitHub, Bitbucket, Visual Studio, Rider, VS Code

## AI Tooling & Continuous Learning

Outside my day job, I spend time learning how to work well with AI-assisted engineering
tools, mainly Claude Code, ChatGPT and Codex. The field changes quickly, so I treat it as
something to practice and keep up with, not something to learn once.

What interests me is less the prompt and more what surrounds it: reusable skills, agents with
a clear scope, and instructions specific enough for a model to follow a project's conventions.
The goal is output that is useful, accurate and safe in real development, not an impressive
demo. The tool can write the code; understanding it, testing it and answering for it is still
my job.
