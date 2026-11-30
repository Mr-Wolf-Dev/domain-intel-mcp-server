# Email Provider Detector (Google Workspace vs Microsoft 365)

> Tech stack, DNS/MX/SPF/DMARC email readiness, public emails, social links and key pages for any company domain, plus a Standby MCP server.

[![Mr-Wolf-Dev/domain-intel-mcp-server MCP server](https://glama.ai/mcp/servers/Mr-Wolf-Dev/domain-intel-mcp-server/badges/score.svg)](https://glama.ai/mcp/servers/Mr-Wolf-Dev/domain-intel-mcp-server)

Enrich **B2B company domains**, detect **website tech stacks**, verify **DNS/MX/SPF/DMARC email readiness**, and extract **public contact emails, social links, and key company pages** — available both as a fast **HTTP & DNS-only Apify Actor** and as a **Standby MCP Server** for AI agents.

Designed for **Pay-Per-Event (PPE)** cost efficiency with **zero headless browsers** and **no proxies required** (runs smoothly on **256 MB RAM**).

---

## Why Use This Email Provider Detector (Google Workspace vs Microsoft 365)?

- **HTTP + Native DNS Only (256 MB RAM):** Zero Playwright/Puppeteer overhead — enriches domains in milliseconds with maximum PPE margin.
- **Email Provider & Deliverability Score (`0–100`):** Resolves live MX, SPF, and DMARC records to detect **Google Workspace**, **Microsoft 365**, **Proton Mail**, **Zoho**, **Fastmail**, **Proofpoint**, **Mimecast**, and disposable domains.
- **Tech Stack Detector:** Identifies **Cloudflare, Vercel, Netlify, Next.js, Nuxt, Webflow, Shopify, WordPress, HubSpot, Intercom, Zendesk, Stripe, Segment, PostHog, Greenhouse, Lever, Ashby**, and more.
- **Lead Enrichment & Contact Discovery:** Extracts public emails (filtering out image/asset false positives), social profiles (LinkedIn, X/Twitter, GitHub, YouTube, Instagram, Facebook), and key pages (`/contact`, `/about`, `/careers`, `/pricing`, `/privacy`, `/blog`).
- **Dual Mode (Batch + Standby MCP):** Connect **n8n**, **Make**, **Claude Desktop**, or **Cursor** directly.

---

## Input Examples (Copy-Paste)

### 1. Enrich Target B2B Accounts
```json
{
  "domains": ["stripe.com", "https://www.openai.com/pricing", "alice@figma.com"],
  "includeDns": true,
  "includeHtmlAnalysis": true,
  "maxItems": 50
}
```

### 2. Fast DNS-Only Email Domain Verification
```json
{
  "domains": ["stripe.com", "mailinator.com"],
  "includeDns": true,
  "includeHtmlAnalysis": false
}
```

---

## Standby MCP Server for AI Agents

Connect **Cursor**, **Claude Desktop**, or any Streamable HTTP MCP client to:

```text
https://mr-wolf-1--domain-intel-mcp-server.apify.actor/mcp
```

### Exposed MCP Tools
- `enrich_domain(domain, includeDns, includeHtmlAnalysis)`
- `batch_enrich_domains(domains, includeDns, includeHtmlAnalysis)`
- `verify_email_domain(domainOrEmail)`

See [`docs/integrations/mcp-clients.md`](./docs/integrations/mcp-clients.md) for client configuration snippets.

---

## Automation Integrations (n8n & Make)

- **n8n workflow template:** [`docs/integrations/n8n-workflow.json`](./docs/integrations/n8n-workflow.json)
- **Make.com scenario blueprint:** [`docs/integrations/make-scenario.json`](./docs/integrations/make-scenario.json)

---

## Output

One dataset item per unique domain (inputs are normalized to the bare domain and deduplicated). Example item for `datadoghq.com` with both checks enabled:

```json
{
  "domain": "datadoghq.com",
  "finalUrl": "https://www.datadoghq.com/",
  "httpStatus": 200,
  "reachable": true,
  "title": "Cloud Monitoring as a Service | Datadog",
  "metaDescription": "See metrics from all of your apps, tools & services in one place with Datadog's cloud monitoring as a service solution. Try it for free.",
  "language": null,
  "techStack": ["AWS CloudFront", "Google Tag Manager"],
  "emails": ["info@datadoghq.com"],
  "socialLinks": { "linkedin": null, "twitter": null, "github": null, "youtube": null, "instagram": null, "facebook": null },
  "keyPages": { "contact": null, "about": null, "careers": null, "pricing": null, "privacy": "https://www.datadoghq.com/legal/privacy/", "blog": null },
  "dns": {
    "domain": "datadoghq.com",
    "hasMx": true,
    "mxRecords": ["aspmx.l.google.com", "alt1.aspmx.l.google.com", "aspmx2.googlemail.com"],
    "emailProvider": "Google Workspace",
    "hasSpf": true,
    "hasDmarc": true,
    "isDisposable": false,
    "deliverabilityScore": 100
  },
  "enrichedAt": "2026-11-29T12:16:01.942Z"
}
```

| Field | Type | Description |
| --- | --- | --- |
| `domain` | string | Normalized bare domain (lowercase, no `www.`). |
| `finalUrl` | string \| null | Homepage URL after redirects (`null` if HTML analysis is off or the fetch failed). |
| `httpStatus` | integer \| null | Homepage HTTP status code. |
| `reachable` | boolean | `true` when the homepage answered with a status below 500. |
| `title` | string \| null | HTML `<title>`. |
| `metaDescription` | string \| null | Meta description. |
| `language` | string \| null | `<html lang>` value. |
| `techStack` | string[] | Technologies detected from headers and HTML (see the list above). |
| `emails` | string[] | Public email addresses found on the homepage (asset and placeholder addresses removed). |
| `socialLinks` | object | `linkedin`, `twitter`, `github`, `youtube`, `instagram`, `facebook` URLs or `null`. |
| `keyPages` | object | `contact`, `about`, `careers`, `pricing`, `privacy`, `blog` URLs or `null`. |
| `dns` | object \| null | `hasMx`, `mxRecords`, `emailProvider`, `hasSpf`, `hasDmarc`, `isDisposable`, `deliverabilityScore` (0-100); `null` when `includeDns` is `false`. |
| `enrichedAt` | string | ISO 8601 timestamp of the enrichment. |

The **Domains Overview** table view in the Console shows the main columns; the full items are available as JSON, CSV or Excel via the dataset API.

---

## Pricing

Pay-Per-Event (PPE): you pay only for what the Actor delivers. Prices in USD, as currently set in the Apify Console:

| Event | When it is charged | Free plan | Bronze | Silver | Gold / Platinum / Diamond |
| --- | --- | --- | --- | --- | --- |
| `domain-enriched` | Once per domain pushed to the dataset (batch mode) | $0.0025 | $0.00225 | $0.002 | $0.00175 |
| `mcp-query` | Once per MCP tool call in Standby mode | $0.005 | $0.0045 | $0.004 | $0.0035 |
| `apify-actor-start` | Once per run, per GB of memory (minimum 1) | $0.00005 | $0.00005 | $0.00005 | $0.00005 |

Higher Apify subscription tiers get the Store discounts shown above automatically. Example: enriching 100 domains on the free plan costs about 100 x $0.0025 + $0.00005 = **$0.25**. Duplicate inputs (for example `stripe.com` and `alice@stripe.com`) count as one domain.

---

## Limitations

- **Domain-level email check, not mailbox verification.** The Actor checks MX, SPF and DMARC records of the domain; it does not connect to the mail server, so it cannot tell whether a specific address such as `alice@stripe.com` exists.
- **Disposable detection uses a short built-in list** (mailinator.com, yopmail.com, guerrillamail.com and a few others), not a full disposable-domain database.
- **Only the homepage is analyzed.** Tech stack, emails, social links and key pages come from `https://<domain>` (first 500 KB of HTML, 10 s timeout, 1 retry); inner pages are not crawled, and content rendered only by JavaScript is not seen.
- **Tech stack detection is signature-based** (about 27 technologies via headers and HTML patterns), so tools loaded later by tag managers may be missed.
- **Unreachable domains are still returned and charged** as one `domain-enriched` item, with `reachable: false` and the DNS result when enabled.
- **An invalid entry in `domains` makes the run fail before any enrichment** (no `domain-enriched` event is charged), with an error that names the bad value; fix or remove it and run again.
- **`maxItems` (max 1,000) caps the number of unique domains**; domains are processed one at a time.

---

## Frequently Asked Questions (FAQ)

**Can I pass full URLs or email addresses instead of bare domains?**
Yes. Inputs such as `https://www.stripe.com/pricing` or `alice@stripe.com` are automatically normalized to `stripe.com` and deduplicated.

**How is `deliverabilityScore` (0–100) calculated?**
Disposable domains or domains without MX records score `0`. Valid domains receive `50` points for MX records, `+25` for SPF (`v=spf1`), and `+25` for DMARC (`v=DMARC1`).

**Does this Actor require proxies or a headless browser?**
No. It uses native Node.js DNS resolution and lightweight HTTP requests via `got-scraping`, keeping memory usage around 256 MB.

---

## Local Development

```bash
npm run typecheck && npm run lint && npm test && npm run build
apify run --purge
```


---

## Related Actors by mr.wolf

- **[ATS Jobs API: Greenhouse, Lever, Ashby, Workable ($4/1K jobs)](https://apify.com/mr.wolf/ats-jobs-mcp-server)** — Spot companies actively hiring before enriching their domains.
- **[EU TED Tenders Scraper & Alerts + MCP](https://apify.com/mr.wolf/eu-tenders-mcp-server)** — Extract and filter active European public procurement notices.
- **[SAM.gov US Federal Contract Opportunities + MCP](https://apify.com/mr.wolf/us-sam-tenders-mcp-server)** — Keyless US federal contract opportunities, NAICS codes, and contracting officer contacts.

---

## Quick REST API Call

```bash
curl -X POST "https://api.apify.com/v2/acts/mr.wolf~domain-intel-mcp-server/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```

## Related HTTP-Only MCP Actors by mr.wolf

All Actors run HTTP-only (< 512 MB RAM, zero headless browsers) with Pay-Per-Event pricing and Streamable HTTP Standby MCP endpoints:

| Actor | Use Case | Apify Store | Source |
| --- | --- | --- | --- |
| **Shopify Store Intel, Apps & Catalog** | Themes, 28+ apps & pixels, BNPL payments, /products.json | [Apify Store](https://apify.com/mr.wolf/shopify-store-intel-mcp-server) | [GitHub](https://github.com/Mr-Wolf-Dev/shopify-store-intel-mcp-server) |
| **EU VAT Validator (VIES) & GLEIF LEI Lookup** | GLEIF LEI parent trees, EU VIES VAT, French SIRENE | [Apify Store](https://apify.com/mr.wolf/global-kyb-entity-mcp-server) | [GitHub](https://github.com/Mr-Wolf-Dev/global-kyb-entity-mcp-server) |
| **FDA Recalls, 510(k) & Clinical Trials** | openFDA recalls, 510(k) clearances, ClinicalTrials.gov v2 | [Apify Store](https://apify.com/mr.wolf/pharma-regulatory-mcp-server) | [GitHub](https://github.com/Mr-Wolf-Dev/pharma-regulatory-mcp-server) |
| **SEC EDGAR Filings & XBRL Financials** | 10-K, 10-Q, 8-K, Form 4 & US-GAAP XBRL metrics | [Apify Store](https://apify.com/mr.wolf/sec-edgar-mcp-server) | [GitHub](https://github.com/Mr-Wolf-Dev/sec-edgar-mcp-server) |
| **Tech & Startup Jobs (4 ATS APIs)** | Greenhouse, Lever, Ashby, SmartRecruiters + hiring signals | [Apify Store](https://apify.com/mr.wolf/ats-jobs-mcp-server) | [GitHub](https://github.com/Mr-Wolf-Dev/ats-jobs-mcp-server) |
| **EU Public Tenders & Grants (TED Europa)** | European procurement notices by CPV, country & budget | [Apify Store](https://apify.com/mr.wolf/eu-tenders-mcp-server) | [GitHub](https://github.com/Mr-Wolf-Dev/eu-tenders-mcp-server) |
| **SAM.gov US Federal Contracts** | Keyless US federal RFPs, NAICS & contracting officers | [Apify Store](https://apify.com/mr.wolf/us-sam-tenders-mcp-server) | [GitHub](https://github.com/Mr-Wolf-Dev/us-sam-tenders-mcp-server) |
