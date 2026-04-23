# Company Data Scraper

Scrapes homepage and about page content from a list of company websites, extracts titles, headings, and first paragraphs using BeautifulSoup, validates the scraped data for completeness, and exports structured results to JSON. Built for healthcare company research — the default target list includes HCA Healthcare, Atrium Health, and Virtua Health, plus a fake domain to verify error handling.

## Tech Stack

- **Language:** Python
- **Libraries:** requests, BeautifulSoup4

## Key Design Decisions

**BeautifulSoup over a headless browser.** BeautifulSoup parses static HTML. Headless browsers like Playwright or Selenium render JavaScript-heavy sites but are slower, more brittle, and require more infrastructure. For the static health system sites scraped here, BeautifulSoup was sufficient. If the target list included single-page apps or sites that only render content client-side, a headless browser would be the right call.

**Scraping as a learning exercise, not the production enrichment path.** This scraper demonstrates BeautifulSoup mechanics and HTML validation logic. It is not the production enrichment path. That's the lead-enrichment-pipeline, which uses People Data Labs for structured firmographic data. Scraping makes sense for unstructured content that doesn't exist in firmographic APIs (press releases, mission statements, specific program descriptions), but for structured data like employee count and revenue, APIs are faster, cleaner, and more reliable.

**Validation thresholds chosen as minimum viable content checks.** The 5-character title minimum and 20-character paragraph minimum filter out pages that scraped successfully but returned empty or malformed content. These are heuristics: tight enough to catch nulls and single-character junk, loose enough to accept short legitimate content. In production, validation should be tuned to the specific sites being scraped and monitored for false-failure rates.

**Hardcoded company list as demo scope.** The target list is hardcoded to a handful of health systems for demonstration. In production, the list would come from the CRM (all accounts in a given segment) or from a target account list managed by sales leadership.

## How to Run

**1. Install dependencies:**

```bash
pip install -r requirements.txt
```

**2. Run the scraper:**

```bash
python web_scraper.py
```

Output is saved to `multi_domain_scrape_data.json`.

**3. To scrape different companies**, edit the `companies` list in `web_scraper.py` with the target homepage and about page URLs.

## Validation Rules

Each scraped company is checked for data quality:

- Homepage and about page titles must be at least 5 characters
- Paragraphs must be at least 20 characters
- If all fields are None, the scrape is flagged as failed

Validation issues are printed during the run and included in the JSON output.

## Planned Extensions

- Accept the company list from a config file or CLI arguments instead of hardcoding in the script
- Add User-Agent headers and request delays to be a better web citizen
- Extract additional structured data (leadership team, locations, service lines)
- Integrate with the enrichment pipeline to supplement HubSpot company records
- Add retry logic for transient network failures
# company-data-scraper
