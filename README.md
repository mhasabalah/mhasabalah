<p><picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/hero-dark-narrow.svg">
  <source media="(max-width: 600px)" srcset="assets/hero-light-narrow.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" width="100%" alt="Mohamed Hasabalah, software engineer, .NET and distributed systems. A module and its outbox commit in one transaction, a broker delivers at least once, and an idempotent consumer applies the message once.">
</picture></p>

<p>
<a href="https://www.linkedin.com/in/mohamed-hasabalah/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-linkedin-dark.svg"><img src="assets/btn-linkedin-light.svg" height="40" alt="Connect on LinkedIn"></picture></a>
<a href="https://starterkit-docs.vercel.app/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-docs-dark.svg"><img src="assets/btn-docs-light.svg" height="40" alt="StarterKit docs"></picture></a>
<a href="https://github.com/mfathy234/dawsha/pulls?q=is%3Apr+author%3Amhasabalah+is%3Amerged"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-prs-dark.svg"><img src="assets/btn-prs-light.svg" height="40" alt="My merged Dawsha pull requests"></picture></a>
</p>

## Who am I?

I'm a software engineer with 5+ years of building ERP, real-estate and e-commerce platforms. I work at an enterprise ERP company, splitting a multi-team monolith into modules that deploy on their own.

- **What I care about:** clear boundaries, messages that survive failure, and tests that prove a change is safe
- **A result I'm proud of:** cutting month-end ERP reports from about 45 minutes to under 10 by rewriting the heaviest Oracle queries
- **In open source:** I created **StarterKit** and contribute features to **Dawsha**
- **Where I started:** a computer engineering degree, building adders and multipliers in VHDL

<p><picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/proof-dark-narrow.svg">
  <source media="(max-width: 600px)" srcset="assets/proof-light-narrow.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/proof-dark.svg">
  <img src="assets/proof-light.svg" width="100%" alt="11 modules, 35 written architecture decisions and 24 test projects in StarterKit. 6 pull requests merged in Dawsha.">
</picture></p>

## Tech I use

<p><picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/tech-dark-narrow.svg">
  <source media="(max-width: 600px)" srcset="assets/tech-light-narrow.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/tech-dark.svg">
  <img src="assets/tech-light.svg" width="100%" alt="Build: C#, .NET 10, Blazor, TypeScript, Vue.js. Store: PostgreSQL, SQL Server, Oracle, MongoDB, Redis. Run: RabbitMQ, Azure, Docker, GitHub Actions, Grafana.">
</picture></p>

Plus ASP.NET Core, EF Core, MassTransit, Azure Service Bus, Hangfire, gRPC, Bicep and OpenTelemetry.

## Best projects

<p><a href="https://github.com/mhasabalah/StarterKit"><picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/starterkit-dark-narrow.svg">
  <source media="(max-width: 600px)" srcset="assets/starterkit-light-narrow.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/starterkit-dark.svg">
  <img src="assets/starterkit-light.svg" width="100%" alt="StarterKit, creator. A modular monolith starter for ASP.NET Core 10.">
</picture></a></p>

Identity, multi-tenancy, billing, notifications and AI agents, built as separate modules that deploy together. [Read the docs](https://starterkit-docs.vercel.app/) or [browse the code](https://github.com/mhasabalah/StarterKit).

### When things go wrong

Features are the easy part. These are the questions I design for, and each answer links to the decision or test behind it.

| What if... | StarterKit's answer |
|---|---|
| **the message broker is down?** | The message is already saved with the change, and a sweep delivers it later. [Decision 4](https://github.com/mhasabalah/StarterKit/blob/master/wiki/Decisions/0004-outbox-and-messaging-transports.md) |
| **a query forgets its tenant filter?** | PostgreSQL row-level security is the second layer. [Decision 5](https://github.com/mhasabalah/StarterKit/blob/master/wiki/Decisions/0005-tenant-isolation-model.md) |
| **the malware scanner stops responding?** | Uploads are refused and nothing is stored, but the API stays up. [Decision 15](https://github.com/mhasabalah/StarterKit/blob/master/wiki/Decisions/0015-malware-scanning-clamd-fail-closed.md) |
| **a currency has no cents, or three decimals?** | Money is rounded by ISO 4217 rules in the domain. [Decision 17](https://github.com/mhasabalah/StarterKit/blob/master/wiki/Decisions/0017-money-precision-and-per-currency-rounding.md) |
| **an AI agent wants to do something sensitive?** | A person approves that exact action, and the approval works once. [Decision 27](https://github.com/mhasabalah/StarterKit/blob/master/wiki/Decisions/0027-agent-approvals-triggers-and-policies.md) |
| **a module reaches into another module?** | The architecture tests fail. [Boundary tests](https://github.com/mhasabalah/StarterKit/blob/master/src/Api.Tests/Architecture/ModuleBoundaryTests.cs) |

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

## Other projects

<p>
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/more-batecom-dark.svg"><img src="assets/more-batecom-light.svg" width="400" alt="BateCom, private code. A real-estate marketplace with listings and subscription billing, on .NET 9."></picture>
<a href="https://github.com/mhasabalah/StarterKit/tree/master/tools/claude/starterkit-plugin"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/more-plugin-dark.svg"><img src="assets/more-plugin-light.svg" width="400" alt="StarterKit plugin for Claude Code. 13 skills that teach an AI agent to follow the architecture."></picture></a>
<a href="https://github.com/mhasabalah/StarterKit/blob/master/wiki/Getting-Started/Templates.md"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/more-templates-dark.svg"><img src="assets/more-templates-light.svg" width="400" alt="StarterKit templates for dotnet new. Start a new system, then add modules without touching the host."></picture></a>
<a href="https://github.com/mhasabalah/EshopModularMonolith"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/more-eshop-dark.svg"><img src="assets/more-eshop-light.svg" width="400" alt="EshopModularMonolith. E-commerce modules that stay in sync through integration events."></picture></a>
<a href="https://github.com/mhasabalah/ArabicReportQuestPdf"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/more-invoice-dark.svg"><img src="assets/more-invoice-light.svg" width="400" alt="ArabicReportQuestPdf. Right-to-left Arabic invoices, written in C# with QuestPDF."></picture></a>
<a href="https://github.com/mhasabalah/VHDL-scr"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/more-vhdl-dark.svg"><img src="assets/more-vhdl-light.svg" width="400" alt="Digital arithmetic in VHDL. Adders, multipliers and a divider, each with its own test bench."></picture></a>
</p>

## Contact me

<p><a href="https://www.linkedin.com/in/mohamed-hasabalah/"><picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/contact-dark-narrow.svg">
  <source media="(max-width: 600px)" srcset="assets/contact-light-narrow.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/contact-dark.svg">
  <img src="assets/contact-light.svg" width="100%" alt="Let's talk backend. Message me on LinkedIn.">
</picture></a></p>
