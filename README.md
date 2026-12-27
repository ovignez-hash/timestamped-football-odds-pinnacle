# ⚽ Big 6 Europe Football Opening & Closing Odds — Pinnacle + 4 Books (free sample)

**Free sample: 20 matches out of 46,401, in the same 142 columns as the full file.**

The full file: 46,401 football matches from the top two divisions of England, Spain, Italy, Germany, France and Portugal, August 2016 to November 30, 2026. Opening and closing odds of Pinnacle (from September 2018), Bet365 (the whole period), Unibet (from April 2017), Betsson (from July 2022) and Betfair (from November 2023). One row per match: 1X2, Over/Under goals and Asian handicap, plus the half-time markets of Bet365, each price with the time it was recorded (UTC), next to the score.

⚽ **[→ Get the full dataset on Whop](https://whop.com/oliviersportsdata/timestamped-football-odds-pinnacle/?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=whop_readme_top)** · also on [Gumroad](https://sportsdataolivier.gumroad.com/l/uooqdc?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=readme_top) — monthly updates available

🎯 **Only need one league?** Each one is also sold on its own: [Premier League](https://whop.com/oliviersportsdata/premier-league-opening-closing-odds-pinnacle-4-books-2020-2026/?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=one_premier_league_top) · [La Liga](https://whop.com/oliviersportsdata/la-liga-opening-closing-odds-pinnacle-4-books-2020-2026/?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=one_la_liga_top) · [Serie A](https://whop.com/oliviersportsdata/serie-a-opening-closing-odds-pinnacle-4-books-2020-2026/?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=one_serie_a_top) · [Bundesliga](https://whop.com/oliviersportsdata/bundesliga-opening-closing-odds-pinnacle-4-books-2020-2026/?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=one_bundesliga_top) · [Ligue 1](https://whop.com/oliviersportsdata/ligue-1-opening-closing-odds-pinnacle-4-books/?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=one_ligue_1_top) · [Liga Portugal](https://whop.com/oliviersportsdata/liga-portugal-opening-closing-odds-pinnacle-4-books-2020-2026/?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=one_liga_portugal_top), and their second divisions, in [the table below](#one-competition-at-a-time).

---

## What's in this sample

| File | Content |
|---|---|
| `opening_closing_sample/Big6_Opening_Closing_Odds_Sample.csv` | 20 matches, 142 columns, UTF-8 with BOM |
| `opening_closing_sample/Big6_Opening_Closing_Odds_Sample.xlsx` | The same rows in Excel, typed |

12 last-matchday games of 2025/26, one per league, 3 play-offs (two settled in extra time, one on penalties) and 5 games of September 15, 2026.

```python
import pandas as pd
df = pd.read_csv("opening_closing_sample/Big6_Opening_Closing_Odds_Sample.csv", dtype={"Match_ID": str})
```

## The full file

|  |  |
|---|---|
| Matches | 46,401 |
| Competitions | 12 leagues, 6 countries |
| Prices | 2,218,620, decimal, each with its time (UTC) |
| Columns | 142 |
| Format | One CSV, one Excel workbook per competition, README, list of the fixtures left out |

- England: Premier League (3,892) and Championship (5,725)
- Spain: La Liga (3,923) and Segunda División (4,813)
- Italy: Serie A (3,916) and Serie B (4,150)
- Germany: Bundesliga (3,170) and 2. Bundesliga (3,170)
- France: Ligue 1 (3,575) and Ligue 2 (3,636)
- Portugal: Primeira Liga (3,156) and Liga Portugal 2 (3,275)

## One competition at a time

These competitions are also sold on their own: one file for the match odds, another for the corners and cards. Monthly updates are available for each file.

| Competition | Opening & closing odds | Corners & cards odds |
|---|---|---|
| Premier League | [Whop](https://whop.com/oliviersportsdata/premier-league-opening-closing-odds-pinnacle-4-books-2020-2026/?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=one_premier_league_whop) · [Gumroad](https://sportsdataolivier.gumroad.com/l/babwgu?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=one_premier_league_gumroad) | [Whop](https://whop.com/oliviersportsdata/premier-league-corners-cards-odds-pinnacle-2021-2026/?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=corners_premier_league_whop) · [Gumroad](https://sportsdataolivier.gumroad.com/l/whqoqv?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=corners_premier_league_gumroad) |
| Championship | [Whop](https://whop.com/oliviersportsdata/championship-opening-closing-odds-pinnacle-4-books-2020-2026/?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=one_championship_whop) · [Gumroad](https://sportsdataolivier.gumroad.com/l/stvaez?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=one_championship_gumroad) | [Whop](https://whop.com/oliviersportsdata/championship-corners-cards-odds-pinnacle-2021-2026/?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=corners_championship_whop) · [Gumroad](https://sportsdataolivier.gumroad.com/l/wisczk?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=corners_championship_gumroad) |
| La Liga | [Whop](https://whop.com/oliviersportsdata/la-liga-opening-closing-odds-pinnacle-4-books-2020-2026/?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=one_la_liga_whop) · [Gumroad](https://sportsdataolivier.gumroad.com/l/weakd?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=one_la_liga_gumroad) | [Whop](https://whop.com/oliviersportsdata/la-liga-corners-cards-odds-pinnacle-2021-2026/?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=corners_la_liga_whop) · [Gumroad](https://sportsdataolivier.gumroad.com/l/cdgfov?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=corners_la_liga_gumroad) |
| Segunda División | [Whop](https://whop.com/oliviersportsdata/segunda-division-opening-closing-odds-pinnacle-4-books/?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=one_segunda_whop) · [Gumroad](https://sportsdataolivier.gumroad.com/l/uvtxvj?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=one_segunda_gumroad) | [Whop](https://whop.com/oliviersportsdata/segunda-division-corners-cards-odds/?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=corners_segunda_whop) · [Gumroad](https://sportsdataolivier.gumroad.com/l/mprgye?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=corners_segunda_gumroad) |
| Serie A | [Whop](https://whop.com/oliviersportsdata/serie-a-opening-closing-odds-pinnacle-4-books-2020-2026/?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=one_serie_a_whop) · [Gumroad](https://sportsdataolivier.gumroad.com/l/bwmma?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=one_serie_a_gumroad) | [Whop](https://whop.com/oliviersportsdata/serie-a-corners-cards-odds-pinnacle-2021-2026/?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=corners_serie_a_whop) · [Gumroad](https://sportsdataolivier.gumroad.com/l/pykwkh?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=corners_serie_a_gumroad) |
| Serie B (Italy) | [Whop](https://whop.com/oliviersportsdata/serie-b-opening-closing-odds-pinnacle-4-books/?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=one_serie_b_whop) · [Gumroad](https://sportsdataolivier.gumroad.com/l/biaqn?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=one_serie_b_gumroad) | [Whop](https://whop.com/oliviersportsdata/serie-b-italy-corners-odds/?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=corners_serie_b_whop) · [Gumroad](https://sportsdataolivier.gumroad.com/l/muonww?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=corners_serie_b_gumroad) (corners only) |
| Bundesliga | [Whop](https://whop.com/oliviersportsdata/bundesliga-opening-closing-odds-pinnacle-4-books-2020-2026/?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=one_bundesliga_whop) · [Gumroad](https://sportsdataolivier.gumroad.com/l/hkfwdt?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=one_bundesliga_gumroad) | [Whop](https://whop.com/oliviersportsdata/bundesliga-corners-cards-odds-pinnacle-2021-2026/?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=corners_bundesliga_whop) · [Gumroad](https://sportsdataolivier.gumroad.com/l/lyzkjy?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=corners_bundesliga_gumroad) |
| 2. Bundesliga | [Whop](https://whop.com/oliviersportsdata/2-bundesliga-opening-closing-odds-pinnacle-4-books/?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=one_bundesliga_2_whop) · [Gumroad](https://sportsdataolivier.gumroad.com/l/sxhpwh?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=one_bundesliga_2_gumroad) | [Whop](https://whop.com/oliviersportsdata/2-bundesliga-corners-odds/?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=corners_bundesliga_2_whop) · [Gumroad](https://sportsdataolivier.gumroad.com/l/ozhrk?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=corners_bundesliga_2_gumroad) (corners only) |
| Ligue 1 | [Whop](https://whop.com/oliviersportsdata/ligue-1-opening-closing-odds-pinnacle-4-books/?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=one_ligue_1_whop) · [Gumroad](https://sportsdataolivier.gumroad.com/l/qpnezk?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=one_ligue_1_gumroad) | [Whop](https://whop.com/oliviersportsdata/ligue-1-corners-cards-odds/?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=corners_ligue_1_whop) · [Gumroad](https://sportsdataolivier.gumroad.com/l/vtasnh?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=corners_ligue_1_gumroad) |
| Ligue 2 | [Whop](https://whop.com/oliviersportsdata/ligue-2-opening-closing-odds-pinnacle-4-books/?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=one_ligue_2_whop) · [Gumroad](https://sportsdataolivier.gumroad.com/l/dgbeuq?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=one_ligue_2_gumroad) | [Whop](https://whop.com/oliviersportsdata/ligue-2-corners-odds/?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=corners_ligue_2_whop) · [Gumroad](https://sportsdataolivier.gumroad.com/l/bmsxi?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=corners_ligue_2_gumroad) (corners only) |
| Liga Portugal | [Whop](https://whop.com/oliviersportsdata/liga-portugal-opening-closing-odds-pinnacle-4-books-2020-2026/?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=one_liga_portugal_whop) · [Gumroad](https://sportsdataolivier.gumroad.com/l/dshrd?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=one_liga_portugal_gumroad) | [Whop](https://whop.com/oliviersportsdata/liga-portugal-corners-odds-pinnacle-2021-2026/?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=corners_liga_portugal_whop) · [Gumroad](https://sportsdataolivier.gumroad.com/l/pvfmcx?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=corners_liga_portugal_gumroad) (corners only) |
| Liga Portugal 2 | [Whop](https://whop.com/oliviersportsdata/liga-portugal-2-opening-closing-odds-pinnacle-4-books/?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=one_liga_portugal_2_whop) · [Gumroad](https://sportsdataolivier.gumroad.com/l/oucnoo?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=one_liga_portugal_2_gumroad) | [Whop](https://whop.com/oliviersportsdata/liga-portugal-2-corners-odds/?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=corners_liga_portugal_2_whop) · [Gumroad](https://sportsdataolivier.gumroad.com/l/xstaz?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=corners_liga_portugal_2_gumroad) (corners only) |

- **Opening & closing odds**: from the 2020/21 season, Pinnacle, Bet365, 1xBet and Unibet at the opening and at the closing, Betfair Exchange at the closing. 1X2, Over/Under goals and Asian handicap, each price with its time (UTC). Free sample: [25 matches, 18 competitions](https://github.com/ovignez-hash/football-opening-closing-odds-by-league).
- **Corners & cards odds**: from the 2021/22 season, Pinnacle's opening and closing odds with their times, next to the count the bets were settled on. Cards start later in the Championship (January 2022) and in the Segunda División (end of March 2026). Free sample: [25 matches, 21 competitions](https://github.com/ovignez-hash/football-corners-cards-odds-pinnacle).
- This pack goes further back, to August 2016, and its five books are not exactly the same: Betsson and Betfair Sportsbook instead of 1xBet and Betfair Exchange.

## Coverage, book by book (full file)

Matches with a closing price, and median time of the first and last 1X2 price before kickoff.

| Book | From | 1X2 | Over/Under | Handicap | First price | Last price |
|---|---|---:|---:|---:|---:|---:|
| Pinnacle | Sep 2018 | 34,654 | 34,634 | 13,103 | 6 days | 3 minutes |
| Bet365 | Aug 2016 | 46,351 | 46,286 | 46,287 | 7 days | 24 minutes |
| Unibet | Apr 2017 | 42,333 | 42,322 | – | 5 days | 52 minutes |
| Betfair (Sportsbook) | Nov 2023 | 9,264 | – | – | 7 days | 10 minutes |
| Betsson | Jul 2022 | 17,915 | 15,590 | – | 2 hours | 8 minutes |

## Said plainly

Stated up front rather than discovered after paying.

- Not every bookmaker covers the whole period. Bet365: from August 2016. Unibet: from April 15, 2017. Pinnacle: from September 27, 2018, and from June 23, 2023 for the handicap. Betsson: from July 3, 2022. Betfair: from November 3, 2023.
- Known gaps, with no price or almost none: Pinnacle from August 22 to December 7, 2023; Betfair from October 22, 2024 to September 15, 2025. From late June to August 23, 2026, only Bet365 has prices, without its half-time 1X2.
- The opening is the first price recorded, not always the first one published. Median on the 1X2: Bet365 7 days before kickoff, Pinnacle 6 days, Betfair 7 days, Unibet 5 days, Betsson 2 hours.
- One opening and one closing price per market, not every move in between. No live odds.
- Betfair is the Sportsbook, not the Exchange: 1X2 only. Until December 17, 2025 the source recorded two Betfair price lists one after the other: only the main one, with the better prices, is used. Unibet and Betsson: 1X2 and Over/Under, no handicap.
- Half-time markets: Bet365 only. Over/Under from December 2016 (none from November 2019 to August 2020), 1X2 from January 2018, handicap from August 2020.
- 27 matches have no price at all: they stay in the file with their score.
- 5 matches were interrupted and finished on another day, and the feed has no price from before the first kickoff: their odds are left empty. The README lists them.
- Bet365's Over/Under since October 26, 2025: the source often shifted the line by 0.25 goal. 123 openings and closings were corrected against Pinnacle and Betsson; 60 others could not be checked and are kept as published.
- Odds settle on the 90 minutes: extra time is in separate columns.
- The data starts on August 28, 2016, so the seasons under way on that date are incomplete. It runs through November 30, 2026.
- No corners, cards, player props or match statistics here: corners and cards are in [separate files, one per competition](#one-competition-at-a-time).

## One real match

Liverpool – Man City, October 11, 2026, kickoff 15:30 UTC, 0–3. Price of Liverpool to win:

| Book | Opening | at (UTC) | Closing | at (UTC) |
|---|---|---|---|---|
| Pinnacle | 3.08 | Sep 13, 16:25 | 3.65 | Oct 11, 15:28 |
| Bet365 | 3.00 | Sep 12, 16:33 | 3.50 | Oct 11, 15:17 |
| Unibet | 2.65 | Oct 8, 02:32 | 3.50 | Oct 11, 15:14 |
| Betfair | 2.60 | Oct 4, 15:33 | 3.50 | Oct 11, 15:15 |
| Betsson | 3.55 | Oct 11, 15:16 | 3.55 | Oct 11, 15:26 |

## Every price move, live odds, corners, stats: custom files

The other files of this repository show what I hold beyond the opening and the closing: every price move before and during the match, corners, line-ups, events, team and minute-by-minute statistics, on a few matches. They are not part of the opening & closing file: I deliver them as custom files.

The 5 bookmakers of the file are my own deliberate selection, made to keep it readable: other international and local bookmakers are available for many competitions, and you can keep only the countries, leagues, seasons and markets you need. Send your list (competitions, seasons, bookmakers, markets) to [contact@oliviersportsdata.com](mailto:contact@oliviersportsdata.com): I confirm the coverage first, then build the file from the same data, with the same checks.

## In this repository

| Path | What it is |
|---|---|
| `opening_closing_sample/` | The free 20-match sample of the opening & closing file |
| `sample/` | A few matches in the format of my custom files: every price move, live odds, corners, line-ups, events, statistics |
| `Big6_Verify_Before_You_Buy.ipynb` | Notebook on the timestamped data the custom files are cut from (October 2026) |

Also on [Hugging Face](https://huggingface.co/datasets/oliviersportsdata/European-Football-Timestamped-Odds-Pinnacle-Match-Stats), with a table viewer.

---

## Licence

Sample: free to explore and evaluate.
Full file: single commercial user. Use the data as you wish, including the models, predictions and products you sell.
Redistribution and resale of the files, or of the raw data in another format, are not permitted.

**Custom samples are free for everyone: up to 25 matches, from your own list or picked at random by me.** No strings attached: it is your request and your custom file, and the sample is simply what you asked me to build for you. Just curious? Save yourself the wait: the public sample on this page is free too, and ready to download. Larger or multi-season custom extracts are paid services.

A question or a custom sample: contact@oliviersportsdata.com

---

👉 ⚽ **[→ Get the full dataset on Whop](https://whop.com/oliviersportsdata/timestamped-football-odds-pinnacle/?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=whop_readme_bottom)** · also on [Gumroad](https://sportsdataolivier.gumroad.com/l/uooqdc?utm_source=github&utm_medium=repo&utm_campaign=big6_open_close&utm_content=readme_bottom) 👈

*Olivier Sports Data — From Chicken Area 🐔*
Hand-built historical sports market data.
