# Football custom files: free sample (20 matches)

These 20 matches show the tables I deliver as **custom files**: every price move before and during the match, opening and
closing prices with their times, corners, team statistics, line-ups, events and minute-by-minute
statistics. All tables join on `Match_ID`.

**The file on sale for Big 6 Europe is a different one**: one row per match, with the opening and closing odds of Pinnacle, Bet365,
Unibet, Betfair and Betsson. Its free sample is in `../opening_closing_sample/`: **[→ Get the opening & closing file on Whop](https://whop.com/oliviersportsdata/timestamped-football-odds-pinnacle/?utm_source=github&utm_medium=sample_readme&utm_campaign=big6_open_close&utm_content=whop_custom_files)** · also on [Gumroad](https://sportsdataolivier.gumroad.com/l/uooqdc?utm_source=github&utm_medium=sample_readme&utm_campaign=big6_open_close&utm_content=custom_files).

**To order the tables of this folder**, send your list (competitions, seasons, bookmakers, markets) to
contact@oliviersportsdata.com: I confirm the coverage first, then build the file from the same data, with the same checks.

| Match_ID | Code | Season | Stage | Date | Match | 90' |
|---|---|---|---|---|---|---|
| 11025052 | ENG_CH | 2025/26 | Regular Season | 2026-05-02 | Preston - Southampton | 1-3 |
| 11833944 | ENG_CH | 2025/26 | Play-Offs | 2026-05-12 | Southampton - Middlesbrough | 1-1 |
| 12101722 | ENG_CH | 2026/27 | Regular Season | 2026-09-15 | Middlesbrough - Millwall | 2-2 |
| 12101724 | ENG_CH | 2026/27 | Regular Season | 2026-09-15 | Bristol City - Lincoln City | 0-1 |
| 10856112 | ENG_PL | 2025/26 | Regular Season | 2026-05-24 | West Ham - Leeds | 3-0 |
| 11889805 | ESP_LL | 2025/26 | Regular Season | 2026-05-24 | Villarreal - Atletico Madrid | 5-1 |
| 13087014 | ESP_LL | 2026/27 | Regular Season | 2026-09-15 | Rayo Vallecano - Espanyol | 2-1 |
| 13086836 | ESP_LL | 2026/27 | Regular Season | 2026-09-15 | CD Alaves - Valencia | 0-1 |
| 13086922 | ESP_LL | 2026/27 | Regular Season | 2026-09-15 | Elche - Real Madrid | 2-3 |
| 10926111 | ESP_SEG | 2025/26 | Regular Season | 2026-05-31 | Leganes - Mirandes | 1-0 |
| 11883122 | FRA_L1 | 2025/26 | Play-Offs | 2026-05-15 | St Etienne - Rodez Aveyron | 0-0 |
| 10176815 | FRA_L1 | 2025/26 | Regular Season | 2026-05-17 | Marseille - Rennes | 3-1 |
| 10578703 | FRA_L2 | 2025/26 | Regular Season | 2026-05-09 | Red Star FC 93 - Montpellier | 1-1 |
| 10702928 | GER_BL | 2025/26 | Regular Season | 2026-05-16 | Werder Bremen - Borussia Dortmund | 0-2 |
| 11906693 | GER_BL | 2025/26 | Play-Offs | 2026-05-25 | Paderborn - Wolfsburg | 1-1 |
| 10576530 | GER_BL2 | 2025/26 | Regular Season | 2026-05-17 | Darmstadt - Paderborn | 0-2 |
| 10909720 | ITA_SA | 2025/26 | Regular Season | 2026-05-24 | Torino - Juventus | 2-2 |
| 10850718 | ITA_SB | 2025/26 | Regular Season | 2026-05-08 | AC Reggiana - Sampdoria | 1-0 |
| 11879281 | POR_PL | 2025/26 | Regular Season | 2026-05-16 | Estoril - Benfica | 1-3 |
| 11884383 | POR_SL | 2025/26 | Regular Season | 2026-05-17 | Portimonense - SC Farense | 1-0 |

## Files

| File | Rows here | One row per | Format |
|---|---|---|---|
| Big6_Matches.csv / .xlsx | 20 | match | CSV + XLSX |
| Big6_Opening_Closing_Odds.csv / .xlsx | 20 | match: opening and closing price with its time, per bookmaker and market, corners included | CSV + XLSX |
| Big6_Team_Stats.csv / .xlsx | 40 | match x team | CSV + XLSX |
| odds_timestamped/Big6_Odds_Timestamped_<CODE>.csv.gz | 48,941 | price update (bookmaker x market x time) | 12 gzip CSV |
| events/Big6_Events_<CODE>.csv.gz | 1,232 | match event | 12 gzip CSV |
| lineups/Big6_Lineups_<CODE>.csv.gz | 834 | player in a match squad | 12 gzip CSV |
| minute_stats/Big6_Minute_Stats_<CODE>.csv.gz | 12,127 | statistic x team x minute | 12 gzip CSV |

Load in pandas: `pd.read_csv("Big6_Matches.csv", dtype={"Season": str, "Match_ID": str})`. The `.csv.gz` files are read directly.
Comma-separated, UTF-8 with BOM, "." decimals.

## Corrected on December 24, 2026

- 608 timestamped quotes out of 49,549 are taken out or corrected: old prices sent again during the match, and Bet365 totals listed under a line 0.25 goal off.
- Corrected prices or times: Bet365 opening on 1 match.
- Team statistics: 16 values on 7 matches are left empty or corrected: 0-0 and 50-50 written by default when nothing was recorded, or a record that stopped before the end.

## Rules applied to every cell

- **Times** are ISO 8601 UTC with the T and the Z (`2026-09-20T15:30:00Z`), plus a Unix epoch column.
  Excel and LibreOffice keep this form as text: it is never converted into a local date.
- **No cell that a spreadsheet can rewrite.** Scores, minutes and shoot-outs are separate integer columns
  (never "1-0", "90+2" or "73:02"). Formations are digits: `4231` means 4-2-3-1, `442` means 4-4-2
  ("4-4-2" in a cell becomes 04/04/2002 in French Excel). Handicap lines are decimals (`-0.25`, never "0.0,-0.5").
  Leading "-", "+", "=" or "@" are removed from names.
- Every cell of every file was audited against these Excel conversion patterns at write time: **0 risky cells**.
  A sample of every table was also opened in LibreOffice (English and French locales) and read back: 0 conversions.
- **Empty cell = absent from the source, or not proven.** Nothing is imputed, interpolated or averaged across bookmakers.
- A suspended price ("-") is an empty cell with `Suspended = 1`: kept, not deleted.

## Pre-match, in-play and closing

- A quote is **Pre-match** when it carries no score AND was recorded before the kickoff anchor K. Everything
  else is **In-play**.
- **K** is the scheduled kickoff. When Bet365's live clock (tick time minus its minute, minutes 1 to 15) shows
  that the match started before the scheduled time (the source sometimes schedules a match too late), K is that
  start minus 2 minutes. Without a Bet365 live clock, K is also bounded by the first quote
  that carries a score, minus 2 minutes. K is never later than the scheduled kickoff, so a delayed kickoff
  closes the market at the scheduled time.
- **Opening** = first valid pre-match quote, **Closing** = last valid pre-match quote, per bookmaker and market,
  each with its own time. A closing price is never an in-play price.
- The source records a quote when the price changes. A `_Close_Time` hours before kickoff therefore means the
  price did not move after that time, or that the bookmaker stopped quoting the market: the data cannot tell the
  two apart. Closing times differ widely between bookmakers and markets: compare the `_Close_Time` columns before
  comparing closing prices across books.
- **Closing prices are compared with the other bookmakers.** One that is too old, or contradicted by them, is left empty
  rather than wrong.
- **Prices that cannot exist are taken out** (wrong margin, impossible line), and so are the old prices that the feed sends
  again during a match.
- **Bet365's full-time total since October 26, 2025**: the feed often gives the same two prices a second time, under a line
  0.25 goal off. The wrong one is taken out when Pinnacle or Betsson prove it at the same moment.

## Column dictionary

### Big6_Matches

| Column | Meaning |
|---|---|
| `Match_ID` | Source event id (text). The key shared by every table. |
| `Competition_Code` | ENG_PL, ENG_CH, ESP_LL, ESP_SEG, ITA_SA, ITA_SB, GER_BL, GER_BL2, FRA_L1, FRA_L2, POR_PL, POR_SL. |
| `Country / Competition / Division` | Country, competition name, division (1 or 2). |
| `Season` | 2016/17 form (stays text in Excel). Seasons are cut on the first matchday, not on a calendar date. |
| `Stage` | Regular Season or Play-Offs (promotion, relegation and play-out ties). |
| `Round` | Matchday number as given by the source (play-off rounds use the source's own numbering). |
| `Kickoff_UTC / Kickoff_Epoch` | Scheduled kickoff, ISO 8601 UTC and Unix seconds. |
| `Home_Team_ID / Home_Team / Away_Team_ID / Away_Team` | Source team id (text) and team name. |
| `Home_Goals_HT / Away_Goals_HT` | Half-time score. |
| `Home_Goals_90 / Away_Goals_90` | Score after 90 minutes plus added time: the score 1X2, handicap and total markets settle on. |
| `Result_90` | H, D or A after 90 minutes. |
| `Extra_Time` | 1 when extra time was played, else 0. |
| `Home_Goals_AET / Away_Goals_AET` | Score after extra time (cumulative), only when Extra_Time = 1. |
| `Home_Penalties / Away_Penalties` | Penalty shoot-out score. |
| `Home_Aggregate / Away_Aggregate` | Aggregate score of a two-legged tie, when the source gives it. |
| `Home_League_Position / Away_League_Position` | League positions given by the source for the match. |
| `Home_Formation / Away_Formation` | Formation as digits: 4231 = 4-2-3-1, 442 = 4-4-2. |
| `Home_Manager / Away_Manager / Referee / Referee_Country` | Names as given; country as a 2-letter code. |
| `Stadium / Stadium_City / Stadium_Country / Stadium_Capacity` | Venue as given by the source. |
| `Stadium_Latitude / Stadium_Longitude` | Venue coordinates (decimal degrees). |
| `Has_Lineups / Has_Minute_Stats / Has_Match_Stats` | 1 when the table holds both starting elevens / minute-by-minute statistics / team statistics for the match. |

### Big6_Opening_Closing_Odds

| Column | Meaning |
|---|---|
| `Match_ID ... Away_Penalties` | Identity and result of the match, copied from Big6_Matches so the file stands alone. |
| `{Book}_{Market}_Open_*` | Opening: first valid pre-match quote of that bookmaker and market (no suspended, empty, out-of-range or unreadable price; valid line for handicaps and totals). |
| `{Book}_{Market}_Close_*` | Closing: last valid pre-match quote. Never an in-play quote (see Pre-match, in-play and closing). |
| `*_Home / *_Draw / *_Away` | 1X2: home win, draw, away win. Asian handicap: home side and away side. |
| `*_Line` | Handicap line of the HOME team, or total line, as a decimal; split lines averaged (0.0,-0.5 -> -0.25). |
| `*_Over / *_Under` | Over and Under the line. |
| `*_Open_Time / *_Close_Time` | Time of the opening / closing quote, ISO 8601 UTC. |
| `Empty cells` | No valid pre-match quote for that bookmaker and market on that match. |

### Big6_Team_Stats

| Column | Meaning |
|---|---|
| `Match_ID / Side / Team_ID / Team` | Two rows per match: Home and Away. |
| `Goals ... Action_Areas` | Full-match totals as given by the source (29 statistics, including Possession_Pct, Shots_On_Target, Dangerous_Attacks, Corners, Corners_HT, Yellow_Cards, Red_Cards, xG). Empty when the source does not give that statistic for the match. |

### Big6_Odds_Timestamped_<CODE>

| Column | Meaning |
|---|---|
| `Match_ID` | Source event id (text). |
| `Book` | Bet365, Pinnacle, Unibet, Betfair (Sportsbook), Betsson. |
| `Market` | FT_1X2, FT_Asian_Handicap, FT_Total_Goals, FT_Total_Corners, HT_1X2, HT_Asian_Handicap, HT_Total_Goals, HT_Total_Corners (HT = first half). |
| `Phase` | Pre-match or In-play (rule below). |
| `Timestamp_UTC / Epoch` | Time the price was recorded, ISO 8601 UTC and Unix seconds. |
| `Minute / Second` | Match clock given by the bookmaker at that quote (integers). Unibet and Betsson give mm:ss; empty pre-match and when the bookmaker gives a non-numeric clock (Pinnacle '1H47'', 'HT'). |
| `Score_Home / Score_Away` | Score at that quote (integers); empty pre-match and when the bookmaker sends a partial score. |
| `Corners_Home / Corners_Away` | Corner count at that quote, corner markets only. |
| `Line` | Handicap line of the HOME team, or total line (decimal). Empty for 1X2. |
| `Price_Home / Price_Draw / Price_Away / Price_Over / Price_Under` | Decimal prices. Empty when suspended, absent, out of range or unreadable. |
| `Suspended` | 1 when the bookmaker showed the market suspended at that quote, else 0. |

### Big6_Events_<CODE>

| Column | Meaning |
|---|---|
| `Match_ID / Event_Order` | Source event id; position of the event in the source timeline (gaps = summary lines not delivered). |
| `Minute / Added_Time` | Match minute and added time (90+3 -> 90 and 3), integers. |
| `Event_Type` | Goal, Assist, Yellow Card, Red Card, Substitution, Corner, Shot On Target, Shot Off Target, Offside, Race To Corners, Missed Penalty, Penalty Shootout Scored, Penalty Shootout Missed. |
| `Type_Ordinal` | The source's match-wide count for that event type (1st, 2nd...); a team's kick number in a shoot-out. |
| `Team_Side / Team` | Home or Away, and the team name as written in the event. |
| `Player / Player_2` | Substitution: player on / player off. Goal: scorer / assist provider. |
| `Race_Target` | N in 'Race to N corners'. |
| `Detail` | Goal type: Shot, Header, Penalty, Own Goal, Free Kick. |
| `Extra_Time` | 1 for events the source marks as extra time. |

### Big6_Lineups_<CODE>

| Column | Meaning |
|---|---|
| `Match_ID / Side / Team_ID / Team` | Match and team. |
| `Starter` | 1 = starting eleven, 0 = substitute. |
| `Lineup_Order` | Order in the source's team sheet. |
| `Player_ID / Player / Player_Country` | Source player id (text), name, 2-letter country code. |
| `Shirt_Number` | Shirt number. |
| `Position / Position_Group` | Position as given (Goalkeeper, Defender, Midfielder, Forward and detailed roles) and its group. |

### Big6_Minute_Stats_<CODE>

| Column | Meaning |
|---|---|
| `Match_ID / Side / Stat` | Match, team side and statistic (Attacks, Dangerous_Attacks, Possession_Pct, Shots_On_Target, Corners, Goals...). |
| `Minute / Value` | Match minute and the running value at that minute: cumulative count, or running percentage for Possession_Pct, Passing_Accuracy and Crossing_Accuracy. |
| `Timestamp_UTC / Epoch` | Time the value was recorded. |

## Licence and contact

- This sample is free to explore and evaluate. Do not resell or redistribute the files.
- Custom files: single-user commercial licence. Use the data as you wish, including the models, predictions and products you sell.
- A question, an invoice or a custom extract: contact@oliviersportsdata.com

Olivier - Olivier Sports Data, From Chicken Area 🐔
