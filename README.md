# How to Scrape Foundit: Singapore, Malaysia and Hong Kong Job Postings with Salaries, Skills and Full Descriptions (Foundit API)

> **Run it now, no code: [foundit-jobs-scraper on the Apify Store](https://apify.com/bibian/foundit-jobs-scraper)** &nbsp;|&nbsp; $0.002 per job posting ($2.00 per 1,000) &nbsp;|&nbsp; no login, no proxy to set up

Foundit scraper: Singapore, Malaysia & Hong Kong job postings with company, salary when published, skills and full text, as JSON, CSV or Excel, with no login. [Foundit](https://www.foundit.sg) (formerly Monster) lists about 106,000 live postings in Singapore, 19,000 in Malaysia and 5,000 on its Hong Kong site (counts of 23 November 2026). The sites show them as searchable lists, not as a file you can download. This guide shows how to export them as a clean dataset instead of writing a scraper: one row per posting with the employer, the place, the experience range in years, the skills and the industry, the publication date, the pay when the employer publishes it, the apply link and the full description in plain text. It uses a free-to-try Apify Actor, from the console or from code, with no login and nothing to configure. India (foundit.in) is on request only: its bot protection (Akamai) refuses most requests from cloud servers, see the notes below.

Searches this page answers: Foundit scraper, foundit.sg scraper, foundit.my scraper, Foundit API, Singapore job postings dataset, Malaysia job postings data, Singapore salaries by role, how to scrape Foundit, Monster Singapore jobs data, monitor new Singapore jobs daily.

## What you get from the Foundit scraper

- **The newest postings of each site.** With nothing typed in, the run reads the newest postings of the countries you choose (Singapore, Malaysia, Hong Kong), site by site. Add keywords, a place, a posting window, an experience range, or paste a search page of foundit.sg, foundit.my or foundit.hk.
- **Pay when the employer publishes it.** `salaryMin` and `salaryMax` are numbers in the posting's own currency (`SGD`, `MYR`...) and period (`month`), never converted. How many postings carry one changes a lot from day to day: 49 of the 50 newest Singapore postings on 23 November, 7 of 50 on 27 November (the pages of the others say "Not disclosed", checked on four of them). The pay is a number or `null`, never an estimate.
- **Skills, industry and experience as numbers.** `skills` (the employer's skills, then the tools the site recognised), `industry`, `functionalArea`, and the experience range as a label and as `experienceMinYears` / `experienceMaxYears`.
- **Where to apply.** `applyUrl` is the Foundit page, or the originating site when Foundit relays a posting (a company careers page, the Singapore government job portal): 42 of the 50 postings of the sample run point away from Foundit.
- **A daily watch that charges only for what is new.** Tick `onlyNew` and schedule the Actor: each run delivers, and bills, only the postings no earlier run of that search delivered, without even opening the ones it already knows.
- **No personal data.** The recruiter fields of the page are never read; an employer named like a private person is left out; phone numbers, e-mail addresses, named contacts and the registration numbers of recruitment consultants are removed from titles and descriptions.

Export the dataset as JSON, CSV or Excel, or read it through the Apify API. A real sample (five postings from a live run on 27 November 2026, 06:49 UTC, descriptions shortened to 300 characters, no personal data) is in [`sample-output.json`](sample-output.json).

## Output fields

The unified job fields (the same names as the other job scrapers in this series, following schema.org `JobPosting`) come first; the Foundit fields come after them.

| Field | What it is |
|---|---|
| `id`, `sourceId`, `source` | Stable identifier (`foundit:<posting number>`), the posting number (one sequence for all Foundit sites), and the site: `foundit.sg`, `foundit.my`, `foundit.hk` or `foundit.in` |
| `url`, `title` | The posting page (the link to cite) and the title as published |
| `companyName`, `confidentialCompany`, `companyUrl` | The employer, `null` with `true` when it is hidden or named like a private person, and `null` (company pages are not read) |
| `locationLabel`, `city`, `region`, `postalCode`, `country` | The place as the site shows it (`Singapore`), the district or city of the first place when there is one (`Woodlands`), `null` and `null` (the sites publish neither), and the ISO country the posting gives (`SG`, `MY`, `HK`, `TW`, `CN`...) |
| `remote` | `remote`, `hybrid`, `onsite` or `unknown`: only what the posting states (a work-from-home type, "Remote" or "Hybrid" in the title); `unknown` on 49 of the 50 postings of the sample run |
| `employmentType` | `full_time`, `part_time`, `contract`, `freelance`, `internship`, `apprenticeship`, `temporary` or `unknown`, from the site's employment and job types |
| `salaryMin`, `salaryMax`, `salaryCurrency`, `salaryPeriod` | The pay the employer publishes, as numbers, the posting's currency (`SGD`, `MYR`...) and `month`; all `null` when none is published |
| `datePosted`, `validThrough` | Publication time (ISO 8601, UTC) and expiry day |
| `experienceLevel`, `experienceMinYears`, `experienceMaxYears` | The range the site shows (`2 - 4 years`) and its two bounds as numbers |
| `industry`, `skills`, `functionalArea`, `jobType` | The industries, the employer's skills then the tools the site recognised, the function the posting is filed under (`IT`), and the site's job type (`Permanent Job`, `Permanent Job, Work From Home`, `Contract Job`) |
| `applyUrl`, `applicantsCount`, `companyId` | Where to apply, the number of applicants, and the site's company id |
| `latitude`, `longitude`, `locations` | The coordinates and the places the site gives, when it gives any (`null` and an empty list on the sample rows) |
| `searchUrl`, `scrapedAt` | The pasted page the posting came from, `null` otherwise, and the extraction time |
| `description` | The posting as plain text, personal contact data removed; only with `includeDescriptions` on (default) |

Five real rows from the sample run:

| Title | Employer | Place | Experience | Pay | Posted |
|---|---|---|---|---|---|
| Middleware & Data Migration Specialist (SAP Integration Suite / OCI) | Optimum Solutions (Singapore) Pte Ltd. | Singapore | 3 - 8 years | SGD 7,000-10,000 / month | 2026-11-26 |
| Senior React Native / Front-End Engineer | Tech Mahindra Limited | Singapore | 12 - 18 years | SGD 8,000-13,000 / month | 2026-11-26 |
| Senior Technical Customer Program Manager, AI Factory and Software Solutions | Mellanox Technologies | Singapore | 0 - 1 years | not published | 2026-11-26 |
| PAS-X MES Engineer | ITCAN Pte Limited | Singapore | 5 - 15 years | SGD 5,000-13,000 / month | 2026-11-26 |
| AI and Machine Learning Analyst | Ascendion Engineering Solutions Singapore Pte. Ltd | Singapore | 4 - 6 years | SGD 4,500-7,800 / month | 2026-11-26 |

## Use cases

- **Benchmark Singapore and Malaysia pay.** Monthly pay ranges by role, employer and years of experience, as numbers, from the postings that publish one.
- **Watch who hires.** Which employers and recruitment agencies post in Singapore, Kuala Lumpur, Penang or Taipei, for which roles and with how many years of experience.
- **Map skills to roles.** Each posting carries the skills the employer asked for, plus the industry and the functional area, ready for demand-by-skill counts.
- **Feed a job alert or an aggregator.** A stable `id`, the exact publication time (`datePosted`) and the apply link (`applyUrl`) on every row, and `onlyNew` so each scheduled run only pays for fresh postings.
- **Copy a page from the site.** Run a search on foundit.sg, foundit.my or foundit.hk, copy the address bar into **Search URLs** and get the postings that search lists.

## Input

| Field | What it does |
|---|---|
| `countries` | The Foundit sites to read, in this order: `SG` (foundit.sg), `MY` (foundit.my), `HK` (foundit.hk, whose postings are mostly for Taiwan and Hong Kong, some for China and a few for Singapore: `country` says which) and `IN` (foundit.in, on request, see the notes). Default `["SG", "MY", "HK"]`; the form is pre-filled with `["SG"]`. The newest postings are taken site by site, so to reach Malaysia or Hong Kong choose them alone, or ask for more postings than Singapore publishes in a day. |
| `searchUrls` | Search pages of a Foundit site: `foundit.sg/search/data-analyst-jobs-in-singapore`, or the interactive `foundit.sg/srp/results?query=data+analyst&locations=Singapore`. The keywords, place, freshness and experience range of the address are applied; paging parameters are ignored. A pasted address keeps its own site. A posting page, a candidate page or another site is refused. |
| `keywords` | A list of job titles or skills (`["data analyst"]`), one search per entry and per country. The site's own search looks at the title, the skills and the text. |
| `locations` | A list of places (`["Singapore"]`, `["Kuala Lumpur"]`, `["Penang"]`), one search per entry, combined with every keyword and country. Empty means the whole country. |
| `postedWithinDays` | `any`, `1` (24 hours), `3`, `7`, `15` or `30` days. It applies to every search, pasted addresses included. |
| `minExperienceYears`, `maxExperienceYears` | Keep the postings whose experience range overlaps yours (`2` and `5`). Postings that state no range are kept. |
| `maxItems` | The run stops once this many postings are saved, all countries together (default 50, at most 20,000). |
| `onlyNew` | For scheduled runs: skip postings an earlier run of this same search already delivered, without opening them. The memory is a key-value store in your own Apify account. |
| `includeDescriptions` | Add the full description as plain text (default on). The page that holds it is read in any case, so this only trims the size of each row. |

The fields make a search of their own when you fill them in; they do not narrow a pasted address (except `postedWithinDays` and the experience range). Leave `searchUrls`, `keywords` and `locations` empty to read the newest postings of the chosen countries.

Ready-to-copy inputs. The searches below were run on the Apify cloud on 28 November 2026 (00:42 UTC) with `maxItems` lowered to 10 and nothing else changed (`onlyNew` included). All three returned 10 postings, in 31, 14 and 13 seconds, for $0.0225 each at the free-plan price.

Data analysts in Singapore, posted in the last week, with 2 to 5 years of experience (7 of the 10 postings published a pay in `SGD`):

```json
{
  "countries": ["SG"],
  "keywords": ["data analyst"],
  "postedWithinDays": "7",
  "minExperienceYears": 2,
  "maxExperienceYears": 5,
  "maxItems": 100
}
```

A wider export: the 100 newest Malaysian postings (Malaysia publishes far fewer postings a day than Singapore, so 100 reach back several days; 2 of the 10 postings of the test run published a pay, in `MYR`):

```json
{
  "countries": ["MY"],
  "maxItems": 100
}
```

A daily watch on the newest Singapore postings, charged only for what is new (set it on a daily schedule; Singapore published about 300 postings a day on 23 November, so 500 is a safety cap):

```json
{
  "countries": ["SG"],
  "onlyNew": true,
  "maxItems": 500
}
```

Exactly the newest Singapore postings (this is the pre-filled input of the Actor, and the run behind [`sample-output.json`](sample-output.json): 50 postings, 57 seconds):

```json
{
  "countries": ["SG"],
  "maxItems": 50
}
```

## Three ways to use it

### 1. Apify console, no code

1. Open [the Actor page](https://apify.com/bibian/foundit-jobs-scraper) and click **Try for free** (a free Apify account is enough). The form is already filled with Singapore and 50 postings, no filter, which reads the newest postings of the site.
2. Add keywords and places, an experience range or a posting window, choose other countries, or paste a Foundit search address, then click **Start**.
3. When the run finishes, open the **Output** tab, then **Export** as CSV, Excel or JSON.
4. For a daily watch, open **Schedules**, create a daily schedule for the Actor, and tick **Only new results**.

### 2. Apify API with JavaScript

Nothing to install: Node 18 or later has `fetch`.

```bash
export APIFY_TOKEN="your token from Apify console, Settings, Integrations"
node examples/run.js
```

```js
// Minimal example: run the foundit-jobs-scraper Actor on the Apify API and print five job postings.
// Usage: APIFY_TOKEN=... node run.js   (Node 18 or later, no dependency: it uses the built-in fetch)
const token = process.env.APIFY_TOKEN;
if (!token) {
    console.error('Set the APIFY_TOKEN environment variable first.');
    process.exit(1);
}

const API = 'https://api.apify.com/v2';
const ACTOR = 'bibian~foundit-jobs-scraper'; // the API writes owner~name
const headers = { Authorization: `Bearer ${token}`, 'Content-Type': 'application/json' };

// Data analyst postings in Singapore. Five postings keep this test quick and cheap: raise maxItems for a real export.
const input = {
    countries: ['SG'],
    keywords: ['data analyst'],
    maxItems: 5,
};

async function api(path, options = {}) {
    const response = await fetch(`${API}${path}`, { headers, ...options });
    if (!response.ok) {
        throw new Error(`Apify API answered ${response.status} for ${path}: ${(await response.text()).slice(0, 200)}`);
    }
    return response.json();
}

async function main() {
    // 1024 MB is enough for this Actor and keeps the start fee low.
    let { data: run } = await api(`/acts/${ACTOR}/runs?memory=1024`, { method: 'POST', body: JSON.stringify(input) });
    console.log(`Run ${run.id} started`);

    // The API holds each of these requests for up to 60 seconds while the run is going.
    const finished = ['SUCCEEDED', 'FAILED', 'ABORTED', 'TIMED-OUT'];
    while (!finished.includes(run.status)) {
        ({ data: run } = await api(`/actor-runs/${run.id}?waitForFinish=60`));
    }
    if (run.status !== 'SUCCEEDED') {
        throw new Error(`Run ${run.id} ended with status ${run.status}`);
    }

    const jobs = await api(`/datasets/${run.defaultDatasetId}/items?clean=true&limit=5`);
    console.log(`${jobs.length} job postings`);
    for (const job of jobs) {
        const pay = job.salaryMin
            ? `${job.salaryMin}-${job.salaryMax ?? '?'} ${job.salaryCurrency}/${job.salaryPeriod}`
            : 'pay not stated';
        console.log(`${job.title} | ${job.companyName ?? 'confidential'} | ${job.locationLabel} | ${job.country} | ${job.experienceLevel} | ${pay} | ${job.datePosted?.slice(0, 10)}`);
    }
}

main().catch((error) => {
    console.error(error.message);
    process.exit(1);
});
```

The same file is [`examples/run.js`](examples/run.js). If you prefer a client library, the official `apify-client` package does the start and the wait in one call.

### 3. Apify API with Python

```bash
pip install requests
export APIFY_TOKEN="your token from Apify console, Settings, Integrations"
python examples/run.py
```

```python
"""Minimal example: run the foundit-jobs-scraper Actor on the Apify API and print five job postings.

Usage: APIFY_TOKEN=... python run.py   (pip install requests)
"""
import os
import sys

import requests

token = os.environ.get("APIFY_TOKEN")
if not token:
    sys.exit("Set the APIFY_TOKEN environment variable first.")

API = "https://api.apify.com/v2"
ACTOR = "bibian~foundit-jobs-scraper"  # the API writes owner~name
HEADERS = {"Authorization": f"Bearer {token}"}

# Job titles hold characters the Windows console code page cannot print: write UTF-8.
sys.stdout.reconfigure(encoding="utf-8")

# Data analyst postings in Singapore. Five postings keep this test quick and cheap: raise maxItems for a real export.
run_input = {
    "countries": ["SG"],
    "keywords": ["data analyst"],
    "maxItems": 5,
}


def api(path, **kwargs):
    response = requests.request(headers=HEADERS, url=f"{API}{path}", timeout=90, **kwargs)
    response.raise_for_status()
    return response.json()


# 1024 MB is enough for this Actor and keeps the start fee low.
run = api(f"/acts/{ACTOR}/runs?memory=1024", method="POST", json=run_input)["data"]
print(f"Run {run['id']} started")

# The API holds each of these requests for up to 60 seconds while the run is going.
while run["status"] not in ("SUCCEEDED", "FAILED", "ABORTED", "TIMED-OUT"):
    run = api(f"/actor-runs/{run['id']}?waitForFinish=60", method="GET")["data"]
if run["status"] != "SUCCEEDED":
    sys.exit(f"Run {run['id']} ended with status {run['status']}")

jobs = api(f"/datasets/{run['defaultDatasetId']}/items?clean=true&limit=5", method="GET")
print(f"{len(jobs)} job postings")
for job in jobs:
    if job.get("salaryMin"):
        pay = f"{job['salaryMin']}-{job.get('salaryMax') or '?'} {job['salaryCurrency']}/{job['salaryPeriod']}"
    else:
        pay = "pay not stated"
    posted = (job.get("datePosted") or "")[:10]
    print(f"{job['title']} | {job.get('companyName') or 'confidential'} | {job.get('locationLabel')} | {job.get('country')} | {job.get('experienceLevel')} | {pay} | {posted}")
```

The same file is [`examples/run.py`](examples/run.py). Never put your token in the code: read it from the `APIFY_TOKEN` environment variable as above. On Windows, the file switches the console output to UTF-8, because some posting titles hold characters its default code page cannot print.

## Pricing

Pay per result: **$0.002 per job posting** ($2.00 per 1,000 postings), plus a start fee of $0.0025 per GB of run memory, with no monthly subscription. These are the free-plan prices; paid Apify plans get lower ones (the Store page shows the lowest tier, from $1.60 per 1,000). A run that saves 100 postings costs about $0.20 plus the start fee. The Actor's default memory is 4 GB, which counts four start events ($0.01) when you start it from the console without changing it; the API examples above ask for 1 GB, one start event, and the test runs used 97 MB at most. Apify's free plan includes monthly credits, enough to try it. Prices are those the Apify API returned when this guide was written (28 November 2026); the [Store page](https://apify.com/bibian/foundit-jobs-scraper) is the reference.

## Limits and honest notes

- **Speed.** About one posting per second, because the Actor reads each posting page at one request per second: the pre-filled run (50 postings with descriptions) took 57 seconds, and 1,000 postings take about 17 minutes. A keyword or place search first reads the site's result pages, which took 31 seconds for the 10 data analysts above.
- **Pay swings from day to day.** The 50 newest Singapore postings carried a pay on 49 of them on 23 November and on 7 on 27 November (5 in `SGD`, 2 in `INR`: a duplicated posting of an employer that states its pay in rupees). The pages of the others say "Not disclosed" (checked on four of them), and the Actor reports exactly that, as `null`. Malaysian postings were 10 of 10 with a pay in `MYR` in a run on 27 November (06:52 UTC) and 2 of 10 in the run above, 18 hours later. Do not plan on a fixed share.
- **A `0 - 1 years` label can mean "no range".** 42 of the 50 postings of the sample run carry `0 - 1 years`, including senior roles, so on the newest postings treat that label as "not stated" rather than "fresher". The experience filter keeps postings that state no range, as documented.
- **Hong Kong is mostly not Hong Kong.** foundit.hk lists postings for Hong Kong, Taiwan, some for mainland China and a few for Singapore: a test run of 10 on 27 November returned 8 `HK`, 1 `TW` and 1 `SG`, none with a pay. Filter on `country` when you need one of them.
- **India is on request, and not reliable.** foundit.in sits behind Akamai bot protection that refuses most requests coming from cloud servers, residential IPs included: the Actor's own tests of 22 and 23 November ended with a "blocked" error after a few postings, or none. In tests on 27 and 28 November, runs of 3 and of 10 postings worked (the 10 took 24 seconds, 3 of them with a pay in `INR`). It is left out of the default countries; add `IN` to try, and expect some runs to stop early with the postings already saved kept.
- **No other Foundit site.** foundit.ph forbids robots in its robots.txt and is not read; the other sites of the brand are not covered.
- **A place search returns what the site lists for that place.** The Kuala Lumpur data analyst search of the test run (`"locations": ["Kuala Lumpur"]`, Malaysia, 10 postings in 17 seconds) returned 2 postings in `Kuala Lumpur, Malaysia`, 2 in nearby towns and 6 that list `Malaysia` only. Filter on `locationLabel` when you need the place alone.
- **`datePosted` is the date the site shows.** The sites refresh some old postings, so a posting can be listed for months; `postedWithinDays` works on this date.
- **Postings relayed from other sites.** 42 of the 50 postings of the sample run had an `applyUrl` on another site: 21 on a Shopee careers site, 3 on a careers site of the Singapore government (`gov.sg`), the rest on company careers pages (Workday and others).
- **`companyUrl` is always `null`** and `remote` is `unknown` on almost every posting: most postings state nothing.
- **Contact data is removed on a best-effort basis.** Employment agencies end their adverts with a licence number and the registration number of the consultant who wrote them: the Actor keeps the agency's licence number and removes the consultant's name and registration number, with the sentence that holds a phone number, a messaging link or a personal e-mail address. The five rows of the sample were checked by hand and by pattern, and hold none.
- **Polite by design.** At most one request per second, `Retry-After` respected, and no private path of the sites (candidate pages, `/middleware/`) is ever read.
- This is an unofficial tool, not affiliated with Foundit. Check the rules that apply to your use of the data, for example Singapore's and Malaysia's personal data protection acts and the GDPR.

## FAQ

**Do I need an account, cookies or a proxy for Foundit?**
No. The Actor reads publicly visible pages only and picks its own proxy when a site refuses a plain request.

**Does it cover India (foundit.in)?**
Only on request, and not reliably: the site refuses most requests from cloud servers. Add `IN` to `countries` to try; see the notes above.

**Can I paste a search from the site?**
Yes: `foundit.sg/search/data-analyst-jobs-in-singapore` or `foundit.sg/srp/results?query=data+analyst&locations=Singapore`, and the same on foundit.my and foundit.hk. A posting page or another site is refused.

**How do I get only new postings every day?**
Tick `onlyNew` and schedule the Actor daily. Each run reads the newest postings and delivers, and charges, only what no earlier run of the same search already delivered.

**Why is `salaryMin` empty?**
The posting carries no pay: the site writes "Not disclosed". The Actor never estimates one.

**Why does a posting from months ago appear?**
The sites keep some postings alive and refresh them. Use `postedWithinDays` to keep the recent ones only.

**Why do I get Taiwanese postings from the Hong Kong site?**
foundit.hk is the site of the brand for Hong Kong, Taiwan and part of China; `country` says where the job is.

**Can I export to Excel or a database?**
Yes: JSON, CSV, Excel and XML downloads, the Apify API, or integrations such as Google Sheets, webhooks and Zapier.

## Related Actors

- [Shine.com Scraper: India Jobs, Salary & Skills](https://apify.com/bibian/shine-jobs-scraper): the Indian job board, salary in lakh per year as numbers.
- [Naukrigulf Scraper: Gulf Jobs and Salaries](https://apify.com/bibian/naukrigulf-jobs-scraper): job postings from the UAE, Saudi Arabia, Qatar, Kuwait, Oman and Bahrain.
- [Asia Pacific Jobs Scraper · AU, NZ & Singapore](https://apify.com/bibian/asia-pacific-jobs-scraper): Australian, New Zealand and Singapore boards in one run.

## Feedback

Need another board, filter or field? Open an issue in the Issues tab of the Actor on Apify and say what you need: requests are read, and the most asked ones are built next.
