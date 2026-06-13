# Annual Report Scraper

> Async concurrent scraper that crawls company websites up to 3 levels deep to locate and extract annual report URLs, with intelligent PDF detection and multilingual keyword matching (English, German, French).

![Python](https://img.shields.io/badge/Python-3.9+-blue) ![aiohttp](https://img.shields.io/badge/async-aiohttp-green) ![BeautifulSoup](https://img.shields.io/badge/parsing-BeautifulSoup4-orange) ![Pandas](https://img.shields.io/badge/data-Pandas-yellow)

---

## What it does

Takes a spreadsheet of company websites and automatically finds their latest annual report (2025) by crawling each site concurrently. Handles multi-level navigation, filters out quarterly/interim reports, prefers PDF links over HTML pages, and outputs results to Excel.

---

## Pipeline

```
Input Excel (company names + websites)
        ↓
aiohttp async session (MAX_CONCURRENT = 5, semaphore-controlled)
        ↓
Level 1 — fetch homepage HTML
        ↓
find_relevant_links() — extract investor/financial/report links
        ↓
Level 2 — follow IR section links
        ↓
Level 3 — follow nested links if needed
        ↓
extract_2025_report() — keyword + year pattern matching
        ↓
pick_best_match() — prefer PDF over HTML
        ↓
Output Excel (Company, Website, Report URL, Status)
```

---

## Key Features

- **3-level deep crawling** — follows homepage → IR section → nested pages automatically
- **Async concurrency** — `asyncio.gather` with `asyncio.Semaphore` controls rate limiting to prevent bans
- **Multilingual keyword matching** — detects annual reports in English (`annual report`), German (`Geschäftsbericht`, `Jahresbericht`), and French (`rapport annuel`)
- **Smart year filtering** — regex patterns match 2025, FY25, AR25, 2024-25 and reject pure 2024 or interim reports
- **PDF preference** — `pick_best_match()` scores PDF links above HTML report pages
- **Exclusion filters** — automatically skips quarterly, interim, presentation, and conference call documents
- **Rate limiting** — 0.5 second delay per request prevents server bans

---

## Technical Decisions

- **aiohttp over requests** — async HTTP gives ~10x throughput improvement when processing hundreds of companies vs sequential requests
- **Semaphore-based concurrency** — `MAX_CONCURRENT = 5` is configurable; prevents overwhelming target servers
- **Regex over string matching for year detection** — handles edge cases like `2024/25`, `FY25`, `AR-25` that simple string search misses
- **urljoin for URL resolution** — correctly handles relative paths (`/annual-report`) and absolute paths (`https://...`) uniformly

---

## Stack

| Component | Tool |
|---|---|
| Language | Python 3.9+ |
| HTTP | aiohttp (async) |
| Parsing | BeautifulSoup4 |
| Data | Pandas, openpyxl |
| Concurrency | asyncio, Semaphore |

---

## Setup

```bash
git clone https://github.com/aathi1/annual-report-scraper
cd annual-report-scraper
pip install -r requirements.txt
```

Prepare input file `sample.xlsx` with columns:
```
Long Name | Country (website URL) | Report Date
```

Run:
```bash
python ar_check_async.py
```

Output saved to `output_results.xlsx`.

---

## Configuration

```python
INPUT_FILE      = "sample.xlsx"
OUTPUT_FILE     = "output_results.xlsx"
MAX_CONCURRENT  = 5      # parallel requests
TIMEOUT         = 10     # seconds per request

KEYWORDS = [
    "annual report", "annualreport",
    "geschäftsbericht", "jahresbericht",
    "rapport annuel"
]
```

---

## Sample Output

| Company | Website | Report URL | Status |
|---|---|---|---|
| Example AG | https://example.com | https://example.com/ar2025.pdf | 2025 Report Found |
| Sample GmbH | https://sample.de | — | Not Found |

---

## Author

**Aathithyan Venkatesh** — [GitHub](https://github.com/aathi1) · [LinkedIn](https://linkedin.com/in/aathi101)
