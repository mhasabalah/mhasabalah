<p><picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/hero-dark-narrow.svg">
  <source media="(max-width: 600px)" srcset="assets/hero-light-narrow.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" width="100%" alt="Mohamed Hasabalah, software engineer, .NET and distributed systems. A module and its outbox commit in one transaction, a broker delivers at least once, and an idempotent consumer applies the message once.">
</picture></p>

I'm a software engineer at an enterprise ERP company, splitting a multi-team ERP monolith into independently deployable modules. In open source, I created **StarterKit** and contribute features to **Dawsha**.

[LinkedIn](https://www.linkedin.com/in/mohamed-hasabalah/) · [StarterKit docs](https://starterkit-docs.vercel.app/) · [My Dawsha pull requests](https://github.com/mfathy234/dawsha/pulls?q=is%3Apr+author%3Amhasabalah+is%3Amerged)

<p><picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/proof-dark-narrow.svg">
  <source media="(max-width: 600px)" srcset="assets/proof-light-narrow.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/proof-dark.svg">
  <img src="assets/proof-light.svg" width="100%" alt="11 modules, 36 written architecture decisions and 24 test projects in StarterKit. 6 pull requests merged in Dawsha.">
</picture></p>

## Featured work

<p><a href="https://github.com/mhasabalah/StarterKit"><picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/starterkit-dark-narrow.svg">
  <source media="(max-width: 600px)" srcset="assets/starterkit-light-narrow.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/starterkit-dark.svg">
  <img src="assets/starterkit-light.svg" width="100%" alt="StarterKit, creator. A modular monolith starter for ASP.NET Core 10.">
</picture></a></p>

Identity, multi-tenancy, billing, notifications and a transactional outbox, already in place. Good places to start reading:

| Look at | What it shows |
|---|---|
| [Architecture decisions](https://github.com/mhasabalah/StarterKit/tree/master/wiki/Decisions) | Why the system is built this way, one decision at a time |
| [Architecture tests](https://github.com/mhasabalah/StarterKit/tree/master/src/Api.Tests/Architecture) | Architecture rules checked by tests, not only by review |
| [Tenancy module](https://github.com/mhasabalah/StarterKit/tree/master/src/Modules/Tenancy) | Row-level security, with shared or dedicated databases |
| [Identity module](https://github.com/mhasabalah/StarterKit/tree/master/src/Modules/Identity) | Passkeys, 2FA, OIDC and SAML single sign-on, SCIM |

<p><a href="https://github.com/mfathy234/dawsha"><picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/dawsha-dark-narrow.svg">
  <source media="(max-width: 600px)" srcset="assets/dawsha-light-narrow.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/dawsha-dark.svg">
  <img src="assets/dawsha-light.svg" width="100%" alt="Dawsha, contributor. One desktop window for all your AI coding agents.">
</picture></a></p>

An open-source TypeScript and Electron app by [@mfathy234](https://github.com/mfathy234). What I contributed:

| Feature | Pull requests |
|---|---|
| Home, a customizable dashboard | [#71](https://github.com/mfathy234/dawsha/pull/71) |
| "In this chat", showing what a session used and changed | [#51](https://github.com/mfathy234/dawsha/pull/51), [#55](https://github.com/mfathy234/dawsha/pull/55), [#57](https://github.com/mfathy234/dawsha/pull/57) |
| Claude account switching, with limits for every account | [#45](https://github.com/mfathy234/dawsha/pull/45), [#47](https://github.com/mfathy234/dawsha/pull/47) |

**More code:** [EshopModularMonolith](https://github.com/mhasabalah/EshopModularMonolith), an e-commerce backend split into modules, and [ArabicReportQuestPdf](https://github.com/mhasabalah/ArabicReportQuestPdf), right-to-left Arabic invoices in C#.

## Tools I reach for

- **Build:** C#, .NET 10, ASP.NET Core, EF Core, Blazor, TypeScript
- **Connect:** RabbitMQ, MassTransit, Azure Service Bus, gRPC
- **Store:** PostgreSQL, SQL Server, Oracle, MongoDB, Redis
- **Run:** Azure, Docker, Bicep, GitHub Actions, OpenTelemetry, Grafana
