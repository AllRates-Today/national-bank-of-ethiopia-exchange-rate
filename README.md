# National Bank of Ethiopia Exchange Rates API — national-bank-of-ethiopia-exchange-rate

[![npm version](https://img.shields.io/npm/v/national-bank-of-ethiopia-exchange-rate.svg)](https://www.npmjs.com/package/national-bank-of-ethiopia-exchange-rate)
[![license](https://img.shields.io/npm/l/national-bank-of-ethiopia-exchange-rate.svg)](https://github.com/AllRates-Today/national-bank-of-ethiopia-exchange-rate/blob/main/LICENSE)
[![zero dependencies](https://img.shields.io/badge/dependencies-0-brightgreen.svg)](https://www.npmjs.com/package/national-bank-of-ethiopia-exchange-rate)
[![TypeScript](https://img.shields.io/badge/TypeScript-types%20included-3178C6.svg)](https://www.typescriptlang.org/)
[![USD/ETB today](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fallratestoday.com%2Fapi%2Fopen%2Fcentral-bank%2Fnbe%3Fsource%3DUSD%26target%3DETB&query=%24.rate&label=USD%2FETB%20official%2C%20National%20Bank%20of%20Ethiopia&color=0A7E8C&cacheSeconds=3600)](https://allratestoday.com/central-bank-rates-api/nbe/)
[![rate date](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fallratestoday.com%2Fapi%2Fopen%2Fcentral-bank%2Fnbe%3Fsource%3DUSD%26target%3DETB&query=%24.rate_date&label=rate%20date&color=555&cacheSeconds=3600)](https://allratestoday.com/central-bank-rates-api/nbe/)

**Official National Bank of Ethiopia (Ethiopia) daily exchange rates for Node.js and TypeScript. The published central bank rates behind tax filings, customs valuations, audits, and compliant invoicing — not market estimates, but the numbers National Bank of Ethiopia itself prints, every business day.**

## 🚀 Why this client?

- 🏛️ **Official rates** — National Bank of Ethiopia's own table, with the publisher's own `rate_date` on every response
- 📅 **History back to 2024** — point-in-time tables and daily series for any past date
- 🔀 **Official vs derived, always flagged** — computed inverse/cross pairs carry `derived: true`, never mixed with official prints
- ⚡ **Zero dependencies** — pure ESM + CJS over global `fetch`; Node 18+, Bun, Deno, and edge runtimes
- 🔷 **Type-safe** — full TypeScript definitions shipped with the package
- 🧾 **Compliance-grade metadata** — `rate_type`, publication date, and source disclaimer on every response

> **Official rate, not mid-market:** every value here is a number National Bank of Ethiopia itself published, fixed once printed and carrying the central bank's own `rate_date` — what filings and audits require. Need the live mid-market rate for pricing or display instead? Use the [mid-market API](https://allratestoday.com/docs/) or [`@allratestoday/sdk`](https://www.npmjs.com/package/@allratestoday/sdk). The two can diverge by several percent.

## 🔑 Get your API key

Get a free API key at [allratestoday.com/register](https://allratestoday.com/register) — no credit card required. Latest rates are on every plan, including free.

## 📈 Latest official table

[![Latest National Bank of Ethiopia table](https://allratestoday.com/api/open/central-bank/nbe/table.svg)](https://allratestoday.com/central-bank-rates-api/nbe/)

The image is rendered live from the keyless endpoint, so it follows the central bank's publications on npm and on GitHub alike without a new release. The same table as text is folded below for search and copy-paste: on GitHub [a daily Action](.github/workflows/daily-table.yml) refreshes it whenever the central bank publishes a new table; on npm it is as of the package's publish date.

<!-- daily-table:start -->
<details>
<summary>Table as text: published 2026-12-28 by National Bank of Ethiopia — 57 rates. Updated 2026-12-28.</summary>

| Base | Quote | Type | Rate |
| --- | --- | --- | ---: |
| AED | ETB | buy | 43.985 |
| AED | ETB | reference | 44.2049 |
| AED | ETB | sell | 44.4248 |
| AUD | ETB | buy | 105.3778 |
| AUD | ETB | reference | 105.9047 |
| AUD | ETB | sell | 106.4316 |
| CAD | ETB | buy | 112.632 |
| CAD | ETB | reference | 113.1952 |
| CAD | ETB | sell | 113.7583 |
| CHF | ETB | buy | 187.1936 |
| CHF | ETB | reference | 188.1296 |
| CHF | ETB | sell | 189.0656 |
| CNY | ETB | buy | 24.1802 |
| CNY | ETB | reference | 24.3011 |
| CNY | ETB | sell | 24.422 |
| DJF | ETB | buy | 0.9048 |
| DJF | ETB | reference | 0.9184 |
| DJF | ETB | sell | 0.9319 |
| DKK | ETB | buy | 23.1295 |
| DKK | ETB | reference | 23.2452 |
| DKK | ETB | sell | 23.3608 |
| EUR | ETB | buy | 172.7918 |
| EUR | ETB | reference | 173.6558 |
| EUR | ETB | sell | 174.5198 |
| GBP | ETB | buy | 206.7654 |
| GBP | ETB | reference | 207.7993 |
| GBP | ETB | sell | 208.8331 |
| INR | ETB | buy | 1.738 |
| INR | ETB | reference | 1.7467 |
| INR | ETB | sell | 1.7554 |
| JPY | ETB | buy | 0.9979 |
| JPY | ETB | reference | 1.0029 |
| JPY | ETB | sell | 1.0079 |
| KES | ETB | buy | 1.2398 |
| KES | ETB | reference | 1.2584 |
| KES | ETB | sell | 1.277 |
| KWD | ETB | buy | 520.8634 |
| KWD | ETB | reference | 523.4677 |
| KWD | ETB | sell | 526.072 |
| NOK | ETB | buy | 16.234 |
| NOK | ETB | reference | 16.3152 |
| NOK | ETB | sell | 16.3964 |
| SAR | ETB | buy | 43.0542 |
| SAR | ETB | reference | 43.2695 |
| SAR | ETB | sell | 43.4848 |
| SEK | ETB | buy | 15.3854 |
| SEK | ETB | reference | 15.4623 |
| SEK | ETB | sell | 15.5392 |
| USD | ETB | buy | 161.5481 |
| USD | ETB | reference | 161.5481 |
| USD | ETB | sell | 163.1636 |
| XDR | ETB | buy | 214.649 |
| XDR | ETB | reference | 215.7223 |
| XDR | ETB | sell | 216.7955 |
| ZAR | ETB | buy | 9.1045 |
| ZAR | ETB | reference | 9.1501 |
| ZAR | ETB | sell | 9.1956 |

</details>

Source: [Official rates published by NBE, served by AllRatesToday](https://allratestoday.com/central-bank-rates-api/nbe/). Rates are as printed by the central bank; AllRatesToday is not affiliated with it.
<!-- daily-table:end -->

## 📦 Installation

```bash
npm install national-bank-of-ethiopia-exchange-rate
```

```bash
yarn add national-bank-of-ethiopia-exchange-rate
```

```bash
pnpm add national-bank-of-ethiopia-exchange-rate
```

Requires Node 18+ (global `fetch`); also runs on Bun, Deno and edge runtimes. Also published under the org scope as [`@allratestoday/national-bank-of-ethiopia-exchange-rate`](https://www.npmjs.com/package/@allratestoday/national-bank-of-ethiopia-exchange-rate) — same code, same versions.

## 🏁 Quick start

```js
import { getRate } from 'national-bank-of-ethiopia-exchange-rate';

const pair = await getRate('USD', 'ETB', { apiKey: 'art_live_...' });
console.log(pair.rate, pair.rate_date); // the official National Bank of Ethiopia rate, on the central bank's own date
```

## 📚 API reference

- [Latest pair rate](#latest-pair-rate) — one pair from the latest official table
- [Full official table](#full-official-table) — everything the central bank printed, in one call
- [Table for a date](#table-for-a-date) — the official table for an invoice or filing date
- [Daily time series](#daily-time-series) — one pair across a date range

---

### Latest pair rate

Free plan and up. Pairs the central bank does not print directly are resolved from its table and flagged (see *Official vs derived rates* below).

```js
const pair = await getRate('USD', 'ETB', { apiKey: 'art_live_...' });
```

**Response:**

```javascript
{
  bank: 'nbe',
  name: 'National Bank of Ethiopia',
  rate_date: '2026-11-11',   // National Bank of Ethiopia's own publication date
  source: 'USD',
  target: 'ETB',
  rate: 160.9996,
  rate_type: 'reference',
  derived: false,
  method: 'published',
  disclaimer: 'Official rates as published by the named central bank. On weekends/holidays the most recent published rate_date is returned.'
}
```

### Full official table

Free plan and up. The complete table for the latest publication date.

```js
import { getLatestRates } from 'national-bank-of-ethiopia-exchange-rate';

const table = await getLatestRates({ apiKey: 'art_live_...' });
console.log(table.rate_date, table.rates.length);
```

**Response:**

```javascript
{
  bank: 'nbe',
  name: 'National Bank of Ethiopia',
  rate_date: '2026-11-11',
  rates: [
    { "base": "USD", "quote": "ETB", "type": "reference", "value": 160.9996 },
    { "base": "USD", "quote": "ETB", "type": "sell", "value": 162.6096 },
    { "base": "USD", "quote": "ETB", "type": "buy", "value": 160.9996 },
    // … the rest of the official table (19 currencies vs ETB)
  ],
  disclaimer: '…'
}
```

### Table for a date

Medium plan and up. The official table for any date since 2024 — weekends and holidays return the most recent published date, flagged via `published_on_requested_date`, which is exactly the in-force rate a filing needs.

```js
import { getRatesForDate } from 'national-bank-of-ethiopia-exchange-rate';

const day = await getRatesForDate('2026-06-30', { apiKey: 'art_live_...' });
// Optionally narrow to one pair:
const one = await getRatesForDate('2026-06-30', { apiKey: 'art_live_...', source: 'USD', target: 'ETB' });
```

**Response:**

```javascript
{
  bank: 'nbe',
  requested_date: '2026-06-30',
  rate_date: '2026-06-30',                // the date actually published
  published_on_requested_date: true,      // false when a weekend/holiday fell back
  rates: [ /* the full table for that date */ ],
  disclaimer: '…'
}
```

### Daily time series

Medium plan and up. One resolved rate per publication date — ready for charting, revaluation runs, or audit workpapers.

```js
import { getHistory } from 'national-bank-of-ethiopia-exchange-rate';

const series = await getHistory(
  { source: 'USD', target: 'ETB', from: '2026-01-01', to: '2026-11-11' },
  { apiKey: 'art_live_...' }
);
```

**Response:**

```javascript
{
  bank: 'nbe',
  source: 'USD',
  target: 'ETB',
  from: '2026-01-01',
  to: '2026-11-11',
  count: 152,
  rates: [
    // one entry per publication date
    { date: '2026-11-11', rate: 160.9996, rate_type: 'reference', derived: false, method: 'published' },
    // …
  ],
  disclaimer: '…'
}
```

Pass `{ symbol: 'USD' }` instead of `source`/`target` to get the raw published rows for one currency (all rate types, no pair resolution).

---

## 🗺️ Currencies covered

National Bank of Ethiopia currently publishes rates covering **19 currencies** against the ETB (as of the latest table):

🇦🇪 `AED` · 🇦🇺 `AUD` · 🇨🇦 `CAD` · 🇨🇭 `CHF` · 🇨🇳 `CNY` · 🇩🇯 `DJF` · 🇩🇰 `DKK` · 🇪🇺 `EUR` · 🇬🇧 `GBP` · 🇮🇳 `INR` · 🇯🇵 `JPY` · 🇰🇪 `KES` · 🇰🇼 `KWD` · 🇳🇴 `NOK` · 🇸🇦 `SAR` · 🇸🇪 `SEK` · 🇺🇸 `USD` · `XDR` · 🇿🇦 `ZAR`

## 🏛️ Source

The National Bank of Ethiopia publishes daily indicative birr exchange rates — a weighted average of banks' actual foreign-exchange transactions from the previous day, plus buying and selling quotes, for 19 currencies. The series in this form starts in late September 2024, shortly after Ethiopia floated the birr in July 2024 — one of the most consequential African currency reforms of the decade.

- Publisher's own page: [Daily indicative exchange rates](https://nbe.gov.et/exchange/indicatives-rates/) · [nbe.gov.et](https://nbe.gov.et)
- Publication: every business day; the exact schedule, freshness status and any current delay are on the [National Bank of Ethiopia rates page](https://allratestoday.com/central-bank-rates-api/nbe/)
- In the API: usually by **07:20 UTC** (measured over the last 11 publications). Schedule a sync at or after that time and retry hourly until `rate_date` moves; every response carries the same figure as `available_by_utc` — see [when to poll](https://allratestoday.com/docs/#when-to-poll)
- Values are stored unmodified, with the publisher's own `rate_date` on every row — see the [methodology](https://allratestoday.com/official-rates-methodology/)

## 🧭 Reading the numbers

- `value` is always **quote currency per 1 unit of base currency** (`base: "EUR", quote: "USD", value: 1.15` means 1 EUR = 1.15 USD).
- National Bank of Ethiopia quotes **ETB per 1 unit of foreign currency** (e.g. `base: "USD", quote: "ETB"` means ETB per one US dollar).
- Need the other way round? Ask `getRate(target, source)` and the API inverts or crosses for you, flagged `derived: true` — never divide a published rate yourself in a compliance workflow.
- `rate_type` tells you which of the central bank's series a row belongs to (`reference` here); some publishers print buy/sell or several fixings for the same pair.

## 🧩 ERP & accounting systems

Loading the official National Bank of Ethiopia rate into an accounting system is a supported workflow, not a hack. Step-by-step guides with the direction each system expects:

- [Dynamics 365 Business Central](https://allratestoday.com/docs/integrations/business-central/) — built-in Currency Exchange Rate Service, no code
- [Xero](https://allratestoday.com/docs/integrations/xero/) · [QuickBooks Online](https://allratestoday.com/docs/integrations/quickbooks/) · [SAP S/4HANA and ECC](https://allratestoday.com/docs/integrations/sap/) · [Odoo](https://allratestoday.com/docs/integrations/odoo/)

The same keyed endpoints return `?format=csv`, `?format=xml` and `?format=xlsx`, and accept the key as `?api_key=` on the URL for importers that cannot send headers:

```bash
curl "https://allratestoday.com/api/v1/central-bank/nbe/latest?format=xml&api_key=art_live_..."
```

## 🤖 AI agents

- MCP server: `npx -y @allratestoday/central-bank-mcp` (stdio) or the hosted endpoint `https://allratestoday.com/api/mcp` — tools for official rates, history, cross-bank comparison and publication calendars
- Already using the general SDK or MCP server? Since 2026-10-01 [`@allratestoday/sdk`](https://www.npmjs.com/package/@allratestoday/sdk) 1.4+ has `officialRates('nbe')` and [`@allratestoday/mcp-server`](https://www.npmjs.com/package/@allratestoday/mcp-server) 0.6+ has a `get_official_rates` tool — both return this source's latest table with no key, so you can add it without a second dependency
- Claude Code plugin (no key): `/plugin marketplace add AllRates-Today/claude-code-plugin` then `/plugin install allratestoday@allratestoday` — bundles both MCP servers plus an `/official-rate nbe ...` command
- Evaluating? Agents can self-issue a trial key with no signup: `POST https://allratestoday.com/api/agent/keys` (send `Content-Type: application/json`) returns a 100-call key valid 7 days that covers the free-plan methods (latest table, pairs); dated tables and history need the [Medium plan or higher](https://allratestoday.com/pricing/). The MCP servers expose it as `request_trial_key`
- Machine-readable site guide: [llms.txt](https://allratestoday.com/llms.txt) · [for-ai-agents](https://allratestoday.com/for-ai-agents/)

## ⚖️ Official vs derived rates

If National Bank of Ethiopia does not print a pair directly, the API resolves it from the central bank's own table and says so — official and computed values are never confused:

| `method` | `derived` | Meaning |
| --- | --- | --- |
| `published` | `false` | The central bank printed this pair directly |
| `inverse` | `true` | Computed as 1 ÷ the published opposite direction |
| `cross` | `true` | Computed via ETB from two published rates |

## 🛡️ Error handling

Errors are thrown as `Error` with `status` (HTTP code) and `body` (the API's JSON error) attached:

```js
try {
  const pair = await getRate('USD', 'XXX', { apiKey: 'art_live_...' });
} catch (err) {
  console.log(err.message); // human-readable reason
  console.log(err.status);  // e.g. 404
}
```

| Status | Meaning |
| ------ | ------- |
| — | Missing `apiKey` (thrown before any request) |
| `400` | Malformed date or parameters |
| `401` | Invalid API key |
| `403` | Endpoint needs the [Medium plan or higher](https://allratestoday.com/pricing/) (historical dates & series) |
| `404` | Pair or date range not covered by National Bank of Ethiopia |
| `429` | Monthly quota exceeded |

## 🔷 TypeScript

Full definitions ship with the package — no `@types` install:

```ts
import type { LatestRates, PairRate, DatedRates, RateEntry, HistoryQuery, RequestOptions } from 'national-bank-of-ethiopia-exchange-rate';
```

## 📦 CommonJS

```javascript
const { getRate } = require('national-bank-of-ethiopia-exchange-rate');

getRate('USD', 'ETB', { apiKey: 'art_live_...' }).then((pair) => console.log(pair.rate));
```

## 💡 Quota tips

- Rates change once per business day — cache the official table locally and a small monthly quota goes a long way.
- Every request counts toward your AllRatesToday quota, shared across all AllRatesToday endpoints on your key.

## 📖 Methods reference

| Method | Plan | Description |
| ------ | ---- | ----------- |
| `getRate(source, target, { apiKey })` | Free | Latest rate for one pair, resolved from the official table |
| `getLatestRates({ apiKey })` | Free | The central bank's full latest official table |
| `getRatesForDate(date, { apiKey, source?, target? })` | Medium and up | The official table (or one pair) for a YYYY-MM-DD date |
| `getHistory({ symbol \| source+target, from?, to? }, { apiKey })` | Medium and up | Daily series since 2024 |

## 📥 Bulk data (no key)

Need the whole archive rather than an API call? The same official tables are mirrored daily as open data:

- Hugging Face: [AllRatesToday/central-bank-exchange-rates](https://huggingface.co/datasets/AllRatesToday/central-bank-exchange-rates) — one CSV per institution (`rates/nbe.csv`)
- Kaggle: [allratestoday/central-bank-exchange-rates](https://www.kaggle.com/datasets/allratestoday/central-bank-exchange-rates)
- Raw JSON on GitHub: `https://raw.githubusercontent.com/AllRates-Today/central-bank-exchange-rates/main/data/nbe/latest.json`

## 🔗 Links

- **Website:** [allratestoday.com](https://allratestoday.com)
- [National Bank of Ethiopia rates page](https://allratestoday.com/central-bank-rates-api/nbe/) — live table, publication cadence, FAQ
- [All central bank sources](https://allratestoday.com/central-bank-rates-api/) · [Full list of 141 central banks and 68 tax and customs authorities](https://allratestoday.com/central-bank-rates-api/institutions/) — one API, the same response shape for every source
- [Download central bank rates](https://allratestoday.com/download-central-bank-rates/) — every bank's latest table and history as Excel, CSV or JSON
- [Bank Exchange Rate API](https://allratestoday.com/bank-exchange-rate-api/) — live buy and sell rates from 1,200+ commercial banks in 120+ countries · [npm](https://www.npmjs.com/package/bank-exchange-rates) · [GitHub](https://github.com/AllRates-Today/bank-exchange-rates)
- [Package docs on the site](https://allratestoday.com/docs/sdk/national-bank-of-ethiopia-exchange-rate/) · [ERP integration guides](https://allratestoday.com/docs/integrations/)
- [API documentation](https://allratestoday.com/docs/#central-bank) · [Interactive reference](https://allratestoday.com/api-reference/) · [Methodology](https://allratestoday.com/official-rates-methodology/)
- [Register (Free)](https://allratestoday.com/register) · [Dashboard](https://allratestoday.com/profile) · [Pricing](https://allratestoday.com/pricing/)
- [Status](https://allratestoday.com/status)
- [Postman collection](https://allratestoday.com/postman/)
- [ChatGPT app](https://chatgpt.com/plugins/plugin_asdk_app_6ae1e76098f48191a285ac3f5ab7a83b) — ask ChatGPT for live and official central bank rates
- [OpenAPI reference on Bump.sh](https://bump.sh/allratestoday/doc/allratestoday-api) — also on [SwaggerHub](https://app.swaggerhub.com/apis-docs/allratestoday/allratestoday-exchange-rate-central-bank-rates-api/2.2.0)
- [GitHub](https://github.com/AllRates-Today/national-bank-of-ethiopia-exchange-rate)

## 📜 License

MIT
