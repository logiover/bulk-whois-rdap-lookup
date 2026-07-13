# Bulk WHOIS / RDAP Lookup — Apify CLI examples

Run the [Bulk WHOIS / RDAP Lookup](https://apify.com/logiover/bulk-whois-rdap-lookup) Actor from your terminal with the Apify CLI. These snippets **call the hosted Actor**.

## Install & log in

```bash
npm install -g apify-cli
apify login   # paste your API token from https://console.apify.com/account/integrations
```

## Run with the default sample (empty input)

```bash
apify call logiover/bulk-whois-rdap-lookup
```

## Portfolio expiry lookup

```bash
apify call logiover/bulk-whois-rdap-lookup --input='{
  "domains": ["google.com", "openai.com", "apify.com", "github.com"],
  "maxConcurrency": 10,
  "proxyConfiguration": { "useApifyProxy": true }
}'
```

## High-throughput run (messy input auto-cleaned)

```bash
apify call logiover/bulk-whois-rdap-lookup --input='{
  "domains": [
    "https://www.stripe.com/pricing",
    "www.cloudflare.com",
    "notion.so",
    "vercel.com"
  ],
  "maxConcurrency": 30,
  "proxyConfiguration": { "useApifyProxy": true }
}'
```

## Gentle rate (avoid RDAP throttling)

```bash
apify call logiover/bulk-whois-rdap-lookup --input='{
  "domains": ["example.com", "example.net", "example.org"],
  "maxConcurrency": 3
}'
```

## Read a domain list from a file

```bash
# input.json holds { "domains": [...] }
apify call logiover/bulk-whois-rdap-lookup --input="$(cat input.json)"
```

## Download the results

```bash
apify datasets get-items DATASET_ID --format csv  > whois.csv
apify datasets get-items DATASET_ID --format json > whois.json
```

See also: [api-curl.md](./api-curl.md) · [javascript.md](./javascript.md) · [python.md](./python.md)
