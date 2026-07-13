# Bulk WHOIS / RDAP Lookup — Domain Registrar, Expiry Dates & Nameservers (No API Key)

[![Run on Apify](https://img.shields.io/badge/Apify-Run%20Actor-00A67E?logo=apify&logoColor=white)](https://apify.com/logiover/bulk-whois-rdap-lookup)
[![No API key](https://img.shields.io/badge/No%20API%20key-required-2ea44f)](https://apify.com/logiover/bulk-whois-rdap-lookup)
[![Pay per result](https://img.shields.io/badge/Pricing-Pay%20per%20result-1C7ED6)](https://apify.com/logiover/bulk-whois-rdap-lookup)
[![Export](https://img.shields.io/badge/Export-JSON%20%7C%20CSV%20%7C%20Excel-F59E0B)](https://apify.com/logiover/bulk-whois-rdap-lookup)

> ### ▶️ [**Run Bulk WHOIS / RDAP Lookup on Apify →**](https://apify.com/logiover/bulk-whois-rdap-lookup)
> Paste a list of domains, get registrar, creation/expiry dates, status, nameservers and registrant org for every one — one clean row per domain. No API key, no signup.

**Look up registration data for thousands of domains in a single run.** This **bulk WHOIS lookup** tool queries the modern **RDAP** protocol (the structured, JSON-based successor to classic WHOIS) for every domain you feed it and returns the **registrar**, **creation / updated / expiry dates**, domain **status**, **nameservers** and **registrant organization** — one flat, export-ready row per domain. Paste a list of domains and get a spreadsheet-ready table back.

This is the unofficial **WHOIS API alternative** and a bulk **domain expiry checker**, **registrar lookup**, **domain age checker** and **nameserver lookup** at scale. **No API key, no signup, no headless browser** — messy input (full URLs, `www.` prefixes, subdomains) is cleaned to the registrable domain automatically. Results export to JSON, CSV, Excel, JSONL or XML.

---

## 🗂️ What you get / Output fields

One flat row per domain — **11 fields**:

| Field | Type | Description |
|-------|------|-------------|
| `domain` | string | The normalized domain that was queried. |
| `registrar` | string | Accredited registrar managing the domain. |
| `createdDate` | string | ISO 8601 registration / creation date. |
| `updatedDate` | string | ISO 8601 date the record was last changed. |
| `expiryDate` | string | ISO 8601 expiration date. |
| `status` | string | Comma-joined EPP status codes (e.g. `clientTransferProhibited`). |
| `nameservers` | string | Comma-joined list of nameserver hostnames. |
| `registrantOrg` | string \| null | Registrant organization when public (often `null` under GDPR redaction). |
| `rdapServer` | string | The authoritative RDAP host that answered the query. |
| `error` | string \| null | Set when no data could be retrieved (e.g. a ccTLD with no RDAP); otherwise `null`. |
| `checkedAt` | string | ISO 8601 timestamp of when the lookup ran. |

## 💡 Use cases

- **Domain investing & drop-catching** — bulk-check expiry dates and statuses across thousands of candidate names to find drops, expiring assets and transfer-locked domains.
- **Expiry monitoring** — feed your whole portfolio and track renewal deadlines from the `expiryDate` column; schedule it weekly so nothing lapses.
- **Lead generation & B2B enrichment** — append `registrar`, `createdDate` and `nameservers` to a list of company domains to infer hosting, tech maturity and how established a business is.
- **Brand protection** — audit who registered look-alike or typo-squat domains and exactly when they were created.
- **Security & due diligence** — freshly registered domains (recent `createdDate`) and unusual nameservers are classic phishing / malware indicators; bulk-screen suspicious lists at scale.
- **Renewal calendars for IT / DevOps** — sort the export by `expiryDate` to build an instant renewal schedule for every domain your org owns.

## 🚀 Quick start — four ways to run

### 1. Apify Console (no code)
Open the Actor, click **Try for free**, and hit **Start** with the default input to look up a sample of well-known domains. Then paste your own list into **Domains** and run again.
▶️ **[Open Bulk WHOIS / RDAP Lookup in Apify Console](https://apify.com/logiover/bulk-whois-rdap-lookup)**

### 2. Apify CLI
```bash
npm install -g apify-cli
apify login
apify call logiover/bulk-whois-rdap-lookup \
  --input='{ "domains": ["google.com", "openai.com", "apify.com"] }'
```

### 3. API / curl (run and get results in one call)
```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~bulk-whois-rdap-lookup/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "domains": ["google.com", "openai.com", "github.com"],
    "maxConcurrency": 10
  }'
```

### 4. apify-client (JavaScript & Python)
```javascript
import { ApifyClient } from 'apify-client';
const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });
const run = await client.actor('logiover/bulk-whois-rdap-lookup').call({
  domains: ['google.com', 'openai.com', 'apify.com'],
});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```
```python
from apify_client import ApifyClient
client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("logiover/bulk-whois-rdap-lookup").call(run_input={
    "domains": ["google.com", "openai.com", "apify.com"],
})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item["domain"], item["registrar"], item["expiryDate"])
```

See the [`examples/`](./examples) folder for fuller CLI, API, JavaScript and Python snippets.

## 📥 Input

All fields are optional — **leave the input empty to run a sample of well-known domains.**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `domains` | array | sample set | List of domain names to look up. Bare domains (`google.com`) are preferred, but full URLs, `www.` prefixes and subdomains are cleaned to the registrable domain automatically; duplicates are removed. |
| `maxConcurrency` | integer | `10` | How many domains to query in parallel (1–50). Higher is faster but may trigger rate limits on some RDAP servers. |
| `proxyConfiguration` | object | Apify Proxy | Proxy settings for the requests. Recommended to spread requests across IPs on large lists. |

> **Throughput vs throttling:** raise `maxConcurrency` for speed; if you start seeing `429`/`5xx` errors, lower it — proxy rotation plus a gentler rate almost always clears it.

## 📤 Output — sample record

```json
{
  "domain": "google.com",
  "registrar": "MarkMonitor Inc.",
  "createdDate": "1997-09-15T04:00:00Z",
  "updatedDate": "2019-09-09T15:39:04Z",
  "expiryDate": "2028-09-14T04:00:00Z",
  "status": "clientDeleteProhibited, clientTransferProhibited, clientUpdateProhibited",
  "nameservers": "ns1.google.com, ns2.google.com, ns3.google.com, ns4.google.com",
  "registrantOrg": null,
  "rdapServer": "rdap.markmonitor.com",
  "error": null,
  "checkedAt": "2026-06-15T12:00:00.000Z"
}
```

Sort the export by `expiryDate` for a renewal calendar, or filter on a recent `createdDate` to surface freshly registered domains. Filter `error` to see which domains had no RDAP service.

> **Note on coverage & GDPR:** all major gTLDs (`.com`, `.net`, `.org`, `.io`, `.dev`, `.app`, …) and most modern registries are fully supported. Some country-code TLDs don't run an RDAP server yet — those return a clean row with `error: "no RDAP data"` instead of failing the run. Since GDPR, most registries redact registrant personal data, so `registrantOrg` is frequently `null` even when everything else is present.

## 🔌 Integrations & automation

- **Schedules** — monitor an entire portfolio's expiry dates weekly, or screen freshly registered domains daily, on Apify.
- **Webhooks** — fire renewal or threat-intel alerts to Slack, a SIEM or your API when a run completes.
- **Google Sheets / Amazon S3 / databases** — push the flat table to a sheet, an S3 bucket or your warehouse via Apify integrations.
- **Zapier · Make · n8n · Pipedream** — connect the Actor into no-code automations for renewal alerts and enrichment pipelines.

## 📦 Export formats

Results are stored in an Apify dataset and export to **JSON, CSV, JSONL, Excel (XLSX) and XML**. One domain = one row, so it drops straight into a spreadsheet or data pipeline.

## ❓ FAQ

### Is this a WHOIS API alternative without a key?
Yes. Instead of paying for a WHOIS/RDAP SaaS API, you get a programmable bulk domain lookup with **no API key and nothing to sign up for**. Call it via the Apify API, schedule it, and pipe the output into your own workflow.

### How do I check domain expiration dates in bulk?
Paste your list of domains into the **Domains** field and run the Actor. Every domain comes back with an `expiryDate` (plus creation and last-updated dates). Sort the CSV/Excel export by `expiryDate` for an instant renewal calendar.

### Can I look up thousands of domains without an API or login?
Yes. There's no WHOIS/RDAP account, key or login required — only an Apify account. The Actor returns a flat table you can export or read via the API.

### What is RDAP and how is it different from WHOIS?
RDAP (Registration Data Access Protocol) is the IETF-standardized successor to WHOIS. It returns structured **JSON over HTTPS** instead of free-form text, so the data is reliable and parseable. Classic WHOIS varies wildly between registries; RDAP is consistent. This Actor queries RDAP and flattens it into simple columns.

### Can I get the registrar for a list of domains?
Yes. Each row includes the accredited `registrar` along with creation, update and expiry dates, status and nameservers — so you can profile a whole portfolio at once. Throughput scales with `maxConcurrency` (up to 50).

### How do I export WHOIS data to CSV or JSON?
Results land in the Apify dataset and download as **JSON, CSV, Excel or JSONL**, or pull them via the REST API. One domain = one row.

### Why do some domains return no data?
RDAP coverage depends on the TLD — some country-code TLDs don't run an RDAP server yet, so those come back with `error: "no RDAP data"`. Separately, GDPR redaction means `registrantOrg` is often `null` even when everything else is present.

### How many domains can I check at once?
Thousands per run. Throughput scales with `maxConcurrency` (default 10, up to 50), and Apify Proxy spreads requests across IPs to reduce throttling.

### How can I detect newly registered domains for phishing screening?
Sort or filter the output by `createdDate` to surface recently registered domains — a classic phishing and malware signal — alongside unusual `nameservers`, across suspicious lists at scale.

### Is it legal to look up WHOIS/RDAP data?
RDAP data is published by registries for public query. This Actor retrieves only that publicly available registration data. You are responsible for using it in compliance with applicable laws (including GDPR) and the registries' terms.

## 🔗 Related actors by logiover

- ▶️ [**Bulk DNS Records Lookup**](https://apify.com/logiover/bulk-dns-records-lookup) — resolve A, AAAA, MX, TXT, NS, CNAME and more for many domains.
- ▶️ [**Certificate Transparency Monitor**](https://apify.com/logiover/certificate-transparency-monitor) — watch CT logs for new certificates and discover subdomains.

👉 Browse all **[logiover actors on Apify Store](https://apify.com/logiover)**.

---

📄 **Documentation only** — this repository contains usage docs and examples. The Actor itself runs on the Apify platform. ▶️ **Run it: <https://apify.com/logiover/bulk-whois-rdap-lookup>**

Licensed under the [MIT License](./LICENSE) · © 2026 logiover
