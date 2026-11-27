# Max Performance

### Product & engineering case study by Maksim Demchenko

**Trading data → analytics → decisions → feedback**

Max Performance is a working, invite-only beta that I designed and built independently. It helps traders connect their trading history and risk context to a repeatable review and decision process.

[Product introduction](https://max-performance-production.up.railway.app/welcome) · [About me](https://github.com/maksinvestit) · [Contact](mailto:maksinvestit@gmail.com)

> This repository documents the product and engineering decisions. The application source code is private. This is a decision-support and reflection product, not a promise of trading returns.

## The problem

Trading records can show what happened without making it easy to understand what to change. Data across accounts, strategies and individual trades needs context: which patterns matter, which decisions followed and whether those decisions were reviewed later.

I built Max Performance to connect those steps in a single product loop rather than treating an analytics dashboard as the endpoint.

## My role

**Independent product owner and builder:** discovery, requirements, UX, implementation, data modelling, AI integration, testing and Railway deployment.

I work with coding assistants and agents, define their scope and acceptance criteria, review changes and verify the resulting behaviour.

## Product loop

```mermaid
flowchart LR
    A[Trading data] --> B[Deterministic analytics]
    B --> C[Review and contextual insights]
    C --> D[User decisions and journal]
    D --> E[Follow-up and feedback]
    E --> C
```

- **Analytics:** account and trading performance, strategy context and risk-related views.
- **Decision journal:** connect observations to decisions and revisit their outcome.
- **Weekly review:** inspect activity by asset, strategy and tags instead of relying only on a headline P&L.
- **Agent support:** interpret prepared facts and work with the user's context and feedback.
- **Three interfaces:** web, Telegram and IDE, allowing information to be entered and retrieved through the most convenient channel.

## Decisions that shaped the product

### 1. Keep financial calculations deterministic

Metrics are calculated by application logic and database queries. AI adds interpretation over prepared data. This makes the boundary between calculated facts and generated explanations explicit and makes core calculations independently testable.

### 2. Close the loop after an insight

An insight needs somewhere to go. The journal connects observations with decisions and later review, keeping the product focused on learning and follow-through.

### 3. Adapt through memory and feedback

Users shape their workflows around their goals. Contextual memory and feedback adapt the assistance; this does not mean training or fine-tuning the underlying model weights.

### 4. Own delivery beyond a successful build

A deployed application also needs migration checks, usable mobile screens and visible failures. I added checks around those failure modes as the product developed.

## High-level architecture

```mermaid
flowchart TB
    T[Trading terminals and data integrations] --> I[Ingestion and validation]
    I --> DB[(PostgreSQL on Railway)]
    DB --> M[Deterministic metrics and application services]
    M --> W[Next.js web application]
    M --> A[Agent-facing API]
    A --> C[IDE and Telegram workflows]
    M --> R[AI-assisted review]
    R --> J[Journal and user feedback]
    J --> DB
```

**Core application:** TypeScript, React/Next.js, PostgreSQL and Drizzle ORM. **Hosting:** Railway application services and PostgreSQL. **Quality:** Vitest, Playwright, GitHub Actions and post-deployment checks.

This diagram describes responsibilities and data flow rather than exposing private infrastructure or configuration.

## Engineering examples

| Problem | Change | Verification recorded at delivery |
|---|---|---|
| Deployed code expected a database column that a migration had not created | Added schema-drift detection and post-deployment checks | Unit coverage and desktop/mobile checks for the affected decision workflow |
| A growing annotation popup pushed its Save button outside a laptop viewport | Constrained popup height and kept its actions visible | Browser regression checks on desktop and mobile |
| Server failures needed to be visible after deployment | Added error logging and deduplicated Telegram alerts; implemented optional Sentry integration | Unit tests and a local receiver test; external services require configuration |
| A trader needed a useful weekly review by asset | Added weekly comparisons and strategy/tag breakdowns | Unit and desktop/mobile E2E checks |

**Dated evidence:** the weekly-review change merged on **17 November 2026** recorded **885 unit tests** across the application at that point. This is a historical delivery snapshot, not a claim about today's test count, coverage percentage or production uptime.

Security-related delivery also includes secret scanning and static analysis in CI. These checks are part of the development process, not a security certification.

## How I work with AI

1. Define the user problem, scope and acceptance criteria.
2. Give the coding agent the relevant context and constraints.
3. Inspect the implementation and its trade-offs.
4. Run appropriate checks and test the user journey.
5. Deploy, check the result and use feedback for the next iteration.

The amount of AI used depends on the task. Financial calculations remain deterministic; generated code and explanations need verification.

## Current status and scope

- Working beta; access is invite-only.
- Public product introduction linked above.
- This case study does not publish customer data, private source code or internal pull requests.
- No claims of paid-user traction, measured investment returns or guaranteed financial outcomes.
- Product decisions and selected workflows can be discussed in an interview; application access is available by arrangement.

## Contact

**Maksim Demchenko — Product Manager & AI Product Engineer**  
[Email](mailto:maksinvestit@gmail.com) · [Telegram](https://t.me/maks_investit)
