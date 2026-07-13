# Bulk WHOIS / RDAP Lookup — REST API / curl examples

Call the [Bulk WHOIS / RDAP Lookup](https://apify.com/logiover/bulk-whois-rdap-lookup) Actor over the Apify REST API. Replace `YOUR_APIFY_TOKEN` with a token from <https://console.apify.com/account/integrations>.

## Run synchronously and get dataset items in one call

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~bulk-whois-rdap-lookup/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "domains": ["google.com", "openai.com", "github.com"],
    "maxConcurrency": 10
  }'
```

## Get results as CSV (renewal calendar)

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~bulk-whois-rdap-lookup/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN&format=csv" \
  -H "Content-Type: application/json" \
  -d '{ "domains": ["apify.com", "vercel.com", "notion.so"] }' \
  -o whois.csv
```

## Start an async run (large domain lists)

```bash
# 1) Start the run
curl -X POST "https://api.apify.com/v2/acts/logiover~bulk-whois-rdap-lookup/runs?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "domains": ["a.com", "b.com", "c.com"], "maxConcurrency": 30 }'
# -> note "id" and "defaultDatasetId"
```

```bash
# 2) Poll status
curl "https://api.apify.com/v2/actor-runs/RUN_ID?token=YOUR_APIFY_TOKEN"
```

```bash
# 3) Fetch items when SUCCEEDED
curl "https://api.apify.com/v2/datasets/DATASET_ID/items?token=YOUR_APIFY_TOKEN&format=json"
```

## Run with the default sample input

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~bulk-whois-rdap-lookup/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" -d '{}'
```

See also: [cli.md](./cli.md) · [javascript.md](./javascript.md) · [python.md](./python.md)
