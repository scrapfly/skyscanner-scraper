<p align="center">
  <a href="https://scrapfly.io/scrapers/skyscanner"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Skyscanner Scraper for Python. Flight search results." width="100%">
  </picture></a>
</p>

# Skyscanner Scraper for Python

Give `scrape_flights` the departure and arrival airports and a travel date to check available itineraries.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-skyscanner) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/skyscanner-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [skyscanner.py](skyscanner.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_flights` | `origin`, `destination`, `departure_date` | `adults`, `cabin_class`, `return_date`, `market_country` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_flights '{"origin": "ORIGIN", "destination": "DESTINATION", "departure_date": "DEPARTURE_DATE"}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

This JSON Schema lists common fields. A page may omit some of them.

### `scrape_flights`

```json
{
  "type": "object",
  "properties": {
    "url": {"type": "string"},
    "origin": {"type": "string"},
    "destination": {"type": "string"},
    "departure_date": {"type": "string"},
    "trip_type": {"type": "string"},
    "market_country": {"type": "string"},
    "flight_count": {"type": "integer"},
    "flights": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "origin": {"type": "string"},
          "destination": {"type": "string"},
          "departure_date": {"type": "string"},
          "trip_type": {"type": "string"},
          "market_country": {"type": "string"},
          "currency": {"type": "string"},
          "carrier": {"type": ["string", "null"]},
          "operated_by": {"type": ["string", "null"]},
          "departure_time": {"type": ["string", "null"]},
          "arrival_time": {"type": ["string", "null"]},
          "duration": {"type": ["string", "null"]},
          "stops": {"type": ["string", "null"]},
          "price": {"type": ["string", "null"]},
          "provider_deal_count": {"type": ["integer", "null"]},
          "captured_at": {"type": "string"}
        }
      }
    }
  }
}
```

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/skyscanner-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
