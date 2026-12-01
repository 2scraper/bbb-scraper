# BBB Scraper — Better Business Bureau Listings, Grades and Complaints in Python

[![release](https://img.shields.io/github/v/release/2scraper/bbb-scraper)](https://github.com/2scraper/bbb-scraper/releases)
[![tests](https://github.com/2scraper/bbb-scraper/actions/workflows/tests.yml/badge.svg)](https://github.com/2scraper/bbb-scraper/actions/workflows/tests.yml)
[![canary](https://github.com/2scraper/bbb-scraper/actions/workflows/canary.yml/badge.svg)](https://github.com/2scraper/bbb-scraper/actions/workflows/canary.yml)
![python](https://img.shields.io/badge/python-3.9%20%7C%203.12-blue)
[![licence](https://img.shields.io/badge/licence-MIT-green)](LICENSE)
![engines](https://img.shields.io/badge/engines-playwright%20%7C%20selenium%20%7C%20pyppeteer-lightgrey)
![listings run without an account](https://img.shields.io/badge/search%20%26%20category-no%20account%20needed-brightgreen)

**BBB scraper** — an open-source (MIT) Python tool that reads Better Business Bureau (bbb.org) search and category listings and business profiles and writes name, address, phone numbers, BBB letter grade, accreditation and, on a profile, complaint counts to JSON or CSV. Measured on 2026-09-16 from a datacenter VPS, search and category listings needed no account, key or proxy, because they come from BBB's own JSON endpoint. Use it to build a business directory dataset or compare two runs with `diff_runs.py`.

Scrapes business listings and business profiles from the **Better Business
Bureau** ([bbb.org](https://www.bbb.org)) — name, address, phone numbers, BBB
letter grade, accreditation, categories, coordinates, and on a profile the
accreditation date, years in business and complaint counts.

Three engines (Playwright, Selenium, pyppeteer) plus a browserless client for
2Captcha's Scraper API. One row schema, one exit-code contract, one sidecar.

---

## Example output

A search row from `sample_output.json`:

```json
{
  "source": "bbb.org",
  "scraped_at": "2026-09-16T12:10:03.339804+00:00",
  "url": "https://www.bbb.org/us/ny/hampton-bays/profile/restaurants/1-north-steakhouse-0121-184362",
  "sku": "0121_184362_223774",
  "title": "1 North Steakhouse",
  "business_id": "184362",
  "address_id": "223774",
  "bbb_id": "0121",
  "bbb_office": "BBB Serving Metropolitan New York",
  "rating_grade": "A+",
  "rating_score": 100.0,
  "is_accredited": false,
  "category": "Restaurants",
  "category_id": "50544-000",
  "categories": [
    "Restaurants"
  ],
  "address": "322 West Montauk Highway",
  "city": "Hampton Bays",
  "state": "NY",
  "postal_code": "11946-3525",
  "country": "USA",
  "latitude": 40.87,
  "longitude": -72.52,
  "service_areas": null,
  "has_service_area": false,
  "phone": [
    "(631) 594-3419"
  ],
  "logo_url": null,
  "local_profile_url": null,
  "leave_review_url": "https://www.bbb.org/us/ny/hampton-bays/profile/restaurants/1-north-steakhouse-0121-184362/leave-a-review",
  "request_quote_url": null,
  "is_charity": false,
  "charity_seal": false,
  "accredited_charity": false,
  "out_of_business": null,
  "website": null,
  "description": null,
  "fax": null,
  "accredited_since": null,
  "bbb_file_opened": null,
  "business_started": null,
  "years_in_business": null,
  "entity_type": null,
  "reviews_total": null,
  "review_stars_avg": null,
  "complaints_total": null,
  "complaints_3y": null,
  "complaints_12m": null,
  "rating_reasons": null,
  "is_multi_location": null,
  "page": 1,
  "position": 2,
  "mode": "search",
  "sort": "a-z",
  "data_source": "api"
}
```

Full sample: [sample_output.json](sample_output.json) · 10 rows, 53 columns, collected 2026-09-16 (`--mode search`, `--sort a-z`, from BBB's JSON endpoint). A business BBB has not graded has `rating_grade` and `rating_score` set to `null`, not zero; the profile columns (`website` to `is_multi_location`) are filled only by `--mode profile`.

## Requirements and access

| | |
|---|---|
| Runtime | Python 3.9 or newer (the offline suite runs on 3.9 and 3.12 in CI); Playwright with its Chromium (primary); Selenium or pyppeteer as alternatives — install exactly one engine per virtualenv |
| Coverage | bbb.org in the US and Canada (`--country USA` or `CAN`): search and category listings — name, address, phone numbers, BBB letter grade, accreditation, categories, coordinates — and, with `--mode profile`, a business profile's accreditation date, years in business and complaint counts. BBB serves at most 15 pages of 15 per query. See [Coverage and limitations](#coverage-and-limitations) |
| Required for the documented scenario (listings) | **Nothing.** No account, key, proxy or `.env`: listings come from BBB's own JSON endpoint, which is not behind Cloudflare |
| Required for `--mode profile` | A residential exit or a Scraping Browser API endpoint. Profile pages are Cloudflare-gated, and a datacentre address got HTTP 403 on them (2026-09-16) |
| Optional: a residential proxy | `--proxy` / `--proxy-file` (`BBB_PROXY`): what makes `--mode profile` work from your own browser |
| Optional: 2Captcha Scraping Browser API | `--cdp-endpoint` (`BBB_CDP_ENDPOINT`): a remote browser, so you run none; every live profile measurement in this README went through it. One live connection per profile, so `--concurrency` is refused with it |
| Optional: 2Captcha Scraper API | `scraper_api_client.py`: one HTTP request per page, no local browser, built for `--mode profile`; it needs `--cdp-url`. Measured 2026-09-16 at $0.0005 per profile |
| Optional: fingerprint | `--fingerprint`: a consistent device identity for a local browser; ignored with `--cdp-endpoint` |
| Captcha solving | Not needed for listings. On a profile, the Scraping Browser's own auto-solve clears BBB's challenge; a hard block carries no captcha and needs another exit. This repository's local `--twocaptcha-key` solver does not clear BBB's profile challenge — see [What the 2Captcha products buy, and when](#what-the-2captcha-products-buy-and-when) |
| Measured | Listings: 2026-12-01 at commit `4c6cb2d`, a Hetzner datacentre address, no account, key or proxy; first on 2026-09-16 from a datacentre VPS. Profiles: 2026-09-16, through a Scraping Browser session. See [Verification](#verification) |

## Quick start

```bash
git clone https://github.com/2scraper/bbb-scraper.git
cd bbb-scraper
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt -r requirements-playwright.txt
playwright install chromium

python3 playwright_scraper.py --text restaurants --location "New York, NY" --pages 1
```

No account, no key, no proxy, no `.env`. One page is 15 businesses; BBB
serves up to `--pages 15`.

It writes three files to the current directory (`--out` names them):

* `bbb_businesses.json` and `bbb_businesses.csv` — one row per business at
  a location;
* `bbb_businesses.meta.json` — `status`, `stop_reason`, and how much of the
  query BBB will serve: `total_results`, `pages_available`,
  `capped_by_site`, `reachable_max`.

If the run does not end with exit 0:

* **exit 3, blocked** — BBB's Cloudflare gate refused the page. Listings do
  not go through it; a profile does, so use a residential exit or
  `--cdp-endpoint` (see [Requirements and access](#requirements-and-access)).
* **exit 4, zero businesses** — the query matched nothing.
* **exit 5 or 6, not obtained or partial** — 5: nothing was obtained (a
  remote API error, a navigation timeout, a dead proxy, a page that could
  not be read, or a URL BBB answers with its own 404); 6: some pages came
  back and some did not. See [Exit codes](#exit-codes).

Setup, `.env` and exit codes for the whole family:
[How to run the 2scraper scrapers](https://2captcha.com/h/how-to-run-2scraper-open-source-scrapers).

## Coverage and limitations

- **15 pages of 15 per query, at most 225 rows**, however many businesses
  match. A run can be `status: complete` and still a sample; the
  `.meta.json` sets `capped_by_site`. Narrow the query (`--state NY`) to go
  deeper. See [A complete run can still be a 1.2% sample](#2-a-complete-run-can-still-be-a-12-sample).
- **The default order is A–Z**, not BBB's "Best Match", which placed
  accredited businesses first; `--sort best-match` reproduces what a
  visitor sees.
- **An ungraded business has no grade**, not a zero (`null`).
- **US and Canada only** (`--country USA` or `CAN`).
- **Business profiles need a residential exit or the Scraping Browser
  API**; listings need neither. The weekly profile check has not reached the
  site since 2026-10-16 (see [Verification](#verification)).
- **No named individuals**: the officers BBB lists for a business are not
  collected. See [Legal](#legal).

These are the site's behaviour, not bugs; each is measured under
[Four things about BBB that will look like bugs](#four-things-about-bbb-that-will-look-like-bugs).

## Examples

- [BBB scraper on 2scraper.com](https://2scraper.com/scrapers/bbb-scraper/) — what it collects, requirements and related scrapers on one page.
- [How to run the 2scraper scrapers: setup, proxies, exit codes and access modes](https://2captcha.com/h/how-to-run-2scraper-open-source-scrapers) — installation, `.env`, `.meta.json` for the whole family.
<!-- guide link when published -->

Commands for a category listing, a business profile and Canada are under
[Run](#run).

## Verification

| Date, commit | Check | Conditions | Result |
|---|---|---|---|
| 2026-12-01, `4c6cb2d` | Quick start install | a fresh virtualenv, Python 3.13, `requirements.txt` + `requirements-playwright.txt` (Playwright 1.65.2) | installs; every flag in the Quick start command is in `--help` |
| 2026-12-01, `4c6cb2d` | Quick start, as written above | headless Playwright, no account, key, proxy or `.env`, one Hetzner datacentre address | **15 rows**, `status: complete`, exit 0; BBB reported 15,631 matches for the query, of which it serves 225 (`capped_by_site: true`); the same 53 columns in the same order as `sample_output.json` |
| 2026-12-01, `4c6cb2d` | Offline suite | `smoke_test.py`, `.github/ci_checks.py` and `pytest`, core requirements only | passed |
| 2026-09-16 | Listings and profiles, live | a datacentre VPS (netcup), and a Scraping Browser session for profiles | listings: a two-page run with no `.env` gave 30 rows, `complete`; the same query on the three browser engines gave the same `sku`s. A profile: HTTP 403 direct, parsed in full through the Scraping Browser |
| 2026-10-15 to 2026-11-30 | [Canary](https://github.com/2scraper/bbb-scraper/actions/workflows/canary.yml), weekly | `listing`: a GitHub runner, no secrets, three pages. `profile`: needs a `BBB_CDP_ENDPOINT` secret | `listing` green on every run, 45 rows on each of the last three. `profile` red since 2026-10-16: the repository has no `BBB_CDP_ENDPOINT` secret, so the job stops before it reaches the site — the profile path has not been checked since |

## Start with the part most scrapers bury

**You do not need an account, a key or a proxy to read BBB's listings.**

BBB's own front end renders search and category pages out of a JSON endpoint,
and that endpoint is not behind Cloudflare. Measured **2026-09-16** from a
datacenter VPS in Nuremberg (netcup, AS197540) — an address that gets HTTP
**403 on every HTML page on the site**:

```
GET https://www.bbb.org/api/search?find_country=USA&find_text=restaurants
    &find_loc=New%20York%2C%20NY&page=1     ->  HTTP 200, 57 KB of JSON
```

Fifteen complete business records, richer than the rendered tile. A two-page
run from that machine with no `.env` at all returned **30 rows,
`status: complete`**.

What the 2Captcha products actually buy here is **`--mode profile`**. A
business profile page IS Cloudflare-gated, and there is no endpoint for it —
`/api/businessprofile`, `/api/profile`, `/api/orgs`, `/api/reviews` and
`/api/complaints` all return BBB's 404 page — so the rendered page is the only
route to accreditation dates, complaint counts and the rest.

| | listings (`search`, `category`) | profiles (`profile`) |
|---|---|---|
| Cloudflare | **not gated** | gated, HTTP 403 |
| needs a key | no | no |
| needs a residential exit | **no** | **yes** |
| measured from a datacenter IP | 200, 30 rows, complete | 403 |

---

## Install

```bash
git clone https://github.com/2scraper/bbb-scraper.git
cd bbb-scraper
pip install -r requirements.txt -r requirements-playwright.txt
playwright install chromium
```

**Install exactly one engine.** The three declare mutually unsatisfiable pins
— playwright and pyppeteer disagree on `pyee`, pyppeteer and selenium on
`urllib3` — so `pip check` reports a conflict if you install more than one.
Use a virtualenv per engine if you need several.

## Run

```bash
# a keyword search, three pages
python playwright_scraper.py --text restaurants --location "New York, NY" --pages 3

# a category listing
python playwright_scraper.py --mode category \
    --url "https://www.bbb.org/us/category/restaurants" --pages 3

# one business profile (this is the one that needs a residential exit)
python playwright_scraper.py --mode profile \
    --url "https://www.bbb.org/us/ny/bronx/profile/cleaning-services/proclean-maintenance-systems-inc-0121-134716"

# Canada
python playwright_scraper.py --country CAN --text plumbers --location "Toronto, ON"
```

Output: `bbb_businesses.json`, `bbb_businesses.csv` and a
`bbb_businesses.meta.json` sidecar describing the run. See
[`sample_output.json`](sample_output.json) — 10 rows, 53 columns, cut from a
real run.

---

## Four things about BBB that will look like bugs

Each of these is the site, not the scraper, and each is measured.

### 1. "Best Match" is not a relevance ordering — it is an accredited placement

BBB's own default sort returned **15 of 15 BBB Accredited businesses** on
every page tried, and for `find_text=restaurants` returned cleaning services,
hotel management and home improvement — **not one restaurant**. The same query
under A-Z returned **0 of 15 accredited** and real name-matched restaurants.

So **this scraper defaults to `--sort a-z`**, which is the one place it
deliberately disagrees with the site. A-Z is also the only ordering that is
stable between runs, which is what a multi-page run needs. Pass
`--sort best-match` to reproduce what a visitor sees.

`sort` is a **column**, not just a sidecar field, because it changes *which*
businesses are in the file rather than only their order.

### 2. A complete run can still be a 1.2% sample

BBB caps **every** query at **15 pages of 15** — 225 rows — however many it
matched. One measured search reported `totalResults: 19016` against
`totalPages: 15`. A category listing reported 234,844.

The run is genuinely `status: complete`: it fetched everything BBB will serve
for that query. The sidecar says both numbers and sets `capped_by_site`, so a
consumer can tell "complete" from "exhaustive":

```json
{"status": "complete", "total_results": 19016, "pages_available": 15,
 "capped_by_site": true, "reachable_max": 225}
```

To go deeper, narrow the query: `--state NY` cut a 19,016-result search to
6,693, and each slice gets its own 15 pages.

Asking for page 16 answers **HTTP 500**, not an empty page — so the scraper
plans against `totalPages` and never asks for it.

### 3. An unrated business is not rated zero

BBB returns `rating: ""` with `ratingScore: 0.0` for a business it has not
graded — **7 of 105** measured. Written through, that zero drags every average
a consumer computes, so both `rating_grade` and `rating_score` are **null**.

The two columns are one rating in two notations. Measured over those 105 rows:

```
A+  >= 97.0      A  94.0-95.9      A-  92.9-93.8      B-  80.0
```

There is no `rating` column, because the rest of this repo family fills that
with a 0-to-5 float off a star widget and 100.0 there would mean something
else entirely.

### 4. One business can appear twice, and both rows are real

`sku` is `{bbbId}_{businessId}_{addressId}` and identifies a business **at a
location**. "AV Brad Construction LLC" came back twice on one page of fifteen:
same `businessId`, two `addressId`s, two real locations. Dedupe on `sku`;
`businessId` legitimately repeats.

A profile row rebuilds the same `sku`, so a profile run **joins** a listing
run. (BBB's profile object states its own id as `0_209366`, with a literal
zero where the listing writes the bbbId — a row keyed on that would never have
matched anything.)

---

## Engines

| | |
|---|---|
| `playwright_scraper.py` | **Primary.** The only one with `--concurrency`. Authenticates a proxy and a remote CDP endpoint. |
| `selenium_scraper.py` | Drives the Chrome you already have. **Cannot authenticate a proxy or a remote CDP endpoint** (`debuggerAddress` is a bare `host:port`), so it refuses a credentialled `--cdp-endpoint` with exit 2 — which makes it the wrong engine for `--mode profile` and a perfectly good one for the two listing modes, which need no credentials. |
| `puppeteer_scraper.py` | pyppeteer is effectively unmaintained and its own README points at Playwright. It downloads its **own Chromium**, which failed to launch on the development machine (`Browser closed unexpectedly`) — pass `--chromium-path` to point at another one. |
| `scraper_api_client.py` | One HTTP request per page via the 2Captcha Scraper API, no local browser. Built for `--mode profile`. **`--cdp-url` is required**: measured 2026-09-16, the same profile URL came back 403 plain and **200 with the profile parsing in full** when routed through a Scraping Browser session, at $0.0005. |

**All three browser engines produce the same rows.** Measured on three live
runs of the identical query on 2026-09-16: Playwright and Selenium were
**byte-identical** ignoring `scraped_at`; pyppeteer returned the identical 30
`sku`s with two of them swapped — both "11400 Inc", one business at two
addresses. BBB's A-Z ordering does not break a tie between two locations of
one business deterministically, so **`position` describes one fetch, not the
directory**. The `sku` set is stable, which is what `diff_runs.py` keys on.

---

## What the 2Captcha products buy, and when

One key, four separately-billed products
([2captcha.com](https://2captcha.com)):

* **A residential proxy** (`--proxy`, `--proxy-file`) — the thing that makes
  `--mode profile` work. BBB refuses a datacenter address: measured on the
  development VPS, the same profile URL was refused **identically on six
  consecutive polls over 30 seconds, byte for byte**, headless and headful,
  bundled Chromium and real Chrome alike. No amount of browser patching
  changes an ASN.
* **The Scraping Browser API** (`--cdp-endpoint`) — a remote browser, so you
  run none. This is what every live profile measurement in this README was
  taken through. One live connection per `pid`, which is why `--concurrency`
  is refused with it.
* **Captcha solving** — and it matters *which* product clears BBB's gate,
  because the two are billed separately. BBB refuses in two shapes:

  | | title | what clears it |
  |---|---|---|
  | Managed Challenge | `Just a moment...` | a real Turnstile widget — cleared by `Captcha.setAutoSolve` over `--cdp-endpoint` |
  | Hard block | `You have been blocked \| Better Business Bureau®` | nothing: no widget, no sitekey. A different exit is the only answer |

  Both are HTTP 403 and both wear BBB's own branding, so the scrapers tell
  them apart structurally. `--solve-captcha when-blocked` is the default and
  the `blocked` state never spends.

  **`--twocaptcha-key` alone does not clear the Managed Challenge here.** The
  local solver in `captcha_solver.py` builds `RecaptchaV2Task`,
  `RecaptchaV2TaskProxyless` and `RecaptchaV3TaskProxyless`, and **this repo
  does not implement `TurnstileTaskProxyless`** — nor the init script that
  captures `sitekey`, `action`, `cData` and `chlPageData` from Cloudflare's
  one call to `turnstile.render()`, which is the only way to obtain them
  (they appear nowhere in the served HTML). That is a gap in this repo and
  not in the product: 2Captcha solves Turnstile, and `foodpanda-scraper` in
  this family does exactly this. It is not implemented here because of where
  the gate actually is: the listing path — which is what this scraper is
  mostly for — is not behind Cloudflare at all, and the profile path, which
  is, already needs a Scraping Browser session to be reachable (measured
  2026-09-16: the same profile URL returned 403 direct and 200 in full
  through one). On that path `Captcha.setAutoSolve` clears the challenge
  inside the browser before a local solver would get a turn. The reCAPTCHA machinery is kept as a DETECTOR:
  which challenge a visitor meets depends on the exit and on what the address
  has been doing, and a narrow detector is how a challenge gets reported as
  an empty page months later.
* **Fingerprints** (`--fingerprint`) — a consistent device identity for a
  local browser. Ignored with `--cdp-endpoint`, which brings its own.

Nothing here integrates a competitor.

---

## Exit codes

| | |
|---|---|
| 0 | rows written |
| 1 | crash |
| 2 | bad usage |
| 3 | blocked — Cloudflare, distinct from an empty result |
| 4 | zero businesses — the query matched nothing |
| 5 | nothing was obtained — a remote API error (the Scraping Browser or Scraper API), a navigation timeout, a dead proxy, a page that could not be read, or a URL BBB answers with its own 404 |
| 6 | partial — some pages came back and some did not |

**A run that finds nothing writes nothing**, so a failure never replaces last
night's good output with `[]`. `--allow-empty` is the opt-out.

---

## Configuration

Credentials live in `.env` next to the scripts, never on a command line — a
secret in `argv` is readable by anything that can run `ps`. Copy
[`.env.example`](.env.example) and fill in what you use; `python3 env_config.py`
prints what was picked up **without printing secrets**.

Precedence: explicit flag → exported environment variable → `.env` → default.

---

## Tests

```bash
python3 smoke_test.py          # offline checks, no network, no engine needed
python3 smoke_test.py -v       # every check as it passes
pytest                          # the same suite, one test
```

The suite runs with no engine library installed and records every skip. CI
installs each engine in its own virtualenv and fails if that engine's group
reports one, because "skipped, engine absent" reads identically to a real
import error.

The [canary](.github/workflows/canary.yml) runs a real 3-page listing weekly (Mondays) —
**with no secrets**, because the listing path needs none, which is also what
keeps that claim honest. The profile half runs on the same schedule through a Scraping Browser
session, and fails, naming the secret, when no
`BBB_CDP_ENDPOINT` secret is set.

---

## Legal

This reads **public pages** on bbb.org: search results, category listings and
business profiles — the same pages a visitor sees, at a visitor's pace.

It does not read anything behind a login, and it deliberately does **not**
collect the named individuals BBB lists as a business's officers. There is no
column for them: republishing a named person's details is a separate act from
the site showing them on its own page.

Rate limits, terms of service and the legality of scraping in your
jurisdiction are your responsibility as the operator. `--delay` defaults to 2
seconds; leave it there unless you have a reason.

MIT licensed. Not affiliated with or endorsed by the Better Business Bureau.

## FAQ

### Does BBB have a public API?

This repository does not use one. Listings come from the JSON endpoint
BBB's own front end renders search and category pages from
(`/api/search`); a business profile has no such endpoint —
`/api/businessprofile`, `/api/profile` and similar names return BBB's 404
page — so profiles are read from the rendered page.

### Is there a BBB scraper API?

No hosted API: this is a command-line tool you run yourself, and one command
writes the rows to JSON or CSV with a `.meta.json` file beside them that
records whether the run completed. To run it on a schedule, put the
[Quick start](#quick-start) command in cron or a CI job.

### Do I need a key or a proxy?

Not for listings. A two-page search from a datacenter VPS with no `.env`
returned 30 rows on 2026-09-16, the Quick start returned 15 rows from a
Hetzner server with no key or proxy on 2026-12-01, and the weekly canary
reads three pages with no secrets. A business profile (`--mode profile`)
needs a residential exit or a Scraping Browser API endpoint.

### Is it legal to scrape bbb.org?

This is not legal advice. Scraping public pages is permitted in many
jurisdictions, but bbb.org's terms of service, copyright and data-protection
law differ between countries, and you are responsible for your use as the
operator. The tool reads public search, category and profile pages without
logging in and does not collect the named individuals BBB lists as a
business's officers. Keep `--delay` at its 2-second default and do not
collect personal data without a lawful basis.

### Why does BBB block headless browsers or datacenter IPs?

Business profile pages are behind Cloudflare, and on 2026-09-16 a
datacenter address was refused the same way on six polls in a row, headless
and headful, bundled Chromium and real Chrome alike — the address decided
it, not the browser. Listings are not: the JSON endpoint they come from is
not behind Cloudflare, and the same datacenter address read it with HTTP
200. A refusal is reported as blocked (exit 3), never as an empty result.

### How do I run the BBB scraper on a server?

For listings, exactly as in the [Quick start](#quick-start): headless is the
default, and no display, key, proxy or `.env` is needed; the canary runs a
three-page listing weekly on a GitHub runner that way. For profiles, put a
Scraping Browser API endpoint in `BBB_CDP_ENDPOINT` in `.env` and use the
Playwright engine (Selenium cannot authenticate it). Branch on the exit code
and on `status` and `capped_by_site` in the `.meta.json`.

### What fields does the scraper return?

53 columns, in the same order in JSON and CSV: the business and its
location (`sku`, `title`, `business_id`, `address_id`, `address`, `city`,
`state`, `postal_code`, `country`, `latitude`, `longitude`, `phone`), its
BBB grade (`rating_grade`, `rating_score`), `is_accredited`, `category` and
`categories`; a profile adds `accredited_since`, `years_in_business`,
`reviews_total`, `complaints_total` and more; every row records `page`,
`position`, `mode` and `sort`. See [Example output](#example-output).

### How often does it break when bbb.org changes?

The canary's listing job reads three pages from a GitHub runner every week
with no secrets; it was green on every run from 2026-10-15 to 2026-11-30.
Its profile job has not reached the site since 2026-10-16, because the
repository has no `BBB_CDP_ENDPOINT` secret. Fixes are recorded in
[CHANGELOG.md](CHANGELOG.md).

## Related scrapers

Same CLI conventions, same output contract (one row per item, JSON or CSV, a `.meta.json` sidecar and shared exit codes):

- [Flippa scraper](https://github.com/2scraper/flippa-scraper) — Online businesses for sale on Flippa
- [G2 scraper](https://github.com/2scraper/g2-scraper) — Categories, product pages and pricing pages
- [Google Play scraper](https://github.com/2scraper/googleplay-scraper) — Apps, installs, rating histograms and unbounded reviews…
- [Just Join IT scraper](https://github.com/2scraper/justjoin-scraper) — Polish IT job offers with real salaries, seniority, skill…
- [Mercor scraper](https://github.com/2scraper/mercor-scraper) — AI-talent marketplace: contract roles, rates, eligibility…
- [Wellfound scraper](https://github.com/2scraper/wellfound-scraper) — Startup jobs from Wellfound with salary and equity ranges…

All scrapers: [github.com/2scraper](https://github.com/2scraper) · Need another site? [Open a request](https://github.com/2scraper/.github/issues/new?title=%5BScraper%20request%5D%20)
