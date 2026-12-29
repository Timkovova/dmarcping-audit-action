# DMARCPing Domain, SEO, SSL & XML Feed Audit — GitHub Action

Catch accidental `robots.txt` staging blocks (`Disallow: /`), broken SSL certificates, HTTP 5xx regressions, missing DMARC/SPF email authentication, broken `sitemap.xml` files, and malformed Google Merchant / YML e-commerce XML feeds **automatically after every deployment**—with zero API keys required.

Powered by [DMARCPing](https://dmarcping.com) ([34 Free Website, SEO, DNS & E-Commerce Tools](https://dmarcping.com/tools) · [Remote MCP Server](https://dmarcping.com/mcp-server)).

## Features

- **Zero API Key Required** — runs in ~2 seconds via DMARCPing's public JSON-RPC endpoint (`https://dmarcping.com/mcp`).
- **Prevents Launch-Day SEO Disasters** — automatically fails the workflow if staging `Disallow: /` was left in `robots.txt` or if your health score drops below `min-score`.
- **E-Commerce & Sitemap Validation** — optionally validates your live `sitemap.xml` and Google Merchant / Shopify / WooCommerce / YML product XML feed on every release.
- **Rich GitHub Step Summary** — writes a clean Markdown report card directly into your GitHub Actions run summary with a link to the full report (`https://dmarcping.com/check/<domain>`).

## Quick Start

```yaml
name: Post-Deploy Site & Feed Audit

on:
  deployment_status:
  workflow_dispatch:

jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
      - name: Run DMARCPing Audit
        uses: Timkovova/dmarcping-audit-action@v1
        with:
          domain: 'my-shop.com'
          min-score: '70'
          fail-on-robots-block: 'true'
          sitemap-url: 'https://my-shop.com/sitemap.xml'
          xml-feed-url: 'https://my-shop.com/google-merchant-feed.xml'
```

## Inputs

| Input | Required | Default | Description |
| :--- | :---: | :---: | :--- |
| `domain` | **Yes** | — | Public domain to audit (e.g. `my-shop.com`) |
| `min-score` | No | `60` | Minimum health score (`0–100`) before failing the workflow |
| `fail-on-robots-block` | No | `true` | Fail if `robots.txt` blocks crawlers (`Disallow: /`) |
| `sitemap-url` | No | `''` | Optional XML Sitemap URL to validate |
| `xml-feed-url` | No | `''` | Optional Google Merchant / YML XML product feed URL to validate |

## Outputs

- `score` — Overall domain health score (`0–100`)
- `grade` — Letter grade (`A+` to `F`)
- `http-code` — HTTP status code
- `ttfb-ms` — Time to First Byte in milliseconds
- `ssl-days-left` — Days remaining on SSL certificate
- `report-url` — Full interactive report URL (`https://dmarcping.com/check/<domain>`)

## Need 24/7 Monitoring Between Deployments?

CI checks catch deploy-time bugs, while [DMARCPing](https://dmarcping.com) monitors your store 24/7 every 2–15 minutes and sends instant **Telegram, WhatsApp, Slack, Discord, Push, and Email** alerts if your site goes down, SSL expires, `gclid`/UTM parameters get stripped, or product XML feed prices/images break.

## License

MIT
