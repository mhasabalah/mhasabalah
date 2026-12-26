<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://www.gitskins.com/api/section/hero?username=mhasabalah&theme=github-dark&style=aura">
    <img src="https://www.gitskins.com/api/section/hero?username=mhasabalah&theme=github-dark&style=aura&mode=light" width="100%" alt="Mohamed Hasabalah, software engineer">
  </picture>
</p>

<h3 align="center">Senior .NET Backend Engineer · System Design · Distributed Systems</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/mohamed-hasabalah/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="https://starterkit-docs.vercel.app/"><img src="https://img.shields.io/badge/StarterKit_docs-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt="StarterKit documentation"></a>
  <a href="https://github.com/mfathy234/dawsha/pulls?q=is%3Apr+author%3Amhasabalah+is%3Amerged"><img src="https://img.shields.io/badge/Open--source_PRs-24292F?style=for-the-badge&logo=github&logoColor=white" alt="My merged open-source pull requests"></a>
</p>

I build enterprise software in C# and .NET, with a focus on clear domain boundaries, reliable messaging and multi-tenant systems. I've been building software since 2020, across ERP, real estate and e-commerce.

## Engineering impact

- **Architecture:** helping a multi-team ERP codebase move toward independently deployable services, with explicit module boundaries.
- **Performance:** cut month-end ERP reports from about 45 minutes to under 10 by rewriting the heaviest Oracle queries.
- **Delivery:** helped move report setup into runtime configuration, so new reports ship the same day instead of waiting for a release.
- **Leadership:** mentored six engineers joining a distributed ERP codebase and helped establish code review standards.

## Featured projects

### [StarterKit](https://github.com/mhasabalah/StarterKit) · Creator

A modular monolith starter for ASP.NET Core 10. Identity, multi-tenancy, billing, notifications and AI agents are separate modules that deploy together.

- **Messages survive a broker outage** through a transactional outbox. [Decision](https://github.com/mhasabalah/StarterKit/blob/master/wiki/Decisions/0004-outbox-and-messaging-transports.md)
- **Tenants stay isolated** with PostgreSQL row-level security as a second layer. [Decision](https://github.com/mhasabalah/StarterKit/blob/master/wiki/Decisions/0005-tenant-isolation-model.md)
- **Module boundaries are enforced** by architecture tests. [Tests](https://github.com/mhasabalah/StarterKit/blob/master/src/Api.Tests/Architecture/ModuleBoundaryTests.cs)

### [Dawsha](https://github.com/mfathy234/dawsha) · Contributor

A TypeScript and Electron desktop app by [@mfathy234](https://github.com/mfathy234) for managing AI coding agent sessions.

- **Home dashboard** for active sessions and work that needs attention. [#71](https://github.com/mfathy234/dawsha/pull/71)
- **Session diffs** that make agent changes reviewable before committing. [#51](https://github.com/mfathy234/dawsha/pull/51) · [#55](https://github.com/mfathy234/dawsha/pull/55) · [#57](https://github.com/mfathy234/dawsha/pull/57)
- **Account switching** with usage shown per account. [#45](https://github.com/mfathy234/dawsha/pull/45) · [#47](https://github.com/mfathy234/dawsha/pull/47)

### More work

- [EshopModularMonolith](https://github.com/mhasabalah/EshopModularMonolith): e-commerce modules connected through integration events
- [ArabicReportQuestPdf](https://github.com/mhasabalah/ArabicReportQuestPdf): right-to-left Arabic invoices in C# with QuestPDF

## Tech I work with

| Area | Tools |
|---|---|
| **Backend** | C#, .NET, ASP.NET Core, EF Core, MassTransit, Hangfire |
| **Data and messaging** | PostgreSQL, SQL Server, Oracle, Redis, RabbitMQ |
| **Cloud and delivery** | Azure, Azure DevOps, GitHub Actions, Docker, Bicep |
| **Observability** | OpenTelemetry, Grafana |
| **Design** | DDD, CQRS, modular architecture, tenant isolation, automated testing |

## Activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://www.gitskins.com/api/section/heatmap?username=mhasabalah&theme=github-dark&style=aura">
    <img src="https://www.gitskins.com/api/section/heatmap?username=mhasabalah&theme=github-dark&style=aura&mode=light" width="100%" alt="Mohamed Hasabalah's GitHub contributions over the last year">
  </picture>
</p>

<p align="center">Want to talk .NET or system design? <a href="https://www.linkedin.com/in/mohamed-hasabalah/">Message me on LinkedIn</a>.</p>
