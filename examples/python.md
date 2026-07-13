# Bulk WHOIS / RDAP Lookup — Python (apify-client) examples

Call the [Bulk WHOIS / RDAP Lookup](https://apify.com/logiover/bulk-whois-rdap-lookup) Actor from Python with the official [`apify-client`](https://pypi.org/project/apify-client/).

## Install

```bash
pip install apify-client
```

## Basic run

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/bulk-whois-rdap-lookup").call(run_input={
    "domains": ["google.com", "openai.com", "apify.com", "github.com"],
    "maxConcurrency": 10,
})

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(f'{item["domain"]} | {item["registrar"]} | expires {item["expiryDate"]}')
```

## Build a renewal calendar (soonest expiry first)

```python
rows = [r for r in client.dataset(run["defaultDatasetId"]).iterate_items() if r.get("expiryDate")]
rows.sort(key=lambda r: r["expiryDate"])
for r in rows:
    print(r["expiryDate"], r["domain"])
```

## Surface freshly registered domains

```python
from datetime import datetime, timedelta, timezone

cutoff = datetime.now(timezone.utc) - timedelta(days=90)
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    created = item.get("createdDate")
    if created and datetime.fromisoformat(created.replace("Z", "+00:00")) > cutoff:
        print("Newly registered:", item["domain"])
```

## Flag domains with no RDAP data

```python
missing = [r["domain"] for r in client.dataset(run["defaultDatasetId"]).iterate_items() if r.get("error")]
print("No RDAP data for:", missing)
```

## Export to CSV with pandas

```python
import pandas as pd

rows = list(client.dataset(run["defaultDatasetId"]).iterate_items())
pd.DataFrame(rows).to_csv("whois.csv", index=False)
```

## Run with the default sample input

```python
run = client.actor("logiover/bulk-whois-rdap-lookup").call()
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

See also: [cli.md](./cli.md) · [api-curl.md](./api-curl.md) · [javascript.md](./javascript.md)
