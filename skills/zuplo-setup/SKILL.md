---
name: zuplo-setup
description: "Use when setting up Zuplo in a project for the first time, including putting a Zuplo API gateway in front of an existing API, scaffolding a new project with create-zuplo-api, linking a local project to a Zuplo account, deploying a first gateway, or migrating from another API gateway to Zuplo."
license: MIT
compatibility: Requires Node.js 24.0.0 or later. Local development needs no Zuplo account; API keys, rate limiting against Zuplo services, and deployment need one.
metadata:
  author: Zuplo
  version: "1.0.0"
  repository: https://github.com/zuplo/tools
---

# Set up Zuplo

Use [`create-zuplo-api`](https://zuplo.com/docs/cli/create-zuplo-api.md) to scaffold a gateway and the [Zuplo CLI](https://zuplo.com/docs/cli/overview.md) to run, link, and deploy it. A gateway runs locally with `npm run dev` without a Zuplo account. Sign-in is only needed for API key consumers, Zuplo-hosted services, and deployment.

The commands below use `npx`. In a project that uses pnpm, Bun, or Yarn 2+, use `pnpm dlx` / `pnpm exec`, `bunx`, or `yarn dlx` / `yarn exec` instead. Every Zuplo project has `zuplo` as a dev dependency, so inside a project run the CLI as `npx zuplo <command>`. Do not install the CLI globally.

Before you write any route, policy, or handler config, read the bundled docs at `node_modules/zuplo/docs/` (version-matched to the project). If they aren't installed yet, use the [Zuplo docs index](https://zuplo.com/docs/llms.txt). Do not configure Zuplo from memory. Once the project exists, the `zuplo-guide` and `zuplo-cli` skills cover day-to-day work.

## Before you start

Show the user this checklist and wait for a yes:

```
Here's what I'll do to get you set up with Zuplo.

1. Create a Zuplo gateway project, or use the one already in this directory.
2. Point it at your API and start it locally.
3. Optionally add API key auth and rate limiting, link it to your Zuplo account, and deploy.

Shall I proceed?
```

Then ask:

- **What are you building?** An API gateway in front of a REST API (default), an AI gateway in front of LLM providers, or an MCP server from an existing API.
- **Where is your API?** Its base URL, and its OpenAPI document if there is one. A base URL isn't a secret. Ask for it rather than reading it from env files.

## Inspect the directory first

Look at the files, package manifests, and lockfiles. Never open `.env`, `.env.zuplo`, or other environment files. Checking that they exist is fine.

| What you find | Go to |
| --- | --- |
| `zuplo.jsonc`, or `zuplo` in `package.json` dependencies | [Existing Zuplo projects](#existing-zuplo-projects) |
| Config for another API gateway (Kong, Tyk, Apigee, AWS API Gateway, Azure API Management, NGINX, and so on) | [Existing API gateway](#existing-api-gateway) |
| An application or API codebase with no gateway | [Step 1a](#step-1a-existing-codebase-without-zuplo) |
| An empty directory, or only a lockfile | [Step 1b](#step-1b-empty-directory) |

## Existing API gateway

If another gateway already fronts the API, stop and get approval for a migration plan before you change anything. Cover:

- Routes and upstreams: import the OpenAPI document, keep paths and server prefixes identical, and forward to the same upstream.
- Authentication: how existing API keys, JWTs, or OAuth clients carry over. Existing keys either get re-issued to consumers or imported through the [API Key API](https://zuplo.com/docs/articles/api-key-api.md).
- Rate limits, quotas, transformations, CORS, and custom plugins, each mapped to a Zuplo policy or a custom module.
- Cutover: run both gateways side by side, move clients in stages, and keep the old endpoint available for rollback. Don't change DNS or client URLs without approval.

See [Migrate to Zuplo from other API gateways](https://zuplo.com/docs/articles/migration-overview.md). Don't modify or remove the existing gateway's config.

## Existing Zuplo projects

Skip `create-zuplo-api`. Running it again creates a second project.

1. If `node_modules/` is missing, install dependencies with the project's package manager.
2. Read `zuplo.jsonc`. Keep its `compatibilityDate` and `projectType` unless the user asks to change them.
3. If the gateway already starts and serves routes and the user only asked for setup, report that no setup is needed.
4. If it's missing a piece (no upstream, no policies, not linked, not deployed), do only the matching step below.

If `.env.zuplo` exists, the project is already linked. Run `npx zuplo info` to see which account, project, and environment, without opening the file. Never run `npx zuplo project create` for a project that `zuplo info` already reports.

## Step 1a: Existing codebase without Zuplo

A Zuplo gateway is its own project with its own `package.json`. Don't merge it into the application's package.

Ask where it should live:

- **A new repository (recommended).** Zuplo's GitHub integration deploys from the repository root on every push. Create the project in a sibling directory and follow Step 1b there.
- **A subdirectory of this repository**, such as `gateway/`. This works, but the built-in Git integration doesn't deploy from a subdirectory, so deployment goes through `npx zuplo deploy` in CI. See [Deploying Zuplo from a monorepo](https://zuplo.com/docs/articles/monorepo-deployment.md). Run Step 1b with the subdirectory name. If the repository is a workspace monorepo, add the directory to the workspace list.

## Step 1b: Empty directory

Pick the package manager from the lockfile: `pnpm-lock.yaml` → `--use-pnpm`, `yarn.lock` → `--use-yarn`, `bun.lock` or `bun.lockb` → `--use-bun`, `package-lock.json` → `--use-npm`. If there's no lockfile, ask, defaulting to npm.

`create-zuplo-api` prompts interactively. In an agent environment, pass every answer as a flag so it never waits on a prompt:

```bash
npx create-zuplo-api@latest <project-name> --yes --no-server-project --agents <agent> --linter eslint --formatter prettier
```

- `--agents` writes instruction files and Zuplo's agent skills for the coding agent: `claude`, `copilot`, `cursor`, `windsurf`, or `codex`, comma-separated. Use the agent you're running in. Use `--agents none` if the user declined, or if Zuplo's skills are already available to you.
- `--no-server-project` keeps the first run local and needs no sign-in. Step 5 creates and links the hosted project. If the user has already run `npx zuplo login` and named an account, replace it with `--account <account-name>` to create and link the hosted project now.
- `--linter` and `--formatter` take `eslint`, `biome`, `oxlint`, or `none` and `prettier`, `biome`, `oxfmt`, or `none`. Keep the defaults unless the project already uses something else.
- Template by use case:
  - REST API gateway: the default template, with sample `/todos` routes and a developer portal in `docs/`. Add `--template default-empty` for no sample routes.
  - AI gateway: `--template ai-gateway`.
  - Starting from an official example: `--example <name>`, from [zuplo/zuplo examples](https://github.com/zuplo/zuplo/tree/main/examples). Examples bring their own linter and agent config.

The CLI creates the project in `<project-name>/` and initializes Git there. Run every remaining step from that directory.

## Step 2: Point the gateway at your API

Read `node_modules/zuplo/docs/handlers/url-forward.md` first.

If the user has an OpenAPI document, save it in the project and merge it into the routes file:

```bash
npx zuplo openapi merge --source ./openapi.json --destination ./config/routes.oas.json
```

Each route's `x-zuplo-route.handler` forwards to the upstream through `urlForwardHandler` from `$import(@zuplo/runtime)`. Set its `baseUrl` from an environment variable, not a hard-coded host:

```json
"handler": {
  "export": "urlForwardHandler",
  "module": "$import(@zuplo/runtime)",
  "options": {
    "baseUrl": "${env.BASE_URL}"
  }
}
```

Add `BASE_URL=<their API base URL>` to `.env` in the project root. That's the file the local gateway reads. Write only the variable you're adding, without reading the rest of the file, and make sure `.gitignore` covers `.env`. Never write to `.env.zuplo`. `zuplo link` regenerates it.

Check that imported paths don't duplicate a server prefix that `baseUrl` already contains, such as `/v1` appearing in both. Don't delete routes the user didn't ask you to remove.

For an MCP server, follow [MCP Server overview](https://zuplo.com/docs/mcp-server/overview.md) after the routes exist. For an AI gateway, follow the [AI Gateway docs](https://zuplo.com/docs/ai-gateway/overview.md).

## Step 3: Add auth and rate limiting (if asked)

Read `node_modules/zuplo/docs/policies/_index.md`, then the `doc.md` and `schema.json` for each policy you add. Policies are declared once in `config/policies.json` and attached per route under `x-zuplo-route.policies.inbound`.

- **API key auth:** `api-key-inbound`. Put it first in the inbound list so unauthenticated requests are rejected before anything else runs.
- **Rate limiting:** `rate-limit-inbound`. Use `rateLimitBy: "ip"` for public routes. Use `rateLimitBy: "user"` after API key auth so each consumer gets its own limit.

API key consumers live in the Zuplo Portal, not in code. The project must be linked (Step 5) before keys work locally. Ask the user before creating consumers. They create them in the Portal under **Services → API Keys → Consumers**, with the environment switcher set to the environment the project is linked to.

## Step 4: Verify

Start the dev server and leave it running. It hot-reloads changes to `config/` and `modules/`:

```bash
npm run dev
```

It serves the gateway on http://localhost:9000, the Route Designer on http://localhost:9100, and the developer portal on http://localhost:9200. Then:

```bash
npx zuplo lint
curl -i http://localhost:9000/<a route path>
```

- Call the original API and the same route through `localhost:9000` with identical headers and query parameters. Compare the status and response shape, and report real results, including failures.
- With API key auth on, a request without a key must return `401`. Leave requests that need a key to the user, or ask them for a test key. Don't print keys into logs or files.
- If the project has a `tests/` directory, run `npx zuplo test --endpoint http://localhost:9000`.

## Step 5: Link to a Zuplo account

Needed for API key consumers, Zuplo-hosted services in local dev, and deployment. Skip it if `npx zuplo info` already shows a linked project.

`npx zuplo login` opens a browser. Have the user run it in their own terminal from the project directory:

```bash
npx zuplo login
```

Confirm with `npx zuplo whoami`. If the user belongs to several accounts, ask which one to use. Never choose an account for them. Then create the hosted project and link this directory to it:

```bash
npx zuplo project create --name <project-name> --account <account-name>
npx zuplo link --account <account-name> --project <project-name>
```

If the hosted project already exists, run only `link`. `link` asks for an environment. For local work, pick the development environment or the working copy. It writes `.env.zuplo`. Check that `.gitignore` covers `.env.zuplo`, and never open the file.

For CI or other non-interactive use, the CLI reads an account API key from `ZUPLO_API_KEY`. The user creates the key in the Portal under **Settings → API Keys** and sets it in their own environment or CI secrets. Never ask them to paste it into the conversation, and never write it to a file.

## Step 6: Deploy

Ask before you deploy, push, or create a remote repository.

Zuplo deploys from Git. Every pushed branch gets its own environment, and the default branch is production.

1. Commit the work, and push it to an empty GitHub repository that the user creates or approves.
2. Run `npx zuplo info`. Its **Source Control** line links to the Portal page where the user connects the repository (**Settings → Source Control → Connect to GitHub**). This step happens in the user's browser. Zuplo deploys `main` as soon as the repository is connected.
3. Run `npx zuplo info` again to confirm, and get the environment URL from the Portal or the GitHub status check. Repeat the Step 4 checks against that URL, including `npx zuplo test --endpoint <url>`.

For a gateway in a subdirectory, or a deploy from CI without the GitHub integration, use the CLI. Always pass `--branch` in CI:

```bash
npx zuplo deploy --account <account-name> --project <project-name> --branch <branch-name>
```

Take the URL from the `Deployed to https://...` line. Don't construct it from the branch name.

Deployed environments don't read `.env`. Have the user set each variable, such as `BASE_URL`, in the Portal under **Settings → Environment Variables**. For non-secret values, you can run `npx zuplo variable create --name BASE_URL --value <url> --is-secret false --branch <branch>`. Have the user set secrets themselves, so their values never pass through your session.

## Critical rules

- Use Node.js 24.0.0 or later.
- Read the bundled docs in `node_modules/zuplo/docs/` before writing route, policy, or handler config. Policy names, `export` values, and option shapes change between versions.
- `config/routes.oas.json` is OpenAPI 3.1. Gateway behavior goes under each operation's `x-zuplo-route`. Keep valid OpenAPI around it.
- Built-in handlers and policies use `"module": "$import(@zuplo/runtime)"`. Custom code lives in `modules/` and is referenced as `$import(./modules/<file>)`.
- Custom modules run on a web-standards runtime (`Request`, `Response`, `fetch`, Web Crypto), not Node.js. Don't use `fs`, `http`, or other Node built-ins.
- Read environment variables with `environment.NAME` from `@zuplo/runtime` in code. In config, use `${env.NAME}` in URL Forward, URL Rewrite, and WebSocket handler options (resolved per request), and `$env(NAME)` elsewhere in `policies.json` and the routes files (resolved at build time).
- Never read, print, or commit `.env` or `.env.zuplo`, API keys (`zpka_...`), or consumer keys. Ask the user for non-sensitive configuration.
- Never run `create-zuplo-api` or `zuplo project create` in a directory that already has a Zuplo project.
- Never change DNS, client base URLs, or another gateway's config without explicit approval.

## After setup

Once the gateway answers locally, tell the user what's running and on which ports. Have them open the Route Designer at http://localhost:9100 to look at the routes.

Then offer the next step that fits what they're building:

- **API keys and rate limiting**, if Step 3 was skipped. See [Add API key authentication](https://zuplo.com/docs/getting-started/gateway/add-api-key-auth/local.md) and [Dynamic rate limiting](https://zuplo.com/docs/rate-limiting/dynamic-rate-limiting.md).
- **Developer portal**: the default template already includes one in `docs/`, served at http://localhost:9200. See [Developer Portal overview](https://zuplo.com/docs/dev-portal/overview.md).
- **MCP server**: expose selected routes to AI clients. See [MCP Server overview](https://zuplo.com/docs/mcp-server/overview.md).
- **Monetization**: plans, metering, and Stripe billing. Use the `zuplo-monetization` skill.
- **Custom domain** for production: `npx zuplo custom-domain create`. See the [CLI reference](https://zuplo.com/docs/cli/custom-domain-create.md).

If they're done, point them to the [Zuplo docs](https://zuplo.com/docs), the [Zuplo Portal](https://portal.zuplo.com), and [Discord](https://discord.zuplo.com).
