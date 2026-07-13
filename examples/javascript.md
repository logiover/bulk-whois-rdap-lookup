# Bulk WHOIS / RDAP Lookup — JavaScript (apify-client) examples

Call the [Bulk WHOIS / RDAP Lookup](https://apify.com/logiover/bulk-whois-rdap-lookup) Actor from Node.js with the official [`apify-client`](https://www.npmjs.com/package/apify-client).

## Install

```bash
npm install apify-client
```

## Basic run

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('logiover/bulk-whois-rdap-lookup').call({
  domains: ['google.com', 'openai.com', 'apify.com', 'github.com'],
  maxConcurrency: 10,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
for (const row of items) {
  console.log(`${row.domain} | ${row.registrar} | expires ${row.expiryDate}`);
}
```

## Build a renewal calendar (soonest expiry first)

```javascript
const { items } = await client.dataset(run.defaultDatasetId).listItems();
const upcoming = items
  .filter((r) => r.expiryDate)
  .sort((a, b) => new Date(a.expiryDate) - new Date(b.expiryDate));
console.log(upcoming.map((r) => `${r.expiryDate}  ${r.domain}`).join('\n'));
```

## Surface freshly registered domains

```javascript
const cutoff = new Date(Date.now() - 90 * 24 * 3600 * 1000); // last 90 days
const fresh = items.filter((r) => r.createdDate && new Date(r.createdDate) > cutoff);
console.log('Newly registered:', fresh.map((r) => r.domain));
```

## Flag domains with no RDAP data

```javascript
const missing = items.filter((r) => r.error);
console.log('No RDAP data for:', missing.map((r) => r.domain));
```

## Run with the default sample input

```javascript
const run = await client.actor('logiover/bulk-whois-rdap-lookup').call();
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

See also: [cli.md](./cli.md) · [api-curl.md](./api-curl.md) · [python.md](./python.md)
