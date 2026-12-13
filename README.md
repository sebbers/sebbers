# Sebastian Roeder

Senior full-stack engineer in San Francisco. I build payments, billing and commerce systems: checkout, subscriptions, licensing, refunds and sales tax, plus the admin tools that run them. Mostly TypeScript, React, Node.js, MongoDB and PostgreSQL, with some Python.

Since 2018 I've been at Digital Anarchy, where I architected and built [cloud.digitalanarchy.com](https://cloud.digitalanarchy.com), the store, billing and licensing platform behind all of the company's online sales: 10,000+ payments and 1,200+ subscription renewals across Stripe, PayPal and Braintree. That code is private. The [portfolio](https://sebbers.github.io) describes it with public press.

## Projects

These were built with AI coding agents. I set the scope and made the product decisions; the agents wrote the code, checked by test suites and reviewer agents.

- **[deskhand](https://github.com/sebbers/deskhand)**: a store admin with a support agent built in. Anything that moves money waits for human approval; the tools are also served over MCP; an eval suite scores the model. TypeScript, Fastify, PostgreSQL, React. [Live demo](https://deskhand-demo.fly.dev).
- **[tally](https://github.com/sebbers/tally)**: reconciles Stripe payouts with bank deposits and flags payouts that don't add up to the cent. TypeScript, Fastify, PostgreSQL, React. In progress.
- **[ca-sales-tax](https://github.com/sebbers/ca-sales-tax)**: California sales tax rates by street address, checked against an independent geocoder, with cent-exact tax and refund math. Python.
- **[agent-workflow](https://github.com/sebbers/agent-workflow)**: how I run parallel coding agents on one codebase, with a CLI for per-agent worktrees, file-ownership checks and diff-coverage gates.
- **[storefront-api](https://github.com/sebbers/storefront-api)**: a store for selling software (Stripe checkout, license keys, renewals, refunds), with a [Next.js frontend](https://github.com/sebbers/storefront-fe), a [license service in Go](https://github.com/sebbers/storefront-licenses) and an [admin MCP server](https://github.com/sebbers/storefront-mcp).

Also: [webhook-chaos](https://github.com/sebbers/webhook-chaos) (replays Stripe and PayPal webhooks the way they fail in production) and [docassistant](https://github.com/sebbers/docassistant) (a RAG assistant for payment-integration questions).

## Contact

[Portfolio](https://sebbers.github.io) · [LinkedIn](https://www.linkedin.com/in/sebastian-roeder1) · sebb.roeder@gmail.com
