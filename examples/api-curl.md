# iNaturalist Scraper — API & cURL examples

Call the [iNaturalist Scraper](https://apify.com/logiover/inaturalist-scraper) over the Apify REST API. Replace `YOUR_APIFY_TOKEN` with your token from <https://console.apify.com/account/integrations>.

## Run and get dataset items in one request (synchronous)

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~inaturalist-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "mode": "observations",
    "taxonName": "Panthera leo",
    "qualityGrade": "research",
    "maxResults": 500
  }'
```

### Get CSV instead of JSON

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~inaturalist-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN&format=csv" \
  -H "Content-Type: application/json" \
  -d '{ "mode": "observations", "iconicTaxon": "Aves", "placeId": 1, "maxResults": 1000 }' \
  -o birds-usa.csv
```

## Start a run asynchronously (large jobs)

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~inaturalist-scraper/runs?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "mode": "observations",
    "taxonName": "Aquila chrysaetos",
    "qualityGrade": "research",
    "maxResults": 10000
  }'
```

The response contains a run `id` and `defaultDatasetId`.

### Poll the run status

```bash
curl "https://api.apify.com/v2/actor-runs/RUN_ID?token=YOUR_APIFY_TOKEN"
```

### Download the dataset once the run has finished

```bash
curl "https://api.apify.com/v2/datasets/DATASET_ID/items?token=YOUR_APIFY_TOKEN&format=json" -o observations.json
```

Supported `format` values: `json`, `jsonl`, `csv`, `xlsx`, `xml`, `html`.
