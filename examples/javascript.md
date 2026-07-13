# iNaturalist Scraper — JavaScript (apify-client) examples

Call the [iNaturalist Scraper](https://apify.com/logiover/inaturalist-scraper) from Node.js with the official [`apify-client`](https://www.npmjs.com/package/apify-client). These snippets call the hosted Actor — no scraper source code is involved.

## Install

```bash
npm install apify-client
```

## Run and read results

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('logiover/inaturalist-scraper').call({
  mode: 'observations',
  taxonName: 'Panthera leo',
  qualityGrade: 'research',
  maxResults: 500,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(`Fetched ${items.length} observations`);
for (const obs of items) {
  console.log(obs.observedOn, '-', obs.taxonName, '@', obs.placeGuess);
}
```

## Count observations per country using place IDs

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });
const actor = client.actor('logiover/inaturalist-scraper');

const places = { USA: 1, Kenya: 6986, Germany: 7082 };
const results = {};

for (const [name, placeId] of Object.entries(places)) {
  const run = await actor.call({
    mode: 'observations',
    iconicTaxon: 'Aves',
    placeId,
    qualityGrade: 'research',
    maxResults: 1000,
  });
  const { items } = await client.dataset(run.defaultDatasetId).listItems();
  results[name] = items.length;
}

console.table(results);
```

## Resolve a scientific name first, then scrape

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });
const actor = client.actor('logiover/inaturalist-scraper');

// 1) Find the correct scientific name via the taxa catalog
const taxa = await actor.call({ mode: 'taxa', query: 'golden eagle', maxResults: 5 });
const { items: taxon } = await client.dataset(taxa.defaultDatasetId).listItems();
const scientificName = taxon[0]?.taxonName; // e.g. "Aquila chrysaetos"

// 2) Pull observations for it
const run = await actor.call({
  mode: 'observations',
  taxonName: scientificName,
  qualityGrade: 'research',
  maxResults: 1000,
});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(`${items.length} observations of ${scientificName}`);
```

## CommonJS variant

```javascript
const { ApifyClient } = require('apify-client');
const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });
// ...same as above
```
