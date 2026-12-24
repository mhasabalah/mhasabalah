# Mohamed Hasabalah

**Senior .NET Backend Engineer** · System design · Distributed systems

I build enterprise software in C# and .NET, with a focus on domain boundaries, reliable messaging, multi-tenant systems and engineering practices that make change safer. I've been building software since 2020, across ERP, real estate and e-commerce.

[LinkedIn](https://www.linkedin.com/in/mohamed-hasabalah/) · [StarterKit](https://github.com/mhasabalah/StarterKit) · [My open-source contributions](https://github.com/mfathy234/dawsha/pulls?q=is%3Apr+author%3Amhasabalah+is%3Amerged)

<p><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" width="720" alt="Modular architecture: a monolith separates into modules.">
</picture></p>

## Engineering impact

- **Architecture:** help evolve a multi-team ERP codebase toward independently deployable services, with explicit module boundaries and integration contracts.
- **Performance:** reduced month-end ERP report execution from roughly 45 minutes to under 10 by rewriting expensive Oracle queries.
- **Delivery:** helped move report setup into runtime configuration, reducing delivery of new reports from a release cycle to the same day.
- **Leadership:** mentored six engineers joining a distributed ERP codebase and helped establish code review standards.

## Start here

### StarterKit · Creator

A reference architecture and reusable ASP.NET Core starter for modular SaaS systems. It separates identity, tenancy, billing, notifications and AI agents into modules within one deployable application.

**Explore the system:** [Architecture map](https://github.com/mhasabalah/StarterKit/blob/master/wiki/Architecture/System-Design.md) · [Decision records](https://github.com/mhasabalah/StarterKit/blob/master/wiki/Decisions/README.md) · [Architecture tests](https://github.com/mhasabalah/StarterKit/tree/master/src/Api.Tests/Architecture) · [CI status](https://github.com/mhasabalah/StarterKit/actions)

**Try the template** with the required .NET SDK installed, from a parent directory:

```bash
git clone https://github.com/mhasabalah/StarterKit.git
dotnet new install ./StarterKit
dotnet new starterkit -n StarterDemo -o StarterDemo --multitenancy shared
```

See [template documentation](https://github.com/mhasabalah/StarterKit/blob/master/wiki/Getting-Started/Templates.md) and the [configuration and verification guide](https://github.com/mhasabalah/StarterKit/blob/master/wiki/Getting-Started/New-Project.md) for prerequisites and next steps. Check CI before building or deploying.

[Documentation site](https://mhasabalah.github.io/StarterKit/) · [Claude Code plugin](https://github.com/mhasabalah/StarterKit/tree/master/tools/claude/starterkit-plugin)

<p><a href="https://github.com/mhasabalah/StarterKit"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/starterkit-dark.svg">
  <img src="assets/starterkit-light.svg" width="720" alt="StarterKit modular monolith architecture.">
</picture></a></p>

### When things go wrong

These are the failure cases I design for. Each links to the decision or test behind it.

- **The broker is down.** Persist the integration event with the business change; relay retries and idempotent consumers handle at-least-once delivery. [Outbox decision](https://github.com/mhasabalah/StarterKit/blob/master/wiki/Decisions/0004-outbox-and-messaging-transports.md)
- **A query misses its tenant filter.** PostgreSQL row-level security adds a second boundary for tenant-scoped tables. [Isolation decision](https://github.com/mhasabalah/StarterKit/blob/master/wiki/Decisions/0005-tenant-isolation-model.md)
- **A module crosses an implementation boundary.** Architecture tests reject prohibited dependencies. [Boundary tests](https://github.com/mhasabalah/StarterKit/blob/master/src/Api.Tests/Architecture/ModuleBoundaryTests.cs)
- **An AI agent proposes a sensitive action.** Bind human approval to the exact payload, recheck permissions and consume approval once. [Approval decision](https://github.com/mhasabalah/StarterKit/blob/master/wiki/Decisions/0027-agent-approvals-triggers-and-policies.md)
- **A currency has three decimal places.** Preserve decimal precision in storage and apply currency-specific rounding in the domain. [Money decision](https://github.com/mhasabalah/StarterKit/blob/master/wiki/Decisions/0017-money-precision-and-per-currency-rounding.md)

## Dawsha · Open-source contributor

A TypeScript and Electron desktop application by [@mfathy234](https://github.com/mfathy234) for managing AI coding agent sessions. I contribute to session visibility, human review and account workflows.

- **Home dashboard:** surface active sessions and work that needs attention. [PR #71](https://github.com/mfathy234/dawsha/pull/71)
- **Session diffs:** track agent-generated changes and make them reviewable before committing. [#51](https://github.com/mfathy234/dawsha/pull/51) · [#55](https://github.com/mfathy234/dawsha/pull/55) · [#57](https://github.com/mfathy234/dawsha/pull/57)
- **Account workflows:** Claude account switching and per-account usage visibility. [#45](https://github.com/mfathy234/dawsha/pull/45) · [#47](https://github.com/mfathy234/dawsha/pull/47)

<p><a href="https://github.com/mfathy234/dawsha"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/dawsha-dark.svg">
  <img src="assets/dawsha-light.svg" width="720" alt="Dawsha desktop application for AI coding agents.">
</picture></a></p>

## Other selected work

- [EshopModularMonolith](https://github.com/mhasabalah/EshopModularMonolith) — e-commerce modules connected through integration events.
- [ArabicReportQuestPdf](https://github.com/mhasabalah/ArabicReportQuestPdf) — right-to-left Arabic invoice generation using QuestPDF and C#.

## Technology & architecture

- **Backend:** C#, .NET, ASP.NET Core, EF Core, MassTransit, Hangfire
- **Data & messaging:** PostgreSQL, SQL Server, Oracle, Redis, RabbitMQ
- **Delivery & reliability:** Azure, Azure DevOps, GitHub Actions, Docker, Bicep, OpenTelemetry, Grafana
- **Design:** DDD, CQRS, modular architecture, distributed systems, tenant isolation, automated testing

## Connect

[LinkedIn](https://www.linkedin.com/in/mohamed-hasabalah/) · [GitHub projects](https://github.com/mhasabalah?tab=repositories)
