# Sebastian Roeder

Senior full-stack engineer in San Francisco. For the last eight years I've built and run the commerce platform at Digital Anarchy: checkout, subscriptions, licensing, and Stripe / PayPal / Braintree integrations that have processed $1.6M+ since 2024. The work I care most about is the part customers never see: idempotent payment capture, webhooks that never drop an event, tax and refunds that reconcile to the cent.

Lately I build with coding agents every day, and I care about making that safe: tests, review gates and evals around agent-written code.

**Stack:** TypeScript, React, Node.js, Express, PostgreSQL, MongoDB, Python, FastAPI, Docker, Kubernetes (GCP)

## Projects

- **[deskhand](https://github.com/sebbers/deskhand)**: A store admin with a support agent built in. 15 typed tools, human approval before anything that moves money, SSE streaming, Anthropic and OpenAI providers, an MCP server, and a 30-task eval suite that checks tool-call trajectories. TypeScript, Fastify, PostgreSQL, React. Built with coding agents.
- **[tally](https://github.com/sebbers/tally)**: Reconciles Stripe payouts with bank deposits, flags payouts that don't add up, and lets a team categorize transactions together. TypeScript, Fastify, PostgreSQL, React. Built with coding agents.
- **[ca-sales-tax](https://github.com/sebbers/ca-sales-tax)**: California sales tax rates by street address, verified with an independent geocoder, plus cent-safe tax and refund math. Python. Built with coding agents.
- **Tillset** ([storefront-api](https://github.com/sebbers/storefront-api)): a full store for selling software: Stripe checkout with trials, license keys, refunds, a subscription renewal engine with dunning, discounts, sales tax, usage-based billing, a double-entry ledger with daily reconciliation, A/B tests, and an admin console. Built with coding agents in parallel tracks, each with a reviewer, a fixer and a verifier; I set the scope and made the product and infrastructure calls. 2,000+ tests, including concurrency tests for every money path. FastAPI and PostgreSQL, with a [Next.js frontend](https://github.com/sebbers/storefront-fe), a [typed API contract](https://github.com/sebbers/storefront-contracts), a [license service in Go](https://github.com/sebbers/storefront-licenses) and an [admin MCP server with evals](https://github.com/sebbers/storefront-mcp).
- **[cutline](https://github.com/sebbers/cutline)**: Edit audio and video by editing the transcript. React, TypeScript, Web Audio, FastAPI, PostgreSQL, self-hosted Whisper. Built with coding agents.
- **[docassistant](https://github.com/sebbers/docassistant)**: RAG assistant for Stripe and PayPal integration questions: hybrid retrieval, role-based access, guardrails, eval-gated prompt releases, Prometheus metrics. Python, FastAPI, Qdrant.
- **[webhook-chaos](https://github.com/sebbers/webhook-chaos)**: Replays Stripe and PayPal webhooks the way they fail in production (duplicates, concurrent races, out-of-order refunds, retries, bad signatures) and checks your handler stays correct. TypeScript, Node.js.
- **[agent-workflow](https://github.com/sebbers/agent-workflow)**: How I run parallel coding agents on one codebase, with a case study of building California sales tax across three payment processors, the brief templates, and a CLI for per-agent worktrees, file-ownership checks and diff-coverage gates. Python.

Most of my professional work is in private company repositories; LinkedIn has the details.

[LinkedIn](https://www.linkedin.com/in/sebastian-roeder1)
