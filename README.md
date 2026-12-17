<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/profile-card-dark.svg" />
    <img src="./assets/profile-card-light.svg" alt="Ionut Airinei — Senior Full-Stack Engineer, Laravel & Vue" width="840" />
  </picture>
</p>

### What I Work On

| Project | Architecture & Stack | Scope |
| :--- | :--- | :--- |
| **[Deviz Rapid](https://devizrapid.ro)** | SaaS for Romanian tradespeople, built solo · `Laravel`, `Vue`, `PostgreSQL`, `Stripe Billing`, `Docker` on Hetzner | Quotes → e-signature → e-Factura invoicing · Claude vision turns handwritten job sheets into structured quotes · **900+ users**, live since Mar 2026 |
| **[Beakn](https://beakn.ai)** | AI content automation for GEO · `Laravel 11`, `PostgreSQL`, `Redis` (Horizon, Reverb), `Next.js 14`, `TypeScript` | Gets businesses cited by ChatGPT, Perplexity and Google AI Overviews · 7-step article workflow, pluggable CMS adapters, visibility tracking across 4 AI engines · beta |

**In my day job** (US real-estate platform, 17 Laravel + Vue repos, 2021 – now) I've built:

- **Redis concurrency layer** for Laravel queues: imports fan out into hundreds of parallel jobs across Horizon workers with no central coordinator, tracked through Redis sets, atomic progress counters and uniqueness locks, with 429-aware requeueing.
- **Partner APIs** for contact import and workspace provisioning.
- **SSO integrations** with OIDC and partner-initiated JWT (JWKS verification, account linking, auto-provisioning).
- **Address standardization** from input to DB, with geocoding, provider fallback and caching.
- **Two-way CRM integration** that syncs closed loans and homeowner activity between the platform and loan officers.
- **Mortgage calculator engine** (amortization, payoff, what-if scenarios) behind most mortgage screens.
- **Release management** for 9 services through GitHub Actions, staging and production.

### Tech Stack

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/tech-stack-dark.svg" />
    <img src="./assets/tech-stack-light.svg" alt="Tech stack: Laravel, PHP, Vue.js, TypeScript, Next.js, PostgreSQL, Redis, Elasticsearch, Docker, GitHub Actions, AWS, Hetzner, Nginx, Stripe, Claude API, Linux" width="840" />
  </picture>
</p>

### Experience & Credentials

| Area | Details |
| :--- | :--- |
| **Now** | **Senior Full-Stack Engineer** (contract) · US real-estate platform (*Aug 2021 – present*) · team lead for 4 developers (*Oct 2024 – Aug 2025*), then back to hands-on by choice |
| **Before** | **WebBeds**, B2B travel tech (*2014 – 2021*): booking and hotel-mapping APIs, monolith → Laravel migration · **Shareforce** (*2011 – 2014*): Zend, Symfony, Drupal |
| **AI in practice** | Claude Code daily in production (TDD first, separate review pass) · Anthropic certifications: `Claude Code in Action`, `Introduction to MCP`, `Artificial Intelligence (AI) professional training program, 2nd edition — F-DANKE project (SMIS 332386)` |
| **Education & Languages** | Faculty of Computer Science, `UAIC Iași` · Romanian (native) · English (professional) |

---

[ionutairinei.xyz](https://ionutairinei.xyz) · [LinkedIn](https://linkedin.com/in/ionut-airinei) · [Deviz Rapid](https://devizrapid.ro)
