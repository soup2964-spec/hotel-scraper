# Hotel Scraper

A Clay-powered workflow for building hyper-targeted hotel prospect lists. Scrape real hotel properties from Google Maps, find each property's General Manager on LinkedIn, and enrich their verified business email — all in an automated spreadsheet pipeline.

## What it does

Hotels are physical businesses, so nearly every property is listed on Google Maps with a name, address, phone, and often a website. This project documents how to turn those listings into outreach-ready contacts:

1. **Scrape Google Maps** — Search `"Hotels in [City]"` across your target markets and pull hundreds of real hotel properties per city.
2. **Find the General Manager** — Use Clay's LinkedIn people search to identify the GM at each hotel property (scoped by company domain and city).
3. **Enrich the email** — Run waterfall enrichment (Apollo, Hunter, Dropcontact, etc.) to find and validate each GM's work email.

## How it works

```
Cities  →  Google Maps (Serper)  →  Hotels  →  LinkedIn GM lookup  →  Waterfall email  →  Export
```

The automation runs inside [Clay](https://clay.com), not in this repo. This repository provides the setup guide, city templates, and copy-paste prompts you need to build the pipeline in Clay.

## What's included

| File | Description |
|------|-------------|
| [`WORKFLOW.md`](WORKFLOW.md) | Full step-by-step setup guide with troubleshooting |
| [`cities.csv`](cities.csv) | Starter city list (Houston, Austin, Dallas, Miami, and more) |
| [`clay-prompts.md`](clay-prompts.md) | Ready-to-paste Claygent prompts, filter formulas, and enrichment settings |

## Quick start

1. Create accounts on [Clay](https://clay.com) and [Serper.dev](https://serper.dev).
2. Copy Clay's [Google Maps template](https://www.clay.com/claybooks/turn-google-maps-listings-into-a-target-account-list-with-contacts-and-emails) into your workspace.
3. Connect your Serper API key to the Google Maps columns.
4. Import `cities.csv` (or add your own cities with `Hotels in [City]` search queries).
5. Run the Google Maps scrape, then **Find People at These Companies** with job title `General Manager`.
6. Add **Work Email (Waterfall)** enrichment and export valid emails.

See [`WORKFLOW.md`](WORKFLOW.md) for the complete walkthrough.

## Expected results

| Stage | Typical yield |
|-------|---------------|
| Hotels per city | 200–800 |
| Properties with a website | ~70–85% |
| General Manager found | ~30–60% |
| Verified email on GM match | ~40–70% |

## Prerequisites

- **[Clay](https://clay.com)** — workflow orchestration (free tier available; credits for enrichments)
- **[Serper.dev](https://serper.dev)** — Google Maps API access (2,500 free queries)
- **Email providers** — Apollo, Hunter, Dropcontact, or similar (via Clay waterfall or your own API keys)

## Use cases

- B2B outreach to hotel General Managers
- Building regional hotel prospect lists for sales or partnerships
- Local market research across multiple cities at scale

## License

Documentation and templates are provided as-is for personal and commercial use.
