# Frisco and Dallas-Fort Worth Small Business Statistics 2026

Original data on how Frisco, Texas businesses show up on Google Maps and how often Google shows an
AI Overview on Frisco searches, plus Census and SBA business counts for the Dallas-Fort Worth metro.
Google checks by [Avant Dallas SEO](https://avantdallasseo.com) on December 15, 2026.

**Full write-up:** https://avantdallasseo.com/dfw-small-business-statistics/

## Headline numbers

| Statistic | Value | Source |
|---|---|---|
| Frisco searches that showed a Google AI Overview | 24 of 24 (100%) | Avant Dallas SEO, Dec. 15, 2026 |
| Average Google rating, Maps top 20 in Frisco | 4.84 stars (median 4.9) | Avant Dallas SEO, 600 results |
| Frisco Maps top-20 results rated 4.5 stars or higher | 94.9% | Avant Dallas SEO, 586 rated results |
| Median reviews held by a top-3 Maps business in Frisco | 166 | Avant Dallas SEO, 90 top-3 spots |
| Top-3 Maps spots held with fewer than 100 reviews | 32 of 90 (35.6%) | Avant Dallas SEO |
| Weakest top-3 spot in a typical Frisco trade | 85 reviews (median across 30 trades) | Avant Dallas SEO |
| Employer businesses in the DFW metro | 189,739 | Census County Business Patterns, 2023 |
| DFW employer businesses with fewer than 10 employees | 71.0% | Census County Business Patterns, 2023 |
| Businesses with no employees in the DFW metro | 936,222 | Census Nonemployer Statistics, 2024 |
| Small businesses in the DFW metro | 988,987 (99.6%) | SBA Office of Advocacy, 2022 data |
| Small businesses in Texas | 3,517,343 (99.8%) | SBA Office of Advocacy, 2022 data |
| Employer businesses in Frisco's four ZIP codes | 7,175 | Census ZIP Code Business Patterns, 2023 |
| DFW businesses that used AI in the past two weeks | 28.5% (standard error 2.68) | Census BTOS, Nov. 16-29, 2026 |
| New U.S. businesses still open after five years | 49.2% | SBA (BLS data), 1994-2022 average |

## Files

| File | Rows | What it holds |
|---|---|---|
| `frisco-google-maps-results-2026.csv` | 600 | Every Maps result checked: trade, position, star rating, review count. No business names. |
| `frisco-google-maps-by-trade-2026.csv` | 30 | One row per trade: average rating, median reviews in the top 20 and top 3, fewest reviews in the top 3 |
| `frisco-ai-overview-checks-2026.csv` | 24 | One row per Google search, with whether an AI Overview showed |
| `dfw-headline-stats-2026.csv` | 16 | The headline numbers, each with its source, date and caveat |
| `dfw-government-stats-2026.csv` | 92 | Every Census and SBA figure pulled, with the exact source file URL, how it was computed and its caveat |

### Columns: `frisco-google-maps-by-trade-2026.csv`

| Column | Meaning |
|---|---|
| `trade` | The search term, run as "[trade] frisco tx" |
| `listings_checked` | Maps results recorded (always 20) |
| `sponsored_skipped` | Sponsored listings at the top of the list, not counted |
| `avg_rating_top20` | Mean star rating of the rated results in the top 20 |
| `median_reviews_top20` | Median review count across the top 20 |
| `median_reviews_top3` | Median review count of the first three Maps results |
| `fewest_reviews_in_top3` | Lowest review count among the first three Maps results |
| `unrated_in_top20` | Results with no rating yet |

## How it was collected

- **Google Maps.** On December 15, 2026, 30 trades were searched in Google Maps as "[trade] frisco tx"
  from a Frisco, TX internet connection (Google placed it in ZIP 75068). The first 20 non-sponsored
  results were recorded by hand from the Maps list: 600 results. Some businesses appear under more
  than one search. "Top 3" means the first three results in the Maps list.
- **AI Overviews.** The same day and connection, 24 searches (8 cost questions, 8 "best" searches,
  8 plain service searches) were run in Google Search. A search counts only when Google's
  "AI Overview" panel was on the page.
- **Government data.** Census County Business Patterns 2023 and ZIP Code Business Patterns 2023,
  Census Nonemployer Statistics 2024, Census Vintage 2025 population estimates, the Census Business
  Trends and Outlook Survey (period 202624, collected November 16-29, 2026), and SBA Office of Advocacy
  reports. All downloaded December 15, 2026 from the bulk files named in `dfw-government-stats-2026.csv`.

## Limits

- One day of Google data, from one location. Google Maps and AI Overviews change often and move with
  the searcher's location.
- Each trade's top-3 numbers rest on three businesses. Read them as a rough guide.
- Top-3 businesses have more reviews than positions 11-20 (median 166 vs 92). That shows the two go
  together. It does not prove reviews cause the higher rank.
- Census business counts count locations (establishments), not companies. County Business Patterns
  covers only businesses with paid employees.
- ZIP 75068 covers part of Frisco but the Census files it under Little Elm, so it is not in the
  Frisco ZIP total.
- The Census BTOS now words its AI question as "Super Intelligence or SI (formerly referred to as
  Artificial Intelligence or AI)". Metro figures have wide margins.
- The SBA survival figures are U.S. averages for 1994-2022, not Texas and not a single year.
- Only averages are published. No individual business is named.

## License

This data is released under **CC BY 4.0**. Reuse it freely, with credit to Avant Dallas SEO and a link
to https://avantdallasseo.com/dfw-small-business-statistics/.

Census, BLS and SBA figures are U.S. government works in the public domain.

## Updates

Last updated December 15, 2026.
