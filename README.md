# Slopify Gen

**An AI app builder for production-ready online storefronts.**

Slopify Gen gives every user their own isolated sandbox, built with [Docker Sandboxes](https://docs.docker.com/ai/sandboxes/). An AI agent then shapes that sandbox around the store the user is building. A user describes their business, for example "a print-on-demand shop for band merch with EU shipping". The agent then builds a real, deployable storefront from that description, not a generic template.

## Philosophy: a verified core, with freedom at the edges

Most AI app builders let the model write everything, including the parts where a bug costs real money. Slopify Gen splits the code into two layers.

The core comes from [`slopify-backend`](https://github.com/alexdicksonroig/slopify-backend) and [`slopify-frontend`](https://github.com/alexdicksonroig/slopify-frontend). A human has checked this code, and it handles the parts of a store that have to be correct. The AI works around and on top of the core, where a mistake is cheap to notice and easy to fix.

The result is a store that feels custom-built and still runs on commerce logic you can trust.

## How it works

1. **Provision.** When a user starts a project, Slopify Gen creates a dedicated Docker sandbox for them. Each sandbox is isolated, so one user's agent can't affect another user's code or data, or the host.
2. **Seed.** The sandbox is set up with the human-verified core:
   - [`slopify-backend`](https://github.com/alexdicksonroig/slopify-backend): the commerce API (products, carts, orders, payments)
   - [`slopify-frontend`](https://github.com/alexdicksonroig/slopify-frontend): the customer-facing storefront
3. **Adapt.** An AI agent runs inside the sandbox and fits the store to the user's use case. It has full freedom on the edges (branding, layout, content and pages). It configures the core but doesn't rewrite it.
4. **Iterate.** The user keeps refining by talking to the agent. Their sandbox stays in place between sessions, so each change builds on the last.
5. **Ship.** The result is a normal codebase that can be deployed to production.

## Why sandboxes?

- **Isolation.** Agents run arbitrary code. With one sandbox per user, mistakes and bad prompts stay inside that sandbox.
- **Room to experiment.** Since the edges are sandboxed and the core is protected, the AI can make bold changes without putting the store's critical behavior at risk.
- **Bespoke environments.** Each store can have its own dependencies, services and configuration without affecting other stores.
- **Reproducibility.** A sandbox captures the exact state of a user's project, so you can reproduce a problem, roll back or hand the project off.

## Repository structure

This is a [Vite+](https://viteplus.dev) monorepo managed with pnpm workspaces.

```
apps/
  website/      # Slopify Gen web app
packages/
  utils/        # Shared utilities
```

## Prerequisites

- Node.js >= 22.18.0
- [Vite+](https://viteplus.dev/guide/) (`vp` CLI)
- Docker Desktop with Docker Sandboxes enabled

## Development

Install dependencies:

```bash
vp install
```

Start the dev server:

```bash
vp run dev
```

Run all checks (format, lint, type check, tests, build):

```bash
vp run ready
```

Or run them one at a time:

```bash
vp check          # format, lint, type check
vp run -r test    # tests across all packages
vp run -r build   # build all packages
```

## Related repositories

- [slopify-backend](https://github.com/alexdicksonroig/slopify-backend)
- [slopify-frontend](https://github.com/alexdicksonroig/slopify-frontend)
