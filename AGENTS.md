# Capisum documentation

## About this project

- Mintlify docs for the **Capisum customer API** (`/v1/*`)
- Pages are MDX with YAML frontmatter; navigation in `docs.json`
- OpenAPI spec: `openapi.json` (customer endpoints only)

## Terminology

- **Customer API** (internal) — `/v1/*`, API key auth (`cps_...`). User-facing docs say **API**, not "customer API".
- **Dashboard API** — `/api/v1/*`, JWT auth — do not document here
- **Minor units** — smallest currency unit (kobo, pesewa, cent)
- **Catalog vs connected** — `GET /v1/providers` lists the providers you can connect, with a `connected` flag for this workspace; `GET /v1/capabilities` lists the services the workspace can use per currency

## Style

- Second person, active voice, sentence case headings
- Root-relative internal links without file extensions (`/quickstart`)
- Document only what API consumers can call on `/v1/*`

## Content boundaries

**Document:** the services (virtual accounts, collect payments, send money, verify bank accounts, crypto payments, currency conversion as planned, routing, provider connections), authentication, provider onboarding (what merchants need from each provider), webhooks (outgoing), transactions, pagination, idempotency, errors, sandbox.

**Service-first structure:** each service has one page under `services/` with the same H2 sections in order: Availability, Providers and countries, Before you start, Provider requirements, Make a request, Lifecycle, Errors, Webhooks, Next steps. `services.mdx` is the overview and lists every service as Available or Planned. Planned capabilities (currency conversion, cards and hosted checkout, refunds) are labelled planned, with no dates and no request examples. Keep Capisum's REST endpoints; never describe a generic transaction endpoint.

**Use cases** (`use-cases/`) open with two **solution pages** that explain an approach and its benefits: `pay-with-transfer` (an account number per order or customer, fulfil on `transaction.settled`) and `embedded-banking` (account numbers, collections and transfers inside the business's own app). Solution pages are concept-first (how it works in steps, benefits cards, who it's for, links to builds) with at most one short code example. They are written in Capisum's own words; never copy another company's copy. The rest are end-to-end builds for two audiences: **fintechs** (money transfer/remittance and wallet apps) and **e-commerce and trade** (online stores, marketplaces, wholesalers, distributors). They are visual and short (about 150–260 lines): a bold lede and a photo in `<Frame>` (`images/use-cases/<slug>.jpg`, Pexels, credits in `images/use-cases/CREDITS.md`), then H2s in order: At a glance (three cards), How it works (a two-row `flowchart TB` of three boxes per row, see any use case; no sequence diagrams), Before you start, Build it (`<Steps>` with cURL/Node.js `<CodeGroup>` and responses in `<Accordion>`), Handle webhooks (event table, handler in an accordion), What can go wrong (`<AccordionGroup>` of plain-language scenarios), Go live (checklist card), API reference (cards linking to endpoint pages). Publish a use case only when every step works today; planned pieces (Capisum Checkout, cards, refunds, currency conversion) appear only as a "coming soon" note with no endpoints.

**Routing and provider connections** are set up in the dashboard. Document the dashboard steps and their effect on `/v1/*` requests (the `provider` field, defaults, `NO_ROUTE_FOUND`, `PROVIDER_NOT_CONNECTED`), never the dashboard's `/api/v1/*` endpoints.

User-facing name for fiat VA collection is **Virtual accounts** (sentence case; "virtual accounts" mid-sentence); keep API paths, schemas, and `pay_in` domain terms as-is. Dashboard environments are named **Staging** and **Production** (as the dashboard switcher shows); "sandbox" describes the concept only.

**Do not document:** dashboard session APIs, API key CRUD, provider credential management, routing CRUD, billing, audit, team, stats, incoming webhooks, Capisum admin `/api/v1/internal/*`.

## Source of truth

Implementation: `../capisum-api/src/app.ts` (public routes under `/v1`).
Postman customer folder: `../capisum-api/docs/api/postman-collection.json`.

## Tech stack
- Mintlify, installed globally with `npm i -g mint`. There is no `package.json` and no build step.
- `docs.json` sets the theme (`luma`), colors and the Geist font. Mintlify's `colors.light` is the primary in dark mode (`#D4A0FF`, brand violet), `colors.primary` and `colors.dark` are the light-mode primary and button color (`#8A4FD8`, a darker violet that passes `mint a11y`: 5.0:1 on white, 3.9:1 on the `#0A0A0A` dark background). Don't put a non-brand color (e.g. green) there, and re-run `mint a11y` after any color change. It also configures the API playground: `openapi.json`, server `https://api.capisum.com`, bearer auth, and examples in bash, javascript and python.
- `style.css` holds small overrides only: a sidebar border and a hidden navbar and tab strip.

## Commands
| Task | Command |
|---|---|
| Preview | `mint dev` (port 3000, which is also capisum-api's port, so use `mint dev --port <port>` when both run) |
| Verify before publishing | `mint validate`, `mint broken-links`, `mint a11y` |
| Regenerate the API reference | `python3 ../capisum-api/scripts/generate-public-openapi.py`, which writes both `openapi.json` and `../capisum-api/docs/api/public-openapi.json` |
| Publish | Push to `main`. The Mintlify GitHub app deploys automatically. There is no CI here. |

## Folder & architecture conventions
```
docs.json                  # all navigation, theme, API config
index.mdx, quickstart.mdx, authentication.mdx    # Get started
services.mdx               # services overview (Available / Planned)
services/*.mdx             # one page per service: virtual-accounts, collect-payments, send-money, verify-bank-accounts,
                           #   crypto-payments, currency-conversion (planned), routing, provider-connections
use-cases.mdx              # use-case overview
use-cases/*.mdx            # solutions: pay-with-transfer, embedded-banking; fintechs: money-transfer-app, wallet-funding, crypto-funding, transfers-and-withdrawals,
                           #   recipient-verification; e-commerce and trade: online-store, invoices-and-orders,
                           #   supplier-payouts (old slugs redirect in docs.json)
images/use-cases/          # use-case photos (+ CREDITS.md, excluded via .mintignore)
guides/*.mdx               # errors, flutterwave, idempotency, pagination, palmpay, provider-onboarding, sandbox, webhooks
                           #   (old guides/payouts, pay-ins, crypto-addresses, account-verification, providers and
                           #   provider-network redirect to services/* in docs.json `redirects`)
openapi.json               # GENERATED customer /v1/* spec — never hand-edit
config/*-setup.json        # fincra/flutterwave/palmpay setup data (static egress IP, webhook URL, copy) — twin of the dashboard's
logo/, favicon*.svg        # brand assets referenced by docs.json
sources/site/capisum.com/  # scraped marketing-site markdown for reference only (excluded via .mintignore)
style.css, .mintignore     # .mintignore also excludes drafts/ and *.draft.mdx
```

- **Navigation:** pages are listed only in `docs.json`. A new page needs an entry there or it won't appear.
  - **Guides tab** groups: Get started, Services, Use cases, Configure, API essentials.
  - **API reference tab** opens with the `api-reference` overview page; the rest is generated from `openapi.json`. Its endpoint groups are Providers, Reference & capabilities (`GET /v1/reference/banks`, `GET /v1/payouts/capabilities`), Customers (including `POST`/`PUT /v1/customers/{id}/kyc`), Virtual Accounts and Transactions, and each entry is an endpoint such as `GET /v1/providers`. Every public endpoint in `openapi.json` needs an entry; the old query-string `/v1/providers/balance` and `/v1/providers/status` are being removed and must not be added.
- **Frontmatter:** every page has exactly `title`, `sidebarTitle`, `description`, `keywords` (an array) and `icon` (a Font Awesome name).
- **Service names:** sidebar labels (`sidebarTitle`), `services.mdx` cards and table rows use the standard short nouns: Virtual accounts, Collections, Payouts, Account verification, Crypto payments, Currency conversion, Routing, Provider connections. Page `title`s may keep verb phrases ("Send money").
- **Examples:** list responses use the real envelope `{ data, meta: { request_id, timestamp, pagination: { limit, has_more, next_cursor, prev_cursor } } }`, and errors `{ error: { code, message, type, retryable, details }, meta: { request_id, timestamp } }`. Request IDs look like `req_` + 24 hex characters. Transaction `reference` examples must match `^[a-z0-9_-]{16,50}$`. Key examples use `cps_test_` / `cps_live_`.
- **Refunds wording:** "Refunds aren't available through Capisum yet; refund from your provider's dashboard."
- **Components:** use the built-in Mintlify components already in use: `<Steps>`/`<Step>`, `<Card>`/`<Columns>`, `<Tabs>`/`<Tab>`, `<CodeGroup>`, `<Accordion>`/`<AccordionGroup>`, `<Frame>`, `<Note>`, `<Tip>`, `<Info>`, `<Warning>`, `<ResponseExample>`. Pages have no MDX `import`s and there is no `snippets/` folder.
- **Drafts:** name drafts `*.draft.mdx` or put them in `drafts/`.

## Guardrails
- Document only what API consumers can call on `/v1/*`. The do-not-document list is above, and it is a hard boundary.
- Never hand-edit `openapi.json`. Change capisum-api and regenerate. If the spec and the guides disagree, the code in `../capisum-api` is the source of truth.
- `config/*-setup.json` must stay byte-identical to `../capisum-dashboard/lib/dashboard/providers/*-setup.json`. The egress IP `209.71.85.56` changes only together with wraithpipe and capisum-api.
- Never add screenshots that show credentials, keys or account data. Crop or redact them before they go into the repo.
- `LICENSE` is the Mintlify template's MIT license.
- `/api-reference` is a real overview page (`api-reference.mdx`, the first page of the API reference tab). Guides link to it when they mention an endpoint. Keep its endpoint table in sync with the tab's groups when endpoints are added.
- Run `mint validate` and `mint broken-links` before every push, because every push to `main` is live.

## Mandatory shared policy

**Precedence.** Shared security, service boundaries, business rules and contracts take priority over repository instructions. Local rules govern implementation and may strengthen these requirements. Tool preferences come last. If a conflict remains, pause the affected work and request a decision. Historical plans, examples and skill references cannot authorize a product change.

**Working independently.** This guide applies in a standalone clone. Sibling paths identify owners and integration targets. Use local guidance and bundled skills for local work. Read applicable repository rules and named skills first. Work from one repo root at a time. Check `git status -sb` and `git branch --show-current` before editing. Preserve unrelated work. Run each affected repo's verification commands after edits. Keep lint clean, including React hook checks. Derive state or reset it during render instead of synchronously setting state in effects.

### Product and security

- Capisum connects merchants to their own providers. It never holds, receives or settles funds or owns provider KYC. Isolate credentials by merchant and environment. Encrypt provider credentials. Never log secrets, OTPs or tokens.
- Connect-only routing uses the environment's dashboard default per payout currency, virtual account currency or crypto wallet asset. A disconnected default fails with `PROVIDER_NOT_CONNECTED`. Without a default, use the requested `provider` or return `NO_ROUTE_FOUND`. No account default, override toggle, routing rules, backup providers or failover.
- Hosted checkout (Collections) and advanced routing are archived. Preserve the local API and dashboard branches `archive/hosted-checkout` and `archive/advanced-routing`. Never publish them. Do not reactivate or deploy archived capabilities without a separate product decision. Keep legacy data and webhook protections. Never settle historical checkout payments from webhook bodies. Refund endpoints remain unavailable (404 `NOT_FOUND`). Public docs may describe planned capabilities without dates or request examples.

### Contracts and coordinated release

Identify the service, credentials and consumers before changing a contract. Check all affected repositories.

- **Customer API** — `capisum-api /v1/*` uses merchant API keys. Update generators, run `npm run openapi:generate`, `python3 scripts/generate-public-openapi.py` and `npm run postman:sync` from the API. Verify both generated public specs and update customer docs and affected clients.
- **Dashboard** — Only merchant JWT routes on `capisum-api /api/v1/*` belong to `capisum-dashboard`. Update affected callers. Review proxy compatibility and change the allowlist only when required, preserving the `v1/` restriction. Coordinate signed token exchange and matching `AUTH_ASSERTION_*` settings on both sides.
- **Internal operations** — Exclude legacy `capisum-api /api/v1/internal/*` from dashboard access. Keep its internal key isolated pending approved migration. Never expose internal or staff operations through the merchant proxy.
- **Staff** — New staff endpoints belong exclusively to `capisum-admin-api /api/v1/*`. Update the staff spec and `capisum-admin` callers together. Use separate staff JWTs, secrets and sessions. Enforce roles in API and UI and audit every mutation. No merchant JWTs or internal API keys for staff. Keep deployments independent with no runtime HTTP between APIs.
- **Shared database** — Only the staff API migrates `Staff*` tables. The merchant API owns merchant tables. Check the other service's migrations before local `migrate dev` or `db push` on shared Postgres. Confirm the dashboard database before migrating its separate identity schema.
- **Integrations** — Coordinate provider webhook path changes with the website relay and CMS OAuth changes with sveltia-auth. Coordinate egress IP, token and host allowlist changes across wraithpipe, API, dashboard setup and docs.
- **Mandatory synchronization** — In the same task update and compare `capisum-api/src/modules/access/unlocked-accounts.ts` with `capisum-dashboard/lib/access/unlocked-accounts.ts` for identical content. Verify matching filenames and byte-identical `*-setup.json` files in `capisum-dashboard/lib/dashboard/providers/` and `docs/config/`. Keep both generated public OpenAPI copies identical. Check affected pairs before completion. If a required dependency is unavailable, report the exact outstanding edits and checks, mark the task blocked and do not merge or deploy partial work.
- **Review and rollout** — Link related changes, identify affected owners and obtain coordinated review from each affected team before merging. Verify integration across producers and consumers. Document compatibility, deployment order, rollback and post-release checks. Account for automatic deployments on push. Release compatible provider changes before dependent clients, coordinate any required simultaneous cutover and verify all sides before removing compatibility. Block merge and deployment on unresolved drift or failed required checks. Apply the same review to changes to shared guidance and bundled copies.

### Git and migration safeguards

- **Commits and pushes.** Unless the user restricts Git actions, after substantive work, commit and push each affected repo separately without waiting to be asked. Stage only relevant files. Write a concise message explaining why each repo changed. Never skip hooks, force-push `main` or `master`, or commit secrets (including `.env`, `.env.local` and `capisum-api/.infra/*`). Checkout also forbids force-pushing `staging` and committing any `.env*` file. Push to the tracked remote and report hashes and remote status.
- **Branches and releases.** Keep only `staging` and `main` as long-lived branches. Prefer fast-forwards or fully resolved merges. Resolve every conflict without blindly choosing one side. Before merging, require a clean tree. Before merging or deploying, verify shipped files are clean, no schema or SQL files were missed, migrations were reviewed for data loss, no conflicts remain and the build passes.
- **Database changes.** Commit all code, schema, migration and database changes. Every schema change needs a committed Prisma migration. Never leave changes local or apply them ad hoc to a remote database.
  - Use only `prisma migrate deploy` on staging and production. Never run `prisma migrate reset` or `prisma db push --force-reset` there.
  - Never edit or delete an applied migration. Destructive SQL, including truncation and dropping tables or columns, requires explicit user approval.
  - Prefer additive, backward-compatible changes. Complete backfills before tightening constraints.
  - Run migrations before dependent code serves traffic. Verify with `prisma migrate status` after deployment.
