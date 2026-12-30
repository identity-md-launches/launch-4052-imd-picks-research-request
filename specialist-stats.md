# IMD Picks · Statistical scenarios before prices

**Stage 1 of 3 · 30 December 2026.** All starts below are on **31 December UTC**. The schedule date in North America is December 30. Sources show retrieval times in UTC on December 30. Results stop after December 29 by league date. No games in progress enter the estimates.

**Read the probabilities as conditional full wins.** Base uses season lineups in aggregate. Favorable and adverse refer to the primary outcome and change only the identified team's scoring mean. The alternative can move the other way. The shifts measure historical variation, not estimated player effects. No scenario weights. Prices **not observed** throughout. Lines are research thresholds. Availability and book settlement unverified. No implied probabilities, EV or value classifications.

**Evidence key.** Season and venue records count all final losses, including OT and shootouts. The venue column covers only away games for the visitor and home games for the host. Last five shows wins and losses. Rest counts intervening calendar dates, with zero denoting a back-to-back. Adjusted margin is the opponent-adjusted, shrunk team effect in goals or points per game on equal rest at neutral venue. Positive favors the team. Venue splits and recent form are descriptive only. See the method below for checks.

**NHL sources** · [NHL schedule](https://api-web.nhle.com/v1/schedule/2026-12-30) 21:10:50 · [ESPN IDs](https://site.api.espn.com/apis/site/v2/sports/hockey/nhl/scoreboard?dates=20261230) 21:11:00 · [standings](https://api-web.nhle.com/v1/standings/2026-12-29) 21:10:50 · [lineups and injury notes](https://www.nhl.com/news/nhl-lineup-projections-2026-27-season) 21:10:50 · MoneyPuck [teams](https://moneypuck.com/moneypuck/playerData/seasonSummary/2026/regular/teams.csv) 21:10:50 and [goalies](https://moneypuck.com/moneypuck/playerData/seasonSummary/2026/regular/goalies.csv) 21:10:50. Five-on-five xG is cumulative for/against and share. GSAx is all-situations expected goals against less actual goals allowed, followed by appearances. Announced means an explicit start statement, subject to change. PP and PK are season percentages from each game’s NHL feed.

**NBA sources** · [ESPN IDs](https://site.api.espn.com/apis/site/v2/sports/basketball/nba/scoreboard?dates=20261230) 21:11:00 · [NBA injury report, 16:00 ET, pp. 1–4](https://ak-static.cms.nba.com/referee/injury/Injury-Report_2026-12-30_04_00PM.pdf) 21:11:00 · [ESPN injury cross-check](https://site.api.espn.com/apis/site/v2/sports/basketball/nba/injuries) 21:11:00 · Basketball Reference [October](https://www.basketball-reference.com/leagues/NBA_2027_games-october.html) 21:10:59, [November](https://www.basketball-reference.com/leagues/NBA_2027_games-november.html) 21:10:59, [December](https://www.basketball-reference.com/leagues/NBA_2027_games-december.html) 21:10:59. Linked team pages supply pace per 48, offensive and defensive ratings per 100 possessions and selected rotation history. Minutes are season minutes divided by appearances. Usage is a percentage. These are historical workloads even for absent players. Status notes are selected, with the NBA PDF controlling where ESPN differs. ESPN places Davis with GSW and Green, Moody and Porzingis with WAS. ESPN describes the Davis trade as pending. The NBA report lists the four as out with their previous clubs. No new rotation role is assumed.

## 1. Buffalo Sabres vs Florida Panthers

**00:00 UTC · ESPN 401893031** · Evidence confidence **LOW**

Florida combines a positive adjusted margin with a much stronger power play than Buffalo. Luukkonen’s return could hold Florida below three even if the Panthers win.

| Team | Season | Venue | Last five | Last game (Dec) | Rest days | Adjusted margin |
|---|---|---|---|---|---:|---:|
| [BUF](https://api-web.nhle.com/v1/club-schedule-season/BUF/20262027) 21:11:00 | 20–19 | Away 10–10 | 4–1 | 28 vs DET 2–6 | 1 | -0.03 |
| [FLA](https://api-web.nhle.com/v1/club-schedule-season/FLA/20262027) 21:11:00 | 23–16 | Home 12–5 | 3–2 | 28 vs NSH 3–2 | 1 | +0.33 |

- **BUF** · 5v5 xG 84.64/82.57 (51%) · PP 13.6% / PK 76.5% · Luukkonen GSAx +1.60 in 21 GP.
- **FLA** · 5v5 xG 73.53/72.52 (50%) · PP 23.5% / PK 82.3% · Markstrom GSAx +8.44 in 24 GP.

**Reported availability** · BUF Luukkonen announced back after three missed games, Zucker returns, Quinn out and Norris and Samuelsson listed injured. FLA Markstrom announced, Gadjovich injured. [NHL special teams](https://api-web.nhle.com/v1/gamecenter/2026020638/right-rail) 21:11:36 · [NHL status](https://www.nhl.com/news/nhl-status-report-news-and-notes-december-30-2026) 21:11:20 · [Florida](https://www.nhl.com/panthers/news/preview-panthers-wrap-up-homestand-vs-surging-sabres) 21:12:00

**Model** · BUF 3.00, FLA 3.42 · combined 6.41. Stress test for Luukkonen’s effectiveness on return — Florida gets more through / Buffalo limits finishing.

| Conditional outcome | Base | Favorable | Adverse |
|---|---:|---:|---:|
| Change in FLA scoring | 0 | +0.39 | -0.26 |
| Primary · FLA team over 2.5 | 70.9% | 78.3% | 65.2% |
| Runner-up · FLA ML | 56.4% | 62.2% | 52.4% |

## 2. Edmonton Oilers vs Boston Bruins

**00:30 UTC · ESPN 401893032** · Evidence confidence **LOW**

Edmonton’s power play and better adjusted margin support three goals and a narrow road lean. DiPietro’s strong results and Boston’s better five-on-five share weaken both cases.

| Team | Season | Venue | Last five | Last game (Dec) | Rest days | Adjusted margin |
|---|---|---|---|---|---:|---:|
| [EDM](https://api-web.nhle.com/v1/club-schedule-season/EDM/20262027) 21:11:00 | 28–13 | Away 16–6 | 4–1 | 28 at WSH 2–4 | 1 | +0.59 |
| [BOS](https://api-web.nhle.com/v1/club-schedule-season/BOS/20262027) 21:11:20 | 21–18 | Home 13–10 | 2–3 | 27 at NJD 4–1 | 2 | +0.27 |

- **EDM** · 5v5 xG 69.61/76.72 (48%) · PP 29.0% / PK 79.8% · Levi GSAx +6.84 in 24 GP.
- **BOS** · 5v5 xG 82.95/81.75 (50%) · PP 23.9% / PK 77.9% · DiPietro GSAx +13.38 in 14 GP.

**Reported availability** · EDM Levi expected, Brown due in with Mukhamadullin on IR, Hyman and Andersen listed injured. BOS DiPietro announced for a third straight start, both Lindholms and Zadorov listed injured. [NHL special teams](https://api-web.nhle.com/v1/gamecenter/2026020639/right-rail) 21:11:49 · [Edmonton](https://www.nhl.com/oilers/news/projected-lineup-oilers-at-bruins-12-30-26) 21:12:00 · [Boston](https://www.nhl.com/bruins/news/need-to-know-bruins-vs-oilers-x7339) 21:12:01

**Model** · EDM 3.34, BOS 3.08 · combined 6.42. Stress test for DiPietro’s third straight start — Edmonton breaks through / Boston sustains strong saves.

| Conditional outcome | Base | Favorable | Adverse |
|---|---:|---:|---:|
| Change in EDM scoring | 0 | +0.29 | -0.41 |
| Primary · EDM team over 2.5 | 69.2% | 75.0% | 60.1% |
| Runner-up · EDM ML | 53.9% | 58.3% | 47.7% |

## 3. Seattle Kraken vs Vancouver Canucks

**02:30 UTC · ESPN 401893033** · Evidence confidence **LOW**

Vancouver’s weak penalty kill and five-on-five deficit give Seattle a path to three goals. Seattle played yesterday and its own shot quality deficit leaves the winner close.

| Team | Season | Venue | Last five | Last game (Dec) | Rest days | Adjusted margin |
|---|---|---|---|---|---:|---:|
| [SEA](https://api-web.nhle.com/v1/club-schedule-season/SEA/20262027) 21:11:00 | 16–21 | Away 6–11 | 1–4 | 29 vs PHI 3–1 | 0 B2B | -0.20 |
| [VAN](https://api-web.nhle.com/v1/club-schedule-season/VAN/20262027) 21:11:00 | 8–33 | Home 3–16 | 1–4 | 28 vs LAK 2–3 | 1 | -1.12 |

- **SEA** · 5v5 xG 67.54/85.29 (44%) · PP 21.6% / PK 70.5% · Daccord GSAx -6.99 in 19 GP.
- **VAN** · 5v5 xG 67.64/98.45 (41%) · PP 19.7% / PK 60.3% · Meriläinen GSAx -6.80 in 28 GP.

**Reported availability** · SEA Daccord expected, Catton and Evans injured. VAN Meriläinen announced by NHL, no separate club confirmation found, Demko, DeBrusk and Chytil injured. [NHL special teams](https://api-web.nhle.com/v1/gamecenter/2026020640/right-rail) 21:11:48 · [Seattle](https://www.nhl.com/kraken/news/seattle-kraken-at-vancouver-canucks-game-preview-projected-lines-123026) 21:12:01 · [Vancouver notes](https://www.nhl.com/canucks/news/game-notes-canucks-vs-kraken-123026) 21:12:01

**Model** · SEA 3.25, VAN 3.09 · combined 6.34. Stress test for Seattle’s finishing on short rest against Meriläinen — holds up / fades.

| Conditional outcome | Base | Favorable | Adverse |
|---|---:|---:|---:|
| Change in SEA scoring | 0 | +0.67 | -0.68 |
| Primary · SEA team over 2.5 | 67.3% | 80.3% | 51.6% |
| Runner-up · SEA ML | 52.4% | 62.5% | 42.0% |

## 4. Toronto Maple Leafs vs Los Angeles Kings

**03:00 UTC · ESPN 401893034** · Evidence confidence **LOW**

Los Angeles has the rest advantage and a stronger five-on-five share than Toronto. A better than typical Bobrovsky start could erase much of the scoring advantage.

| Team | Season | Venue | Last five | Last game (Dec) | Rest days | Adjusted margin |
|---|---|---|---|---|---:|---:|
| [TOR](https://api-web.nhle.com/v1/club-schedule-season/TOR/20262027) 21:11:20 | 13–28 | Away 7–12 | 1–4 | 29 at ANA 5–2 | 0 B2B | -0.33 |
| [LAK](https://api-web.nhle.com/v1/club-schedule-season/LAK/20262027) 21:11:00 | 17–20 | Home 7–10 | 3–2 | 28 at VAN 3–2 | 1 | -0.07 |

- **TOR** · 5v5 xG 78.4/85.14 (48%) · PP 23.5% / PK 80.0% · Bobrovsky GSAx -4.51 in 20 GP.
- **LAK** · 5v5 xG 73.56/73.64 (50%) · PP 25.2% / PK 75.0% · Forsberg GSAx +1.76 in 17 GP.

**Reported availability** · TOR Bobrovsky likely after Stolarz played Tuesday, Rifai injured. LAK Forsberg projected, Kuemper and Mikey Anderson injured. Neither start confirmed in the reviewed text. [NHL special teams](https://api-web.nhle.com/v1/gamecenter/2026020641/right-rail) 21:11:49 · [Los Angeles](https://www.nhl.com/kings/news/tune-in-kings-versus-toronto-december-30) 21:12:01

**Model** · TOR 2.59, LAK 3.60 · combined 6.19. Stress test for Bobrovsky after the goalie change — Kings convert chances / Bobrovsky suppresses scoring.

| Conditional outcome | Base | Favorable | Adverse |
|---|---:|---:|---:|
| Change in LAK scoring | 0 | +0.58 | -0.72 |
| Primary · LAK team over 2.5 | 74.6% | 84.3% | 59.0% |
| Runner-up · LAK ML | 65.2% | 73.0% | 54.5% |

## 5. Washington Wizards vs Toronto Raptors

**00:30 UTC · ESPN 401910221** · Evidence confidence **LOW**

Toronto has the smaller adjusted deficit and both teams play below 98 possessions per 48. Quickley’s status could swing the winner and total in opposite directions.

| Team | Season | Venue | Last five | Last game (Dec) | Rest days | Adjusted margin |
|---|---|---|---|---|---:|---:|
| [WAS](https://www.basketball-reference.com/teams/WAS/2027.html) 21:10:59 | 12–21 | Away 5–12 | 2–3 | 27 at CLE 104–123 | 2 | -3.73 |
| [TOR](https://www.basketball-reference.com/teams/TOR/2027.html) 21:10:59 | 13–19 | Home 8–8 | 2–3 | 28 vs NOP 108–95 | 1 | -0.43 |

- **WAS** · Pace 97.8 · ORtg 111.0 / DRtg 117.1 · MPG/usage — Trae Young 34.1/23.0%, Kyshawn George 33.7/23.0%, AJ Dybantsa 34.4/24.2%, Anthony Davis 34.5/27.9%.
- **TOR** · Pace 96.5 · ORtg 114.0 / DRtg 115.0 · MPG/usage — Ja'Kobe Walter 30.9/15.4%, Immanuel Quickley 32.1/23.8%, RJ Barrett 33.6/27.1%, Scottie Barnes 35.0/33.5%.

**Reported availability** · WAS George, Champagnie, Riley, Vukcevic and Watkins out, Davis listed out and away from team. TOR Barnes, Leonard and Jackson-Davis out, Quickley and Bittle questionable. ESPN also lists George and Barnes out and Quickley day-to-day. 

**Model** · WAS 109.71, TOR 114.23 · combined 223.94. Stress test for Toronto creation without Barnes — Quickley effective / limited or unavailable.

| Conditional outcome | Base | Favorable | Adverse |
|---|---:|---:|---:|
| Change in TOR scoring | 0 | +4.98 | -4.70 |
| Primary · TOR winner | 61.8% | 73.6% | 49.5% |
| Runner-up · Under 224.5 combined | 51.3% | 39.9% | 62.0% |

## 6. Boston Celtics vs Chicago Bulls

**01:00 UTC · ESPN 401910222** · Evidence confidence **MODERATE**

Boston’s efficiency edge meets a tired Chicago team whose fast pace lifts the total. Boston can slow the game and Chicago lists two frontcourt players as probable.

| Team | Season | Venue | Last five | Last game (Dec) | Rest days | Adjusted margin |
|---|---|---|---|---|---:|---:|
| [BOS](https://www.basketball-reference.com/teams/BOS/2027.html) 21:10:59 | 24–8 | Away 10–6 | 5–0 | 28 vs CLE 134–120 | 1 | +6.74 |
| [CHI](https://www.basketball-reference.com/teams/CHI/2027.html) 21:11:00 | 13–19 | Home 6–10 | 1–4 | 29 at ATL 111–112 | 0 B2B | -1.67 |

- **BOS** · Pace 96.2 · ORtg 118.5 / DRtg 107.8 · MPG/usage — Jayson Tatum 35.0/33.7%, Derrick White 30.4/19.7%, Payton Pritchard 28.7/21.3%, Paul George 30.5/26.4%.
- **CHI** · Pace 100.6 · ORtg 114.0 / DRtg 117.1 · MPG/usage — Matas Buzelis 28.1/22.4%, Josh Giddey 28.7/20.2%, Norman Powell 29.3/28.7%, Jalen Smith 25.5/19.2%, Nic Claxton 22.2/14.3%.

**Reported availability** · BOS Devin Carter out. CHI Jalen Smith out, Claxton and Zach Collins probable. ESPN agrees on the outs and lists both probable players as day-to-day. 

**Model** · BOS 118.48, CHI 108.23 · combined 226.71. Stress test for Boston conversion against Chicago’s frontcourt — open looks / stronger interior resistance.

| Conditional outcome | Base | Favorable | Adverse |
|---|---:|---:|---:|
| Change in BOS scoring | 0 | +5.22 | -4.02 |
| Primary · BOS winner | 75.2% | 84.8% | 66.0% |
| Runner-up · Over 224.5 combined | 55.1% | 66.6% | 45.8% |

## 7. Philadelphia 76ers vs Phoenix Suns

**02:00 UTC · ESPN 401910223** · Evidence confidence **LOW**

Philadelphia’s short rest makes Phoenix a narrow favorite and both teams average fewer than 98 possessions per 48. The projected total is barely below the threshold and Phoenix is missing defensive personnel.

| Team | Season | Venue | Last five | Last game (Dec) | Rest days | Adjusted margin |
|---|---|---|---|---|---:|---:|
| [PHI](https://www.basketball-reference.com/teams/PHI/2027.html) 21:11:00 | 22–11 | Away 11–5 | 3–2 | 29 at SAC 128–85 | 0 B2B | +0.05 |
| [PHO](https://www.basketball-reference.com/teams/PHO/2027.html) 21:11:00 | 16–16 | Home 8–9 | 3–2 | 28 vs GSW 110–107 | 1 | -0.91 |

- **PHI** · Pace 97.5 · ORtg 114.4 / DRtg 114.2 · MPG/usage — Tyrese Maxey 34.8/27.9%, VJ Edgecombe 34.1/17.8%, LeBron James 32.5/23.1%, Joel Embiid 31.7/29.3%.
- **PHO** · Pace 96.7 · ORtg 115.3 / DRtg 117.0 · MPG/usage — Devin Booker 35.2/30.8%, Miles Bridges 30.1/20.0%, Dillon Brooks 29.1/24.3%, Oso Ighodaro 23.0/11.8%.

**Reported availability** · PHI Embiid, James and Hukporti out. PHO Brooks, Peat and Mark Williams out. ESPN corroborates all six absences. 

**Model** · PHI 110.49, PHO 113.80 · combined 224.28. Stress test for Philadelphia creation without Embiid and James — replacements struggle / guards compensate.

| Conditional outcome | Base | Favorable | Adverse |
|---|---:|---:|---:|
| Change in PHI scoring | 0 | -4.77 | +2.08 |
| Primary · PHO winner | 58.7% | 70.4% | 53.3% |
| Runner-up · Under 224.5 combined | 50.5% | 61.4% | 45.7% |

## 8. Houston Rockets vs Golden State Warriors

**03:00 UTC · ESPN 401910225** · Evidence confidence **LOW**

Houston’s offense leads this matchup and lifts the expected total despite short rest. The Rockets had yet to file and Curry’s absence makes the scoring outlook fragile.

| Team | Season | Venue | Last five | Last game (Dec) | Rest days | Adjusted margin |
|---|---|---|---|---|---:|---:|
| [HOU](https://www.basketball-reference.com/teams/HOU/2027.html) 21:11:00 | 22–10 | Away 8–7 | 2–3 | 29 at LAL 113–131 | 0 B2B | +5.13 |
| [GSW](https://www.basketball-reference.com/teams/GSW/2027.html) 21:11:00 | 16–17 | Home 11–4 | 1–4 | 28 at PHO 107–110 | 1 | -0.33 |

- **HOU** · Pace 97.1 · ORtg 121.1 / DRtg 113.4 · MPG/usage — Kevin Durant 33.2/24.7%, Amen Thompson 32.6/19.3%, Alperen Şengün 33.5/27.2%, Tari Eason 24.3/18.2%.
- **GSW** · Pace 97.8 · ORtg 114.8 / DRtg 115.6 · MPG/usage — Yaxel Lendeborg 32.2/25.6%, Brandin Podziemski 33.3/19.6%, Gui Santos 21.6/17.1%, Stephen Curry 28.5/32.6%.

**Reported availability** · HOU official report pending, ESPN flags Eason and Julian Phillips day-to-day, but the notes concern Tuesday’s absence and a recall respectively. Wednesday availability unknown. GSW Curry, Butler and Melton out on both feeds, Payton and Richard questionable per NBA. NBA also lists Green, Moody and Porzingis away from team. 

**Model** · HOU 113.77, GSW 112.58 · combined 226.35. Stress test for Golden State creation without Curry — replacements struggle / secondary scorers step up.

| Conditional outcome | Base | Favorable | Adverse |
|---|---:|---:|---:|
| Change in GSW scoring | 0 | -3.55 | +7.43 |
| Primary · HOU winner | 53.1% | 62.4% | 33.9% |
| Runner-up · Over 224.5 combined | 54.3% | 46.1% | 70.4% |

## Agent

**Role and model.** One statistics specialist, GPT-6 Codex, using local Python calculations. No parallel agents or independent review. The primary NHL question is whether the side with the higher fitted score reaches three. The second question is whether it wins outright (ML). NBA primaries are outright winners by fitted margin. The second question uses the direction of the fitted total against 224.5, the half-point below the fitted league baseline. The two outcomes in a game are correlated.

**Data checkpoint.** The 636 completed NHL games come from the 32 [club season schedules](https://api-web.nhle.com/v1/club-schedule-season/BUF/20262027) at 21:11:00–21:11:20 UTC, substituting the team abbreviation from the standings for BUF and deduplicating by game ID. Filter to regular season type 2. The 490 NBA games come from the three monthly tables above, excluding the December 11 Cup championship. Games played and wins reconciled for all 16 clubs with standings or team pages. Calculations use final scores including overtime and the official NHL shootout score. A different settlement convention would require recalculation.

**Opponent adjustment and shrinkage.** Fit separate ridge regressions by league for home minus away margin and combined score. Margin equals a home intercept plus home strength minus visitor strength plus a coefficient times the difference in back-to-back indicators. Total uses a league intercept and sums both team effects and both indicators. Both teams enter each game, so beating a strong opponent raises adjusted strength more than the same result against a weak one. All games count equally. Only team coefficients are penalized toward zero. In each team update, its schedule-adjusted residual sum is divided by games plus the fitted penalty. No separate small-sample goalie, venue, rotation or last-five bonus enters the fit.

| Fit | Intercept | B2B coefficient | Ridge penalty | Prediction error SD |
|---|---:|---:|---:|---:|
| NHL margin | 0.064 | −0.699 | 16 | 2.607 |
| NHL total | 6.403 | −0.188 | 256 | 2.100 |
| NBA margin | 1.216 | −3.052 | 16 | 15.044 |
| NBA total | 224.936 | −0.050 | 32 | 17.303 |

**Estimation checkpoint.** Choose the penalty from powers of two from 1 to 256 by minimum pooled squared prediction error on November 15–30 and December 1–14, fitting each time on earlier games only. NHL totals reached the upper grid boundary, so differences between teams in combined scoring have very little influence. Use December 15–29 errors from a fit through December 14 for the sample standard deviations, then refit the means through December 29. Team score means equal half the total plus or minus half the home margin. The NHL single-team SD is 1.671 from pooling both sides’ score errors.

**Scenarios and probability.** For the named team, subtract its fitted score from actual scoring in each game. Take overlapping five-game averages, center on their mean and use the inclusive 25th and 75th percentiles as stress shifts. Assign the favorable end according to the primary outcome. The other team's score mean and both error scales stay fixed. The named lineup mechanisms illustrate those shifts. Their causal size and likelihood are unknown. For each row use the standard normal CDF of the distance above the threshold divided by the relevant error SD, reversing the distance for unders. Outright wins use the selected team's margin above zero. No push cases. Normal tails approximate discrete scoring, especially imperfectly in hockey.

**Calibration warning.** On December 15–29, NHL team overs cleared 65/101 against a mean modeled 71.4%, and NHL winners hit 57/101 against 58.7%. NBA winners hit 74/110 against 61.9%, totals 59/110 against 56.3%. This is a diagnostic using the same window for error scales. It is too short to establish calibration. Small differences around 50% are unresolved. Confidence concerns the primary evidence, with Boston–Chicago moderate because efficiency, adjusted strength and rest align. Other games carry greater lineup, model or close-margin risk. Display precision is for comparing scenarios.

**Access and remaining gaps.** One request per source. NBA [schedule feed](https://cdn.nba.com/static/json/staticData/scheduleLeagueV2.json) 21:10:50 and [game page](https://www.nba.com/games?date=2026-12-30) 21:11:00, [advanced teams](https://www.nba.com/stats/teams/advanced) 21:10:50 and [player usage](https://www.nba.com/stats/players/usage) 21:11:00 returned 403. The ESPN schedule and Basketball Reference tables supplied the missing fields. The [injury index](https://official.nba.com/nba-injury-report-2026-27-season/) 21:10:50 returned 403, but the league PDF worked. The [transactions page](https://www.nba.com/players/transactions) 21:14:41 and [Warriors news](https://www.nba.com/warriors/news) 21:14:41 returned 403, leaving trade completion unverified. The [NHL team summary](https://api.nhle.com/stats/rest/en/team/summary?cayenneExp=seasonId=20262027%20and%20gameTypeId=2) 21:11:20 returned 400, resolved via NHL game feeds. [Daily Faceoff](https://www.dailyfaceoff.com/starting-goalies/2026-12-30) 21:11:36 returned 403, so starter statuses rely on NHL and club texts above. Rolling sources can change. Final starters, late scratches, Houston’s filing, replacement minutes and exact market terms still require a later check.
