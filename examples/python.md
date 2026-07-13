# iNaturalist Scraper — Python (apify-client) examples

Call the [iNaturalist Scraper](https://apify.com/logiover/inaturalist-scraper) from Python with the official [`apify-client`](https://pypi.org/project/apify-client/). These snippets call the hosted Actor — no scraper source code is involved.

## Install

```bash
pip install apify-client
```

## Run and read results

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/inaturalist-scraper").call(run_input={
    "mode": "observations",
    "taxonName": "Panthera leo",
    "qualityGrade": "research",
    "maxResults": 500,
})

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item["observedOn"], "-", item["taxonName"], "@", item.get("placeGuess"))
```

## Load into a pandas DataFrame for distribution analysis

```python
import pandas as pd
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/inaturalist-scraper").call(run_input={
    "mode": "observations",
    "taxonName": "Aquila chrysaetos",
    "placeId": 1,
    "qualityGrade": "research",
    "maxResults": 2000,
})

items = client.dataset(run["defaultDatasetId"]).list_items().items
df = pd.DataFrame(items)

# Keep only records with coordinates for mapping
geo = df.dropna(subset=["latitude", "longitude"])
print(f"{len(geo)} georeferenced observations")
print(geo[["latitude", "longitude", "observedOn"]].head())
```

## Export to CSV

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/inaturalist-scraper").call(run_input={
    "mode": "observations",
    "iconicTaxon": "Insecta",
    "placeId": 6986,
    "maxResults": 3000,
})

csv_bytes = client.dataset(run["defaultDatasetId"]).download_items(item_format="csv")
with open("insects_kenya.csv", "wb") as f:
    f.write(csv_bytes)

print("Saved insects_kenya.csv")
```

## Fetch a single observation's detail

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/inaturalist-scraper").call(run_input={
    "mode": "observationDetail",
    "observationId": 12345678,
})

items = client.dataset(run["defaultDatasetId"]).list_items().items
print(items[0] if items else "No record found")
```
