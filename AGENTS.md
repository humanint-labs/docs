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
| Publish | Push to `main`. The Mintlify GitHub app deploys automatically. Pull requests run the `Security` workflow (secrets, libraries and risky code). There is no other CI. |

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

## Workspace rules (mirrored from ../.cursor/rules/*.mdc — the root copy wins if they differ)
- Check `git status -sb` before editing; don't touch others' uncommitted work.
- After substantive work: commit (relevant files only, why-focused message, no skipped hooks) and push. Never force-push main/master. Never commit secrets.
- Long-lived branches: `staging` and `main` only; resolve conflicts fully.
- Cross-repo contracts: see ../AGENTS.md. Don't break them silently.
