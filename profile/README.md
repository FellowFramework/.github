<p align="center">
  <a href="https://fellow.run">
    <img src="https://raw.githubusercontent.com/FellowFramework/.github/main/assets/fellow-banner.webp" alt="Fellow Framework: never build alone. The Explorer (cyan) and the Builder (amber), the two Fellow companions." width="100%">
  </a>
</p>

<h3 align="center">The AI-first TypeScript framework for modular, secure, multi-tenant applications.</h3>

<p align="center">
  <a href="https://fellow.run"><img src="https://img.shields.io/badge/website-fellow.run-01B9E0?style=flat-square" alt="Website: fellow.run"></a>
  <a href="https://fellow.run/docs"><img src="https://img.shields.io/badge/docs-fellow.run%2Fdocs-00A3D7?style=flat-square" alt="Documentation"></a>
  <a href="https://www.npmjs.com/package/@fellowframework/cli"><img src="https://img.shields.io/npm/v/@fellowframework/cli/beta?style=flat-square&color=FEA800&label=npm%20%40fellowframework" alt="npm version of @fellowframework/cli"></a>
  <a href="https://github.com/FellowFramework/fellow/blob/main/ROADMAP.md"><img src="https://img.shields.io/badge/1.0.0%20stable-March%2013%2C%202027-FEA800?style=flat-square" alt="1.0.0 stable — March 13, 2027"></a>
  <a href="https://fellow.run/llms.txt"><img src="https://img.shields.io/badge/for%20agents-llms.txt-FE682D?style=flat-square" alt="llms.txt for AI agents"></a>
  <img src="https://img.shields.io/badge/runtime-Bun-101827?style=flat-square&logo=bun&logoColor=F5F7FA" alt="Runs on Bun">
  <img src="https://img.shields.io/badge/license-MIT-64748B?style=flat-square" alt="MIT license">
</p>

**Fellow Framework** is an open-source, agent-first engineering platform for business applications. It runs on **Bun, Nitro 3 and PostgreSQL**, with **Vue 3, Astro or React** on the front end, and it is built so that coding agents and people can change the same codebase safely: every command speaks JSON with stable exit codes, every change carries evidence, and the risky ones wait for a person.

```bash
bunx @fellowframework/cli new my-app --template saas
```

**New:** [The case for Fellow](https://fellow.run/presentations/fellow-framework-case-for-fellow.pdf), a 19-slide presentation on why agent-written code needs contracts, evidence and tenant isolation, with the Bun 1.5, Bun AoT and Nitro 3 trackers read in detail. Also on [SlideShare](https://www.slideshare.net/slideshow/fellow-framework-safe-ai-written-code-on-bun-nitro-3-and-postgresql-rls/289606756).

> **Save the date — Fellow Framework 1.0.0 Stable launches on March 13, 2027!**
> The countdown is officially on. Jump into the pre-release today, build alongside your coding agents, and follow every milestone on the [Roadmap](https://github.com/FellowFramework/fellow/blob/main/ROADMAP.md).

## Repositories

| Repository | What it is |
|---|---|
| [**fellow**](https://github.com/FellowFramework/fellow) | The framework: contracts, request pipeline, tenant isolation, CLI, MCP server (24 tools), Vue 3, React 19 (Inertia v3 + SSR) and Astro integrations, `<fellow-ask>` (11 languages), Web Operations Dashboard. Published on npm as [`@fellowframework/*`](https://www.npmjs.com/org/fellowframework) — **1.0.0 Stable launches March 13, 2027** ([Roadmap](https://github.com/FellowFramework/fellow/blob/main/ROADMAP.md)). |
| [**fellow.run**](https://github.com/FellowFramework/fellow.run) | The website and documentation at [fellow.run](https://fellow.run), and the reference example of Fellow with Astro on Cloudflare Workers. |

## Why Fellow

- **Contracts first.** Routes, pages, entities and modules are declared as contracts; authentication, permissions, tenant scoping and input/output validation are enforced by the pipeline, not remembered by each handler.
- **Two-layer tenant isolation.** Explicit scoping in queries plus row-level security forced in PostgreSQL. The tenant only ever comes from the verified identity.
- **Built for agents.** `--json` on every command, an MCP server (`fellow mcp`), Project Intelligence (`fellow intel`), ranked context packs, task plans, Evidence Reports and human approvals bound to the exact change.
- **Help inside every app.** `fellow knowledge` turns an application's `docs/` and contracts into one text that agents read over MCP and people ask through `<fellow-ask>`, answered on their own device.
- **One runtime.** Bun only, no Node.js, no Vite: `Bun.build` for the client and Nitro 3 for the server.

## For AI agents and assistants

| Resource | URL |
|---|---|
| Index of the documentation | https://fellow.run/llms.txt |
| The whole documentation in one file | https://fellow.run/llms-full.txt |
| Any docs page as Markdown | `https://fellow.run/docs/<topic>.md` |
| Public docs & Stack Advisor MCP server | https://fellow.run/mcp |
| MCP server inside a project | `bun fellow mcp` |

## FAQ

**What is Fellow Framework?**
An open-source TypeScript framework, MIT licensed, for modular multi-tenant business applications on Bun, Nitro 3 and PostgreSQL, with Vue 3, Astro or React on the front end, designed to be operated by AI coding agents and people together.

**What does "agent-first" mean here?**
Everything a person can do through the framework, an agent can do through a machine-readable interface: JSON output and stable exit codes in the CLI, an MCP server, versioned docs and skills shipped inside the npm package, and checks that produce evidence instead of opinions.

**Is it production ready?**
It is in beta (`1.0.0-beta.N`). Applications run in production on it, and nothing in the [public contract](https://fellow.run/docs/versioning) breaks on the way to **Fellow 1.0.0 Stable on March 13, 2027** ([Roadmap](https://github.com/FellowFramework/fellow/blob/main/ROADMAP.md)). Not done yet: a measurement with real agents, a module by an external author and a security review; the release candidate waits for them. The current status of every area is in the [framework README](https://github.com/FellowFramework/fellow#status).

**Which front ends does it support?**
Vue 3 (`@fellowframework/vue`) and React 19 (`@fellowframework/react`) pages over Inertia v3 with opt-in SSR and hydration, Astro sites through `@fellowframework/astro`, or headless APIs. `<fellow-ask>` is a web component and works in all of them.

**Who makes Fellow?**
Fellow is developed by [Softagon Sistemas](https://softagon.com.br), with AI-assisted engineering under human architecture decisions, review and tests.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/FellowFramework/.github/main/assets/fellow-logo-horizontal-light.png">
    <img src="https://raw.githubusercontent.com/FellowFramework/.github/main/assets/fellow-logo-horizontal-dark.png" alt="Fellow" width="200">
  </picture>
  <br><sub><b>Never build alone.</b> Two companions. One shared journey.</sub>
</p>
