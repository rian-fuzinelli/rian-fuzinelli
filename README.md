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

2+ years building corporate systems in C# and .NET. Today I work on loyalty, rewards and
marketplace platforms at Coaliza: REST APIs, business rules and SQL Server, where transactions and
balances have to stay consistent. In 2025 I also helped ship two web applications to
production as a full-stack developer at UNISAGRADO, where I am also studying for a
Bachelor's degree in Computer Science.

Outside work, I build open-source projects in the direction I want to keep growing into:
modular monoliths, event-driven flows and systems that behave predictably when something
fails. Design decisions, tests and known limitations stay in each repository. The four
projects below are the ones I'd read first, in this order.

## Subscribely

**[github.com/rianfuzinelli/Subscribely](https://github.com/rianfuzinelli/Subscribely)**
· MIT

Solo-built project. A multi-tenant subscription and billing system for SaaS: free trials,
automatic renewals, prorated plan changes, usage limits, and failed-payment retries after
1, 3 and 7 days before access is suspended. It is a modular monolith in .NET 10 with a
Next.js portal, and architecture tests fail the build when a module reaches into another.

This is the project about consistency. Each customer has its own PostgreSQL database, so a
query that forgets a filter cannot return another customer's product data. Invoices and
the events that charge them are committed together through a transactional outbox, every
consumer is idempotent, and charges carry an idempotency key, so a retry after a crash or
timeout does not charge twice. Quotas are counted in Redis with an atomic script.

**300+ .NET tests** cover it. The integration tests run against real PostgreSQL, Redis and
Mailpit containers and move the clock through whole scenarios: trial → invoice → failed
payment → suspension → reactivation. The payment gateway is simulated.

## Pipely

**[github.com/rianfuzinelli/Pipely](https://github.com/rianfuzinelli/Pipely)**
· MIT · [live playground](https://rianfuzinelli.github.io/Pipely/)

Solo-built project. A self-hosted workflow automation tool: you draw a flow on a visual
canvas, and it runs on a schedule, a folder change, a webhook or a click, with live
progress and full execution history. Built with .NET 10, Next.js, RabbitMQ and SQLite.

This is the project about asynchronous execution. The API saves each execution and queues
it on RabbitMQ; a separate Worker walks the graph in topological order and confirms the
message only when the run ends. If the Worker stops, the execution is delivered again and
continues after the last node that finished. Nodes retry with exponential backoff,
credentials are encrypted, and new node types can be added as .NET plugins.

The requirement was a manual run starting in under 2 s at p95. Measured over 100
sequential runs: **19 ms at p95**, and 23 ms with each service capped at 1 CPU and 512 MB.

## RelayFox

**[github.com/rianfuzinelli/RelayFox](https://github.com/rianfuzinelli/RelayFox)**
· MIT · [live page](https://rianfuzinelli.github.io/RelayFox/)

Solo-built project. A self-hostable lab for testing, monitoring and debugging HTTP APIs and
webhooks: capture inboxes, a request studio, a mock server, replay against your own machine
and a real-time timeline that links each event to what it caused. .NET 10 on the backend,
React 19 and TypeScript on the frontend.

This is the project about module boundaries and security. It is a modular monolith in
vertical slices, where each module owns its endpoints, domain and PostgreSQL schema, and
talks to the others only through contracts and integration events. Updates reach the
browser over SignalR, with a Redis backplane for multiple instances. Secrets are encrypted
at rest and masked in the history, and outbound requests go through a guarded client with
timeouts, size limits and a network allowlist to reduce SSRF exposure.

## QueryLet

**[github.com/rianfuzinelli/QueryLet](https://github.com/rianfuzinelli/QueryLet)**
· MIT · [use it online](https://rianfuzinelli.github.io/QueryLet/)

Solo-built project. A SQL formatter for seven dialects, including T-SQL, PostgreSQL and
PL/SQL, that runs entirely in the browser: the SQL you format never leaves your machine.
Built with React 19 and TypeScript, with an optional .NET 10 API for saving and sharing.

The part worth reading is the safety check. After every format, a lexical scanner compares
input and output and warns if anything other than whitespace and keyword case changed.
9 ADRs explain the design, and the known limitations are listed in the README.

## Also public

- **[RefitKeycloak](https://github.com/rianfuzinelli/RefitKeycloak)** — a .NET 10 API that
  validates Keycloak tokens and calls an external API through Refit, returning 502 or 504
  when that dependency fails; tested against a real Keycloak in a container.
- **[Draftlet](https://github.com/rianfuzinelli/Draftlet)** — a local-first Markdown editor
  with live preview, autosave and Markdown/HTML export, with no account or backend.
  [Try it](https://rianfuzinelli.github.io/Draftlet/).
- **[e-commerce-platform](https://github.com/rianfuzinelli/e-commerce-platform)** — a product
  catalog API with .NET 10 minimal APIs, EF Core and PostgreSQL; the first module of a
  platform in progress.
- **[ZETEC](https://github.com/rianfuzinelli/ZETEC)** — the website of an accounting office
  in three languages, built as a university extension project.
  [See it live](https://rianfuzinelli.github.io/ZETEC/).

## Production Context

**Coaliza** · .NET Software Developer · Dec 2024 – Present · Campinas, Brazil

- Build and maintain REST APIs in C# and ASP.NET Core
- Implement and evolve business rules for loyalty and rewards engines, keeping transactions
  and system flows consistent
- Contribute to the backend of marketplace platforms
- Model data, write queries and optimize operations in SQL Server, with a focus on
  integrity, performance and reliability
- Support applications running on AWS, Docker and microservices
- Work across the full development cycle with Azure DevOps, CI/CD pipelines, Git/Bitbucket
  and API validation in Postman

**UNISAGRADO** · Full-Stack Software Developer · Feb 2025 – Nov 2025 · Bauru, Brazil

- Contributed to the development and production launch of **2 web applications**: the
  institutional portal of SINPROBAU and the website of Zetec Serviços Contábeis
- Increased frontend component reuse by about **20%** with reusable React components and
  standardized interface elements
- Improved API response performance by about **30%** by applying RESTful conventions and
  optimizing request and response structures
- Took part in testing, deployment, maintenance and continuous improvement

**LL Tecnologia Solar** · IT Intern · Jul 2024 – Oct 2024 · Igaraçu do Tietê, Brazil

- Handled first contact with customers, prepared quotes and supported negotiations
- Supported administrative and operational routines, aligning needs and deadlines between
  customers and internal teams

## Education & Community

- **Bachelor's degree in Computer Science**, UNISAGRADO — Jan 2025 – Dec 2028 (expected)
- **Technical degree in Systems Development**, ETEC Comendador João Rays — Jul 2023 – Dec 2024
- University research projects in software engineering and applied technology
- Volunteer extension projects, building software for real organizations
- VI SITEC (Technology Week): technical talks and workshops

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
does not answer.

That's the problem my projects work on from different directions: `Subscribely` on never
charging twice, `Pipely` on resuming a run after a crash, and `RelayFox` on seeing what
really happened between two systems.

Loyalty platforms are where I meet this at work, because points and rewards are only worth
something if the numbers are right. The specialty I'm building is the backend underneath.
