# Google Maps Business Data Scraper (Selenium)

Enriches a list of businesses with the data shown on their Google Maps pages: name, category, rating, address, contact details and more, exported to Excel.

You provide the list of businesses and their Maps links in a spreadsheet; the script visits each link in a headless Chrome browser, parses the place panel, and writes the results out row by row, so a long run can be stopped and resumed without losing progress.

## What it does

- Reads input from `states.xlsx` (columns: Business Name, Google Maps URL, City, State)
- Opens each Maps URL in headless Chrome (Selenium + webdriver-manager, no manual driver install)
- Parses the place page HTML for the business name, category, rating, address, phone and additional fields shown on the panel
- Writes `Google maps Leads.xlsx` incrementally after every successful row, with a timestamped progress log in the console

## Tech stack

- Python 3
- Selenium with webdriver-manager for Chrome automation
- requests-html for HTML parsing (XPath)
- pandas and openpyxl for the Excel input and output

## Requirements

- Python 3.8+
- Google Chrome installed
- An input file named `states.xlsx` with the columns listed above

## Setup

1. Install dependencies:

   ```
   pip install selenium webdriver-manager pandas openpyxl requests-html
   ```

2. Prepare `states.xlsx` in the same folder as the script, with one business per row.

3. Run it:

   ```
   python "Scrape Google maps by selenium.py"
   ```

## Usage

Progress is printed per row (`row number X of Y - successfully got data`). Results land in `Google maps Leads.xlsx` in the same folder and are saved as the run proceeds.

## Tests

No automated tests. Output was verified by spot-checking rows against the live Maps pages.

## Notes

Google Maps markup and class names change frequently, so the XPath selectors may need updating before a new run.
