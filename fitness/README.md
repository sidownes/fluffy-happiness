# Fitness data hub

A single-file web app that joins three sources into one daily timeline:

| Source | How it gets in | What it gives |
|---|---|---|
| **Strava** | Live, read-only, through the Claude Strava connector | Activities, distance, Strava's calorie estimate |
| **RENPHO** | Import the CSV the RENPHO app emails you (no public API or connector) | Weight, body fat, muscle, BMR, visceral fat, water, bone |
| **MyFitnessPal** | Import the data export .zip (Premium) or its CSVs (no public API or connector) | Daily calories and macros; synced weights fill RENPHO gaps |

## Views
- **Overview**: the finding as a headline (trend weight change and average energy balance), key figures with their
  source, and one chart with four strips on a shared time axis: weigh-ins and trend, body fat, daily energy balance,
  and training. Hover or use the arrow keys for a day's detail. **Does the maths add up?** compares logged food and
  the formula burn with the burn your trend weight implies (about 7,700 kcal per kg), so you can see whether logging
  or the estimates are off and find your working maintenance. **Ask Claude** writes a four-week review.
- **Weeks**: Monday-start weekly table of trend weight, change, body fat, intake, protein per kg, training and balance.
- **Data quality**: coverage strips per source, completeness percentages, issues to check (partly logged days,
  weigh-ins far from the trend, RENPHO and MyFitnessPal disagreeing, activities without calories, gaps), and a
  lineage table of where each number comes from.
- **Sources**: Strava status and history length, file imports with a preview before saving (columns found, new vs
  replaced days, date order and unit checks) and undo, hand entry for single days, and a merged daily CSV export.
- **Settings**: weight unit (kg, st and lb, lb), BMR method (RENPHO, Katch-McArdle from lean mass, or Mifflin-St Jeor),
  everyday activity multiplier, the threshold for a fully logged food day, goals and trend smoothing.

## Rules the numbers follow
- Weight: hand entry, else the earliest RENPHO weigh-in of the day, else MyFitnessPal's weight.
- Trend: exponential smoothing (10% a day by default); weigh-ins more than 2 kg or 3% off the trend are left out.
- Training: Strava calories minus resting burn for the moving time; activities without calories are estimated from
  typical effort (METs) and marked as estimates. MyFitnessPal's exercise file is skipped so linked Strava training
  is not counted twice.
- Burn: BMR × everyday activity multiplier + net training. Balance is only shown on fully logged food days.

## Storage
Hosted as a Claude artifact, imports and settings are saved privately to the viewer's Claude account and mirrored in
the browser. Opened as a local file it works from the browser's storage only, without live Strava or Claude.
