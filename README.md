# Sebastian Roeder

Senior full-stack engineer in San Francisco. For the last eight years I've built and run the commerce platform at Digital Anarchy: checkout, subscriptions, licensing, and Stripe / PayPal / Braintree integrations that have processed $1.6M+ since 2024. The work I care most about is the part customers never see: idempotent payment capture, webhooks that never drop an event, tax and refunds that reconcile to the cent.

Lately I build with coding agents every day, and I care about making that safe: tests, review gates and evals around agent-written code.

**Stack:** TypeScript, React, Node.js, Express, PostgreSQL, MongoDB, Python, FastAPI, Docker, Kubernetes (GCP)

## Projects

- **[docassistant](https://github.com/sebbers/docassistant)**: RAG assistant for Stripe and PayPal integration questions: hybrid retrieval, role-based access, guardrails, eval-gated prompt releases, Prometheus metrics. Python, FastAPI, Qdrant.
- **[webhook-chaos](https://github.com/sebbers/webhook-chaos)**: Replays Stripe and PayPal webhooks the way they fail in production (duplicates, concurrent races, out-of-order refunds, retries, bad signatures) and checks your handler stays correct. TypeScript, Node.js.
- **[agent-workflow](https://github.com/sebbers/agent-workflow)**: How I run parallel coding agents on one codebase, with a case study of building California sales tax with ~46 agents in a day, the brief templates, and a CLI for per-agent worktrees, file-ownership checks and diff-coverage gates. Python.
- **Storefront** (in progress): a store for digital products and subscriptions, with Stripe checkout, our own subscription renewal engine and a Postgres job queue. [API](https://github.com/sebbers/storefront-api) (FastAPI, PostgreSQL) · [frontend](https://github.com/sebbers/storefront-fe) (Next.js) · [contract](https://github.com/sebbers/storefront-contracts) (OpenAPI + generated TypeScript types).

Most of my professional work is in private company repositories; LinkedIn has the details.

[LinkedIn](https://www.linkedin.com/in/sebastian-roeder1)
