# Data sources and SEC fair access

> Which SEC EDGAR endpoints this pipeline reads or plans to read, the fair-access rules every request follows, and the existing open-source tools compared before building (input to the access-layer ADR, #18).

This page is a reference, not a decision. Requirements live in [PRD.md](../PRD.md) and capabilities in [features/features.yml](../features/features.yml); a choice between building and adopting is recorded as an ADR in [docs/adr/](adr/).

## Fair-access rules

SEC publishes the rules in [Accessing EDGAR Data](https://www.sec.gov/os/accessing-edgar-data). In short:

- Every request sends a descriptive `User-Agent` with a real contact (an email address or a URL). Here that is `EDGAR_USER_AGENT`, read by `edgar_pipeline.config.user_agent()`, which fails fast when it is unset or has no contact.
- No more than 10 requests per second, counted per client across all processes. `edgar_pipeline.config.MAX_REQUESTS_PER_SECOND` is that ceiling today; #19 proposes a lower configurable default.
- Clients that go over the limit can be blocked for a period (HTTP 403 or 429). Back off and retry later rather than retrying fast.
- Prefer the bulk archives below for large pulls instead of crawling one company at a time.

## Endpoints

| Endpoint | What it returns | Used by |
| --- | --- | --- |
| `https://data.sec.gov/submissions/CIK##########.json` | One company's metadata and recent filings (older filings in paged files listed in `filings.files`) | FR2 / EDGP-002 (`config.submissions_url()`) |
| `https://data.sec.gov/api/xbrl/companyfacts/CIK##########.json` | Every XBRL fact a company has reported | FR3 / EDGP-003 |
| `https://data.sec.gov/api/xbrl/companyconcept/CIK##########/{taxonomy}/{tag}.json` | One concept's history for one company | Optional, for targeted facts |
| `https://data.sec.gov/api/xbrl/frames/{taxonomy}/{tag}/{unit}/{period}.json` | One concept across all companies for one period (for example `CY2025Q4I`) | Optional, cross-company snapshots |
| `https://www.sec.gov/Archives/edgar/daily-index/bulkdata/submissions.zip` | All submissions JSON, rebuilt nightly | FR7 / EDGP-009 (planned) |
| `https://www.sec.gov/Archives/edgar/daily-index/xbrl/companyfacts.zip` | All company facts JSON, rebuilt nightly | FR7 / EDGP-009 (planned) |
| `https://www.sec.gov/Archives/edgar/data/{cik}/{accession}/` | A filing's documents, including the primary document | FR9 / EDGP-011 (planned) |
| `https://efts.sec.gov/LATEST/search-index?q=...` | EDGAR full-text search over filings since 2001 | FR9 / EDGP-011 (planned, optional) |
| `https://www.sec.gov/files/company_tickers.json` | Ticker to CIK map | Lookup helper |

CIKs are zero-padded to 10 digits in the `data.sec.gov` URLs and unpadded in the `Archives` paths. Every endpoint is free and needs no key; the fair-access rules above apply to all of them.

## Comparable open-source tools

| Tool | License | Covers | Notes |
| --- | --- | --- | --- |
| [edgartools](https://github.com/dgunning/edgartools) | MIT | Filings as typed objects, XBRL statements, company facts, full-text search, caching | Python 3.11+. Shared in-process rate limiter (default 9 req/s, `EDGAR_RATE_LIMIT_PER_SEC`), identity from `EDGAR_IDENTITY`. The limiter is per process, so parallel runs must split the budget. |
| [sec-edgar-downloader](https://github.com/jadchaar/sec-edgar-downloader) | MIT | Downloads filing documents by ticker or CIK and form | Documents only; relevant to law-ai filing text. |
| [secedgar](https://github.com/sec-edgar/sec-edgar) | Apache-2.0 | Filing and daily or quarterly index downloads, async | Index and document oriented. |
| SEC bulk archives | Public data | Every company's submissions and facts in two nightly files | No library needed; the cheapest full backfill. |

What this repo adds on top of any of them is the modern-data-stack layer: Dagster assets, dbt models on DuckDB, provenance on every row (FR8 / EDGP-010) and MLflow experiments, feeding fredgar-ai and law-ai.
