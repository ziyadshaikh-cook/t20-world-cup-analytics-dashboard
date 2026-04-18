# T20 World Cup Cricket Analytics Dashboard

An end-to-end data analytics project built on T20 World Cup 2022 data using Power BI.  
The goal: identify the **best 11 players** from the tournament using performance data across 5 specialized roles.

---

## Dashboard Pages

| Page | Role | Key Metrics |
|---|---|---|
| Power Hitters | Openers | Strike Rate, Batting Avg, Boundary % |
| Anchors | Middle Order | Avg Balls Faced, Batting Avg |
| Finishers | Lower Order | Strike Rate, Avg Balls Faced |
| All Rounders | Lower Order | Batting + Bowling combined |
| Specialist Fast Bowlers | Bowlers | Economy, Bowling Avg, Dot Ball % |
| Final 11 | Selected Team | Click any player to see individual stats |

---

## Tech Stack

- **Power BI Desktop** — dashboard, data model, DAX
- **Power Query** — data cleaning and transformation
- **DAX** — 20 measures + 3 calculated columns

---

## Data Model

4 tables connected on `match_id` and player `name`:

```
dim_match_summary ──→ fact_batting_summary
dim_match_summary ──→ fact_bowling_summary
dim_players       ──→ fact_batting_summary
dim_players       ──→ fact_bowling_summary
```

---

## DAX Measures Built

**Batting:** Total Runs, Total Innings Batted, Total Innings Dismissed, Batting Avg, Strike Rate, Boundary %, Avg Balls Faced, Batting Position

**Bowling:** Wickets, Balls Bowled, Runs Conceded, Economy, Bowling Strike Rate, Bowling Average, Total Innings Bowled, Dot Ball %

**Selection Logic:** Player Selection, Display Text, Color Callout Value

---

## Key Transformations (Power Query)

- Split `overs` column into `overs.1` and `overs.2`, computed `balls = overs.1 * 6 + overs.2`
- Replaced `out/not_out` values with `1/0` for dismissal calculation
- Removed `(c)` from captain names to ensure clean joins between tables
- Added `Stage` column to `dim_match_summary`: matches before Oct 22 = Qualifier, else Super 12
- Fixed all column data types (Text, Whole Number, Decimal)

---

## Selection Criteria Used

| Role | Criteria |
|---|---|
| Power Hitter | Batting Avg > 30, SR > 140, Innings > 3, Boundary % > 50 |
| Anchor | Batting Avg > 40, SR > 125, Innings > 3, Avg Balls Faced > 20 |
| Finisher | Batting Avg > 25, SR > 130, Innings > 3, Avg Balls Faced > 12 |
| All-rounder | Batting Avg > 15, SR > 140, Wickets > 2, Economy < 7 |
| Fast Bowler | Wickets > 4, Economy < 7, Bowling SR < 16, Dot Ball % > 40 |

---

## Final 11 Selected

| # | Player | Team | Role |
|---|---|---|---|
| 1 | Jos Buttler | England | Wicketkeeper Batter |
| 2 | Alex Hales | England | Opening Batter |
| 2 | Rilee Rossouw | South Africa | Top Order Batter |
| 3 | Virat Kohli | India | Top Order Batter |
| 4 | Suryakumar Yadav | India | Batter |
| 5 | Glenn Phillips | New Zealand | Wicketkeeper Batter |
| 6 | Marcus Stoinis | Australia | Batting Allrounder |
| 8 | Shadab Khan | Pakistan | Allrounder |
| 9 | Sam Curran | England | Allrounder |
| 10 | Shaheen Shah Afridi | Pakistan | Bowler |
| 11 | Anrich Nortje | South Africa | Bowler |

---

## Data Source

T20 World Cup 2022 data from [ESPN Cricinfo](https://www.espncricinfo.com/)  
Project reference: [Codebasics YouTube Tutorial](https://www.youtube.com/watch?v=4QkYy1wANXA)

---

## How to Use

1. Clone this repo
2. Open `T20_Cricket_Dashboard.pbix` in Power BI Desktop
3. The CSV files are in the `/data` folder — Power BI will load them automatically
4. Use the navigation buttons at the top to move between pages
5. On the Final 11 page, click any player name to see their individual stats