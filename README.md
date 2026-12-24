# India market holidays: NSE, BSE, MCX and bank holidays

[![NSE status today](https://marketholidays.in/badge/nse.svg)](https://marketholidays.in/is-market-open-today)

Indian stock market, commodity and bank holidays for code: a GitHub Action, a Python package, CSV files and calendar feeds. The dates come from exchange circulars and the RBI holiday matrix, and are served by the free [marketholidays.in API](https://marketholidays.in/api-docs).

**Contents:** [2027 holidays](#nse-and-bse-trading-holidays-2027) · [Files and feeds](#files-and-feeds) · [API](#api) · [GitHub Action](#github-action) · [Python](#python) · [Sources and limits](#sources-and-limits)

## NSE and BSE trading holidays 2027

10 weekday holidays. NSE and BSE close on the same days.

| Date | Holiday |
|---|---|
| Tue 26 Jan 2027 | Republic Day |
| Wed 10 Mar 2027 | Id-Ul-Fitr (Ramadan Eid) |
| Mon 22 Mar 2027 | Holi |
| Fri 26 Mar 2027 | Good Friday |
| Wed 14 Apr 2027 | Dr. Baba Saheb Ambedkar Jayanti |
| Thu 15 Apr 2027 | Shri Ram Navami |
| Mon 19 Apr 2027 | Shri Mahavir Jayanti |
| Mon 17 May 2027 | Bakri Id |
| Wed 16 Jun 2027 | Muharram |
| Fri 29 Oct 2027 | Diwali Laxmi Pujan (Muhurat trading, timings to be announced) |

Source: NSE circular [NSE/CMTR/78111](https://nsearchives.nseindia.com/content/circulars/CMTR78111.pdf) and BSE notice [20261222-8](https://www.bseindia.com/downloads/UploadDocs/Notices/20261222-8/20261222-8.pdf), both of 22 December 2026. The exchanges can change a date later; the [current list](https://marketholidays.in/nse-holidays) is kept up to date.

## MCX holidays 2027

MCX often closes only its morning session and reopens at 5:00 PM IST.

| Date | Holiday | Morning | Evening |
|---|---|---|---|
| Fri 1 Jan 2027 | New Year Day | Open | Closed |
| Tue 26 Jan 2027 | Republic Day | Closed | Closed |
| Wed 10 Mar 2027 | Id-Ul-Fitr (Ramadan Eid) | Closed | Open |
| Mon 22 Mar 2027 | Holi (2nd day) | Closed | Open |
| Fri 26 Mar 2027 | Good Friday | Closed | Closed |
| Wed 14 Apr 2027 | Dr. Baba Saheb Ambedkar Jayanti | Closed | Open |
| Thu 15 Apr 2027 | Shri Ram Navami | Closed | Open |
| Mon 19 Apr 2027 | Shri Mahavir Jayanti | Closed | Open |
| Mon 17 May 2027 | Bakri Id | Closed | Open |
| Wed 16 Jun 2027 | Muharram | Closed | Open |
| Fri 29 Oct 2027 | Diwali Laxmi Pujan (Muhurat trading, timings to be announced) | Closed | Closed |

Source: MCX circular [MCX/TRD/719/2026](https://www.mcxindia.com/docs/default-source/circulars/english/2026/december/circular-719-2026.pdf).

## Files and feeds

| List | CSV 2026 | CSV 2027 | Calendar feed 2027 |
|---|---|---|---|
| NSE | [CSV](https://marketholidays.in/download/nse-2026.csv) | [CSV](https://marketholidays.in/download/nse-2027.csv) | [ICS](https://marketholidays.in/ical/nse-2027.ics) |
| BSE | [CSV](https://marketholidays.in/download/bse-2026.csv) | [CSV](https://marketholidays.in/download/bse-2027.csv) | [ICS](https://marketholidays.in/ical/bse-2027.ics) |
| MCX | [CSV](https://marketholidays.in/download/mcx-2026.csv) | [CSV](https://marketholidays.in/download/mcx-2027.csv) | [ICS](https://marketholidays.in/ical/mcx-2027.ics) |
| NSE settlement | [CSV](https://marketholidays.in/download/clearing-2026.csv) | [CSV](https://marketholidays.in/download/clearing-2027.csv) | |

Lists for 2023 to 2025 are there too, for backtesting: [2023](https://marketholidays.in/2023), [2024](https://marketholidays.in/2024), [2025](https://marketholidays.in/2025).

Bank holidays differ by city, because RBI publishes a list for each regional office. As of 24 December 2026, RBI has published 2027 lists for 30 of 34 offices; Belapur, Bhopal, Chandigarh and Srinagar are still missing. See [bank holidays by city](https://marketholidays.in/bank-holidays-by-city).

## API

No key needed.

```bash
curl "https://marketholidays.in/api/status"
curl "https://marketholidays.in/api/holidays?year=2027&exchange=nse"
curl "https://marketholidays.in/api/business-days/add?date=2027-01-25&days=2&calendar=nse"
```

The last call returns `2027-01-28`: it skips Republic Day. Please cache responses for at least an hour. [Full API documentation](https://marketholidays.in/api-docs).

Calendars: `nse`, `bse`, `mcx`, `clearing`, `currency`, `bank`, `bank:<city>`. Combine them with commas; a day is a business day only if it is open in all of them.

## GitHub Action

Run a job only on days NSE is open (cron runs on every day, so gate it):

```yaml
name: Fetch prices
on:
  schedule:
    - cron: "45 4 * * 1-5"   # 10:15 IST, Monday to Friday
jobs:
  fetch:
    runs-on: ubuntu-latest
    steps:
      - id: day
        uses: BOZXYZ/india-market-holidays@v1
        with:
          calendar: nse
      - if: steps.day.outputs.is_business_day == 'true'
        run: ./fetch_prices.sh
```

Inputs: `calendar` (required), `date` (default: today in India), `convention` (default `following`), `fail-on-closed` (default `false`).
Outputs: `is_business_day` (`true`/`false`), `adjusted_date`, `days_shifted`, `reason`, `date`.

Move a payment date to the next working day for a city's banks:

```yaml
- id: pay
  uses: BOZXYZ/india-market-holidays@v1
  with: { calendar: "bank:mumbai", date: "2026-11-10", convention: modified_following }
- run: echo "Pay on ${{ steps.pay.outputs.adjusted_date }}"
```

The action needs `curl` and `jq` (both preinstalled on GitHub-hosted runners). If the API cannot answer, for example for a year whose holiday list is not published, the step fails instead of guessing.

## Python

```bash
pip install india-market-holidays
```

```python
import marketholidays as mh

mh.is_business_day("2027-01-26", "nse")       # False (Republic Day)
mh.add_business_days("2027-01-25", 2, "nse")  # date(2027, 1, 28)
```

The package also installs a `marketholidays check` command for cron jobs. See [python/README.md](python/README.md).

## Sources and limits

- Only years with a published official list are served. For any other year the API returns an error instead of guessing.
- Found a wrong date? Open an issue with a link to the circular.
- Confirm anything time-sensitive with your exchange, broker or bank. [Terms](https://marketholidays.in/terms).
- The code is MIT licensed. Not affiliated with NSE, BSE, MCX, RBI or SEBI.
