<p><picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/hero-dark-narrow.svg">
  <source media="(max-width: 600px)" srcset="assets/hero-light-narrow.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" width="100%" alt="Mohamed Hasabalah, backend software engineer, .NET. I turn monoliths into modules.">
</picture></p>

<p>
<a href="https://www.linkedin.com/in/mohamed-hasabalah/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-linkedin-dark.svg"><img src="assets/btn-linkedin-light.svg" height="40" alt="Connect on LinkedIn"></picture></a>
<a href="https://starterkit-docs.vercel.app/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-docs-dark.svg"><img src="assets/btn-docs-light.svg" height="40" alt="StarterKit docs"></picture></a>
<a href="https://github.com/mfathy234/dawsha/pulls?q=is%3Apr+author%3Amhasabalah+is%3Amerged"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-prs-dark.svg"><img src="assets/btn-prs-light.svg" height="40" alt="My merged Dawsha pull requests"></picture></a>
</p>

# Senior .NET Backend Engineer

**System design · Distributed systems · Reliable software delivery**

I've been building software since 2020, primarily in C# and .NET, across enterprise ERP, real estate and e-commerce. My focus is turning complex business requirements into maintainable systems with explicit domain boundaries, reliable messaging and testable behavior.

## Engineering impact

- **Architecture:** help evolve a multi-team ERP codebase toward independently deployable services, with clear module ownership and integration contracts.
- **Performance:** reduced month-end ERP report execution from roughly 45 minutes to under 10 by rewriting the most expensive Oracle queries.
- **Delivery:** helped introduce configurable reporting so new reports could be delivered the same day rather than waiting for a release.
- **Engineering quality:** mentor engineers and contribute to architecture decisions, code review standards and maintainability across a shared codebase.

<p><picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/proof-dark-narrow.svg">
  <source media="(max-width: 600px)" srcset="assets/proof-light-narrow.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/proof-dark.svg">
  <img src="assets/proof-light.svg" width="100%" alt="11 modules, 35 written architecture decisions and 24 test projects in StarterKit. 6 pull requests merged in Dawsha.">
</picture></p>

## Selected open-source work

### StarterKit · Creator

<p><a href="https://github.com/mhasabalah/StarterKit"><picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/starterkit-dark-narrow.svg">
  <source media="(max-width: 600px)" srcset="assets/starterkit-light-narrow.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/starterkit-dark.svg">
  <img src="assets/starterkit-light.svg" width="100%" alt="StarterKit, creator. A modular monolith starter for ASP.NET Core 10.">
</picture></a></p>

A reference architecture and reusable ASP.NET Core starter for modular SaaS systems. Identity, multi-tenancy, billing, notifications and AI agents have explicit boundaries within one deployable application.

[Documentation](https://starterkit-docs.vercel.app/) · [Source code](https://github.com/mhasabalah/StarterKit) · [Architecture decisions](https://github.com/mhasabalah/StarterKit/blob/master/wiki/Decisions/README.md)

#### When things go wrong

I design for failure cases, not just the happy path. Each example links to an architecture decision or test.

| What if... | StarterKit's answer |
|---|---|
| **the message broker is down?** | The event is saved in the same transaction as the business change. The relay retries, and idempotent consumers handle at-least-once delivery. [Outbox decision](https://github.com/mhasabalah/StarterKit/blob/master/wiki/Decisions/0004-outbox-and-messaging-transports.md) |
| **a query forgets its tenant filter?** | PostgreSQL row-level security adds a second boundary for tenant-scoped tables. [Isolation decision](https://github.com/mhasabalah/StarterKit/blob/master/wiki/Decisions/0005-tenant-isolation-model.md) |
| **a module reaches into another module?** | Architecture tests reject prohibited implementation dependencies between modules. [Boundary tests](https://github.com/mhasabalah/StarterKit/blob/master/src/Api.Tests/Architecture/ModuleBoundaryTests.cs) |
| **an AI agent wants to do something sensitive?** | Sensitive actions require payload-bound human approval; permissions are rechecked and approval is consumed once. [Approval decision](https://github.com/mhasabalah/StarterKit/blob/master/wiki/Decisions/0027-agent-approvals-triggers-and-policies.md) |
| **a customer pays in a currency with three decimals?** | Billing preserves decimal precision and applies currency-specific rounding in the domain. [Money decision](https://github.com/mhasabalah/StarterKit/blob/master/wiki/Decisions/0017-money-precision-and-per-currency-rounding.md) |

#### Developer experience

<p>
<a href="https://github.com/mhasabalah/StarterKit/tree/master/tools/claude/starterkit-plugin"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/more-plugin-dark.svg"><img src="assets/more-plugin-light.svg" width="400" alt="StarterKit plugin for Claude Code. 13 skills that teach an AI agent to follow the architecture."></picture></a>
<a href="https://github.com/mhasabalah/StarterKit/blob/master/wiki/Getting-Started/Templates.md"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/more-templates-dark.svg"><img src="assets/more-templates-light.svg" width="400" alt="StarterKit templates for dotnet new. Start a new system, then add modules without touching the host."></picture></a>
</p>

### Dawsha · Contributor

<p><a href="https://github.com/mfathy234/dawsha"><picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/dawsha-dark-narrow.svg">
  <source media="(max-width: 600px)" srcset="assets/dawsha-light-narrow.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/dawsha-dark.svg">
  <img src="assets/dawsha-light.svg" width="100%" alt="Dawsha, contributor. One desktop window for all your AI coding agents.">
</picture></a></p>

An open-source TypeScript and Electron desktop app by [@mfathy234](https://github.com/mfathy234) for managing AI coding agent sessions. My contributions focus on session visibility, reviewability and account workflows.

| Contribution | Merged pull requests |
|---|---|
| Customizable Home dashboard that brings active sessions into one view | [#71](https://github.com/mfathy234/dawsha/pull/71) |
| Read-only session diffs and change tracking so developers can review agent-generated changes before committing | [#51](https://github.com/mfathy234/dawsha/pull/51), [#55](https://github.com/mfathy234/dawsha/pull/55), [#57](https://github.com/mfathy234/dawsha/pull/57) |
| Claude account switching and per-account usage visibility | [#45](https://github.com/mfathy234/dawsha/pull/45), [#47](https://github.com/mfathy234/dawsha/pull/47) |

## Other selected projects

<p>
<a href="https://github.com/mhasabalah/EshopModularMonolith"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/more-eshop-dark.svg"><img src="assets/more-eshop-light.svg" width="400" alt="EshopModularMonolith. E-commerce modules that stay in sync through integration events."></picture></a>
<a href="https://github.com/mhasabalah/ArabicReportQuestPdf"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/more-invoice-dark.svg"><img src="assets/more-invoice-light.svg" width="400" alt="ArabicReportQuestPdf. Right-to-left Arabic invoices, written in C# with QuestPDF."></picture></a>
</p>

## Technology & architecture

<p><picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/tech-dark-narrow.svg">
  <source media="(max-width: 600px)" srcset="assets/tech-light-narrow.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/tech-dark.svg">
  <img src="assets/tech-light.svg" width="100%" alt="Build: C#, .NET 10, Blazor, TypeScript, Vue.js. Store: PostgreSQL, SQL Server, Oracle, MongoDB, Redis. Run: RabbitMQ, Azure, Docker, GitHub Actions, Grafana.">
</picture></p>

**Architectural focus:** DDD, modular and distributed systems, event-driven integration, tenant isolation, automated testing and observability.

**Backend & delivery:** ASP.NET Core, EF Core, MassTransit, Hangfire, Azure DevOps, Bicep and OpenTelemetry.

## Connect

<p><a href="https://www.linkedin.com/in/mohamed-hasabalah/"><picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/contact-dark-narrow.svg">
  <source media="(max-width: 600px)" srcset="assets/contact-light-narrow.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/contact-dark.svg">
  <img src="assets/contact-light.svg" width="100%" alt="Let's talk backend. Message me on LinkedIn.">
</picture></a></p>
