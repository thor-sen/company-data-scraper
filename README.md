# Company Data Scraper

Scrapes homepage and about page content from a list of company websites, extracts titles, headings, and first paragraphs using BeautifulSoup, validates the scraped data for completeness, and exports structured results to JSON. Built for healthcare company research — the default target list includes HCA Healthcare, Atrium Health, and Virtua Health, plus a fake domain to verify error handling.

## Tech Stack

- **Language:** Python
- **Libraries:** requests, BeautifulSoup4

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
