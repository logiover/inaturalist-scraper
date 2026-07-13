# iNaturalist Scraper — Apify CLI examples

Run the [iNaturalist Scraper](https://apify.com/logiover/inaturalist-scraper) from your terminal with the Apify CLI. These commands call the hosted Actor — no scraper source code is needed.

## Install & log in

```bash
npm install -g apify-cli
apify login   # paste your Apify API token from https://console.apify.com/account/integrations
```

## Search observations by taxon name

```bash
apify call logiover/inaturalist-scraper --input '{
  "mode": "observations",
  "taxonName": "Panthera leo",
  "qualityGrade": "research",
  "maxResults": 500
}'
```

## Observations in a specific country (place ID)

```bash
apify call logiover/inaturalist-scraper --input '{
  "mode": "observations",
  "taxonName": "Aquila chrysaetos",
  "placeId": 1,
  "qualityGrade": "research",
  "maxResults": 1000
}'
```

## Browse the species catalog (taxa mode)

```bash
apify call logiover/inaturalist-scraper --input '{
  "mode": "taxa",
  "query": "Panthera",
  "maxResults": 50
}'
```

## Fetch a single observation by ID

```bash
apify call logiover/inaturalist-scraper --input '{
  "mode": "observationDetail",
  "observationId": 12345678
}'
```

## All birds in a region

```bash
apify call logiover/inaturalist-scraper --input '{
  "mode": "observations",
  "iconicTaxon": "Aves",
  "placeId": 6986,
  "qualityGrade": "research",
  "maxResults": 2000
}'
```

## Save output to a file

```bash
apify call logiover/inaturalist-scraper --input '{"taxonName":"Bombus","maxResults":500}' > bumblebees.json
```

Tip: run `apify call --help` to see all flags.
