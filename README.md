# Grok for Builders

benjamiam is an EMT and EMS field training officer in the Dallas area, and a self-taught software builder. He works in Cursor, and now in Grok Build, on tools he actually runs: weather dashboards on a Raspberry Pi, and a trading bot he keeps in paper while he tests ideas.

> I work 100 to 120 hours a week. Grok is what makes it possible for me to take an idea and actually see it through.

- GitHub: [benjamiam](https://github.com/benjamiam)
- X: [@ibbenjamiam](https://x.com/ibbenjamiam)

This page is a public overview for reviewers of xAI's [Grok for Builders](https://grok.com/builders) program. The five products below are private. Their source is not in this repository. What is here is what they do, how far along they are, and pictures of the interfaces.

Numbers were measured on 20 December 2026. Rain-Watch is 1.1.42. Weather Scanner is 1.5.70.

## How the work gets done

**Changelogs.** Rain-Watch keeps a Keep a Changelog file, and the dashboard renders it. Forty-three releases landed between 9 November and 18 December 2026. Weather Scanner keeps `CHANGELOG.json` and shows the recent entries in What's New. One hundred eighteen entries, currently 1.5.70. Temp Logger, Nest Runtime, and the trading bot are not version-tagged. Their history is the commit log, and for the bot a large planning directory that is not part of the line counts in the table below.

**Tests.** Temp Logger's offline script does not touch the network (182 checks, all passing on 7 December 2026). Rain-Watch has 121 unittest methods. Weather Scanner has 420 test functions, written to run without the network. The trading bot has 1,896 Go tests and 2,039 Python tests, which is why test code outnumbers production code on that repository. Nest Runtime has no test suite.

**Cadence.** Weather Scanner has been in small releases since late June 2026. Rain-Watch's tagged history is 43 releases from 9 November through 18 December 2026, now at 1.1.42. The trading bot's main branch has been still since 9 November 2026. Draft agent branches continued through 15 December 2026, and the newest one keeps paper trading on a single spot-based rule.

**Cursor and Grok Build.** The recent history is mostly agent work.

- 139 branches are named `cursor/…` (124 of them on Weather Scanner).
- All 136 pull requests across Rain-Watch, Weather Scanner, and the trading bot were opened from a `cursor/` branch, and each body carries a Cursor agent marker.
- 1,246 of 1,996 commits include a `Co-authored-by` trailer. Most of those name a Claude model. Fifteen commits on the trading bot name Cursor directly. Temp Logger has no `cursor/` branches, but 12 of its 22 commits carry a Claude co-author trailer. Nest Runtime has neither agent branches nor co-author trailers.

**One Grok Bot per app.** benjamiam now runs a separate Grok Bot for Rain-Watch, for Weather Scanner, and for the Kalshi 15-minute bot. Each bot launches Grok Build cloud agents to make code changes. The same bot deploys that app to a Raspberry Pi and restarts the service there. Temp Logger is the earlier job: it still runs on a Pi on a timer, and it is not part of this per-app bot setup.

```mermaid
flowchart LR
  A[benjamiam] --> B[Per-app Grok Bot]
  B --> C[Grok Build cloud agent]
  C --> D[GitHub]
  D --> E[Raspberry Pi]
  E --> F[Service restart]
```

Rain-Watch, Weather Scanner, and the Kalshi 15-minute bot each have their own bot on that path.

## All five products

| | Temp Logger | Rain-Watch | Weather Scanner | Kalshi 15-minute bot | Nest Runtime | Total |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Commits on main | 21 | 193 | 423 | 1,206 | 13 | 1,856 |
| Commits, all branches | 22 | 194 | 545 | 1,222 | 13 | 1,996 |
| First commit | 2026-06-27 | 2026-07-08 | 2026-06-27 | 2026-09-12 | 2026-06-29 | 2026-06-27 |
| Latest commit on main | 2026-09-04 | 2026-12-18 | 2026-12-15 | 2026-11-09 | 2026-07-25 | — |
| Latest commit, any branch | 2026-10-23 | 2026-12-18 | 2026-12-19 | 2026-12-15 | 2026-07-25 | 2026-12-19 |
| Tracked files | 37 | 81 | 114 | 1,019 | 24 | 1,275 |
| Production code lines | 3,282 | 12,728 | 22,528 | 49,548 | 1,792 | 89,878 |
| Test code lines | 582 | 2,716 | 6,636 | 79,175 | 0 | 89,109 |
| Tests | 182 checks | 121 | 420 | 3,935 | 0 | — |
| Version | none | 1.1.42 | 1.5.70 | none | none | — |
| Changelog entries | — | 43 | 118 | — | — | — |
| Pull requests | 0 | 2 | 122 | 12 | 0 | 136 |
| `cursor/` branches | 0 | 3 | 124 | 12 | 0 | 139 |

Production and test lines are `cloc` code lines. Comments, blank lines, markdown, planning notes, screenshots, and data files are not in those counts. The Kalshi repository's 1,019 tracked files include 612 planning notes, which are excluded from the line counts. Details are at the bottom.

## Temp Logger

A station-by-station record of the daily high and the daily low for the cities it watches. The point is the sensor and the place: catch a weather station that is malfunctioning, and see the microclimate at that station, including whether it runs warm or cold and how the day usually rises and falls there. That history is written for Weather Scanner, which uses it in its own forecast.

**Features**

- Follows each tracked city at its own station and logs the high and the low next to the National Weather Service forecast and the observation from that sensor.
- Keeps a running warm or cold bias for the station, and checks the sensor when a reading does not fit the recent record.
- Tracks the shape of the local day, including the climb after noon and the overnight cool-down, so a microclimate shows up as a trend.
- Passes that station record through to Weather Scanner's forecasting model.
- A terminal view, a local web dashboard, and a morning summary ranked by how steady each station has been.
- A timer on a Raspberry Pi. A missed run is picked up on the next tick.

A market quote can be stored beside the observation when one is on hand. The log itself is the station's temperature trend.

**Stack.** Python, SQLite, a stdlib web server, and a systemd timer.

**Status.** Private and in service as a scheduled job. Main last moved on 4 September 2026 (21 commits, from 27 June 2026). One other branch was touched on 23 October 2026. There are no release tags and no pull requests. The offline suite is one script with 182 checks; that suite passed when these notes were prepared. The pictures below use a small synthetic database (New York, Dallas–Fort Worth, and Miami), not a live scan.

**Code.** 3,282 production lines (Python 3,210, shell 72) and 582 test lines, across 37 tracked files.

### Temp Logger pictures

The web UI has a single dark theme. The terminal view is the same sample database.

<table>
<tr><th></th><th>Desktop, 1440×900</th><th>Phone, 390×844</th></tr>
<tr>
<td>Web dashboard</td>
<td><img src="screenshots/templogger/web-desktop.png" alt="Temp Logger web dashboard on a desktop" width="440"></td>
<td><img src="screenshots/templogger/web-mobile.png" alt="Temp Logger web dashboard on a phone" width="170"></td>
</tr>
<tr>
<td>Terminal dashboard</td>
<td><img src="screenshots/templogger/cli-desktop.png" alt="Temp Logger terminal dashboard" width="440"></td>
<td><img src="screenshots/templogger/cli-mobile.png" alt="Temp Logger terminal dashboard on a narrow screen" width="170"></td>
</tr>
</table>

## Rain-Watch

A live dashboard for a fixed roster of 39 NWS/ASOS stations. Each station gets a 50-mile scan of NOAA MRMS radar, refreshed about every two minutes, and the cards are ordered by rain arriving soonest. The point is to see rain developing at the station a Kalshi daily or weekend rain market settles on.

**Features**

- Cards are ordered by rain arriving soonest. Groups run Nearby, Likely, Raining, then Dry. Rain likely is a dry station whose chance of rain today, from now until local midnight, is 30% or higher. Dry stations are compact chips.
- Each card is map-first. A city badge, the rain percent, a status dot, and Pin sit on the map, leaving most of it clear, with a thin hourly sparkline underneath. Details show on hover or in the opened station.
- The opened station fills the panel width. The hourly chart is taller, with readable 12px time labels. On a phone the map is a square that fills the drawer.
- The top grid leads with pinned stations, then the soonest arrivals. Pin does not open the station.
- Compare pins two to four stations as side-by-side radars. Only a pinned or visible radar animates.
- Radar sits on a basemap (coastlines, water, state borders, major roads, and town labels), drawn once per station. Panels have rounded corners.
- Desktop Full Screen uses an uncropped 3× map, a station-facts column, and a full-width hourly band. On a phone the view still fits with no scrolling. Overlays share one light 12% tint and no blur, so the radar keeps its shape.
- The table is an eight-column ledger. The expanded card has no inner scrollbar. On a desktop the radar is on the left and the graph is on the right, with Close in the header. On a phone the card is compact. Opening a row does not jump the page.
- Hide rained, shared by Cards and Table, hides a station once its gauge confirms at least 0.01 in today, even if rain is likely tomorrow. A trace stays visible and gets a Trace chip. A footer lists the stations that hide. The day's gauge total is rebuilt each scan from reports since local midnight, and a later report cannot lower the saved maximum.
- Columbus and Indianapolis stay on Cards and Table, with their settlement reports and nearest radar, and stay off the Hourlys list.
- Frosted glass is a toggle. Off, panels use the theme's solid color.
- Eleven themes. Skyclock follows the viewer's local time. Akane is a fixed madder-root gradient.
- What's New is read from the changelog. The running version is a `VERSION` file.

**Stack.** Python, FastAPI, and a no-build front end (HTML, CSS, and JavaScript). It is meant to run on a Raspberry Pi. `demo` mode never calls the radar feed and is what these pictures use. The LIVE badge in the screenshots is that demo feed.

**Status.** Private and active. Version 1.1.42, dated 18 December 2026, is the current main. Since 1.1.40 the opened station fills the panel, the hourly chart is taller with 12px time labels, and Rain likely uses a 30% chance of rain from now until local midnight. The changelog records 43 releases from 1.1.0 (9 November 2026) through 1.1.42. Main has 193 commits, from 8 July 2026. Two pull requests, both opened from `cursor/` branches by a Cursor agent: one merged, one still open. Three `cursor/` branches are still on the remote.

**Code.** 12,728 production lines (Python 6,268, JavaScript 4,561, CSS 1,753, HTML 114, shell 32) and 2,716 test lines. 121 unittest methods in 14 files. 81 tracked files.

### Rain-Watch themes

Skyclock in these shots is Midnight. The Cards view is 1.1.42: map-first tiles on a basemap, corner badges, and a thin hourly strip, ordered by rain arriving soonest. Rain likely shows Newark, West Palm Beach, and Lexington, whose chance of rain from now until local midnight is at least 30%. Milwaukee, Phoenix, and San Diego stay Dry: their remaining chance today is under 30%, even where the 24-hour badge is higher. Compare is Radar Ops with Chicago O'Hare, Dallas, and New York pinned. The opened station and the expanded table card show the full-width map and the taller hourly chart. Full Screen shows the facts column and the full-width hourly band.

<table>
<tr><th>Theme</th><th>Desktop, 1440×900</th><th>Phone, 390×844</th></tr>
<tr><td>Radar Ops</td><td><img src="screenshots/rain-watch/radar-ops-desktop.png" alt="Rain-Watch, Radar Ops, desktop" width="440"></td><td><img src="screenshots/rain-watch/radar-ops-mobile.png" alt="Rain-Watch, Radar Ops, phone" width="170"></td></tr>
<tr><td>Daylight</td><td><img src="screenshots/rain-watch/daylight-desktop.png" alt="Rain-Watch, Daylight, desktop" width="440"></td><td><img src="screenshots/rain-watch/daylight-mobile.png" alt="Rain-Watch, Daylight, phone" width="170"></td></tr>
<tr><td>Dark Neon</td><td><img src="screenshots/rain-watch/dark-neon-desktop.png" alt="Rain-Watch, Dark Neon, desktop" width="440"></td><td><img src="screenshots/rain-watch/dark-neon-mobile.png" alt="Rain-Watch, Dark Neon, phone" width="170"></td></tr>
<tr><td>Midnight Blue</td><td><img src="screenshots/rain-watch/midnight-blue-desktop.png" alt="Rain-Watch, Midnight Blue, desktop" width="440"></td><td><img src="screenshots/rain-watch/midnight-blue-mobile.png" alt="Rain-Watch, Midnight Blue, phone" width="170"></td></tr>
<tr><td>Forest</td><td><img src="screenshots/rain-watch/forest-desktop.png" alt="Rain-Watch, Forest, desktop" width="440"></td><td><img src="screenshots/rain-watch/forest-mobile.png" alt="Rain-Watch, Forest, phone" width="170"></td></tr>
<tr><td>Sunset</td><td><img src="screenshots/rain-watch/sunset-desktop.png" alt="Rain-Watch, Sunset, desktop" width="440"></td><td><img src="screenshots/rain-watch/sunset-mobile.png" alt="Rain-Watch, Sunset, phone" width="170"></td></tr>
<tr><td>Slate</td><td><img src="screenshots/rain-watch/slate-desktop.png" alt="Rain-Watch, Slate, desktop" width="440"></td><td><img src="screenshots/rain-watch/slate-mobile.png" alt="Rain-Watch, Slate, phone" width="170"></td></tr>
<tr><td>High Contrast</td><td><img src="screenshots/rain-watch/high-contrast-desktop.png" alt="Rain-Watch, High Contrast, desktop" width="440"></td><td><img src="screenshots/rain-watch/high-contrast-mobile.png" alt="Rain-Watch, High Contrast, phone" width="170"></td></tr>
<tr><td>Christmas</td><td><img src="screenshots/rain-watch/christmas-desktop.png" alt="Rain-Watch, Christmas, desktop" width="440"></td><td><img src="screenshots/rain-watch/christmas-mobile.png" alt="Rain-Watch, Christmas, phone" width="170"></td></tr>
<tr><td>Skyclock</td><td><img src="screenshots/rain-watch/skyclock-desktop.png" alt="Rain-Watch, Skyclock, desktop" width="440"></td><td><img src="screenshots/rain-watch/skyclock-mobile.png" alt="Rain-Watch, Skyclock, phone" width="170"></td></tr>
<tr><td>Akane</td><td><img src="screenshots/rain-watch/akane-desktop.png" alt="Rain-Watch, Akane, desktop" width="440"></td><td><img src="screenshots/rain-watch/akane-mobile.png" alt="Rain-Watch, Akane, phone" width="170"></td></tr>
<tr><td>Compare</td><td><img src="screenshots/rain-watch/compare-desktop.png" alt="Rain-Watch Compare, three pinned radars, desktop" width="440"></td><td><img src="screenshots/rain-watch/phone-radars-mobile.png" alt="Rain-Watch phone radar grid" width="170"></td></tr>
<tr><td>Full Screen</td><td><img src="screenshots/rain-watch/fullscreen-desktop.png" alt="Rain-Watch Full Screen with the hourly strip, desktop" width="440"></td><td><img src="screenshots/rain-watch/fullscreen-mobile.png" alt="Rain-Watch Full Screen on a phone" width="170"></td></tr>
<tr><td>Table</td><td><img src="screenshots/rain-watch/table-desktop.png" alt="Rain-Watch expanded table card, desktop" width="440"></td><td><img src="screenshots/rain-watch/table-mobile.png" alt="Rain-Watch expanded table card on a phone" width="170"></td></tr>
<tr><td>Opened station</td><td><img src="screenshots/rain-watch/opened-desktop.png" alt="Rain-Watch opened Dallas station, desktop" width="440"></td><td><img src="screenshots/rain-watch/opened-mobile.png" alt="Rain-Watch opened Dallas station on a phone" width="170"></td></tr>
<tr><td>Rain likely</td><td><img src="screenshots/rain-watch/rain-likely-desktop.png" alt="Rain-Watch Rain likely group, desktop" width="440"></td><td><img src="screenshots/rain-watch/rain-likely-mobile.png" alt="Rain-Watch Rain likely group on a phone" width="170"></td></tr>
</table>

## Weather Scanner

A temperature scanner for a fixed set of U.S. stations. It blends National Weather Service observations and forecasts with Open-Meteo models, and it reads Temp Logger's per-station history into that forecast. It can optionally add Wethr, Tomorrow.io, and Kalshi bracket prices. A phone-friendly dashboard shows today's high and the overnight low, and a separate view of tomorrow.

**Features**

- One long-running process writes the page and serves it.
- Today and Tomorrow. Forecast confidence, a projection chart, surrounding stations, and a short explanation of which estimate still has weight.
- The high is a blend of a solar rise from the morning low and the NWS forecast, shifted by how the day has compared with the hourly forecast, then capped by wind, soil, rain, and the temperature already observed.
- The overnight low is a blend of physics, climatology, persistence, and model guidance.
- Sixteen themes, including Skyclock (the default, following the local sun) and Akane.
- On a phone, the filters fold into the header and each station is one line.
- What's New is the last releases from `CHANGELOG.json`, opened from the version number.

**Stack.** Python. The dashboard markup is generated by the same program. Optional vendor keys are not required: without them the process keeps the free sources and skips the market signals. These pictures were rendered from six synthetic stations (Dallas–Fort Worth, Chicago O'Hare, Miami, Denver, Seattle, and Central Park). They are not a live scan. The bias strip along the bottom is the page's built-in sample ticker.

**Status.** Private and the most active of the five. Version 1.5.70, dated 15 December 2026, with 118 changelog entries. Since 1.5.66 the releases keep station names visible in the list, link four markets and drop O'Hare from that set, stop one slow fetch from stalling the scan, and publish each station as it finishes. Main has not moved since that release, so the pictures below are still the earlier synthetic shots. Main has 423 commits, from 27 June 2026. The newest commit on any branch is 19 December 2026. 122 pull requests, every one opened from a `cursor/` branch by a Cursor agent: 120 merged, one still open, one closed without merging. 124 `cursor/` branches are still on the remote. The private repository name is `weather_scanner`.

**Code.** 22,528 production lines and 6,636 test lines, all Python. 420 test functions in 49 files. 114 tracked files, 20 of them planning notes excluded from the line count.

### Weather Scanner themes

Skyclock in these shots is First Light, a Central morning. The phone shots show the folded header and the one-line station list.

<table>
<tr><th>Theme</th><th>Desktop, 1440×900</th><th>Phone, 390×844</th></tr>
<tr><td>Skyclock</td><td><img src="screenshots/weather-scanner/skyclock-desktop.png" alt="Weather Scanner, Skyclock, desktop" width="440"></td><td><img src="screenshots/weather-scanner/skyclock-mobile.png" alt="Weather Scanner, Skyclock, phone" width="170"></td></tr>
<tr><td>Akane</td><td><img src="screenshots/weather-scanner/akane-desktop.png" alt="Weather Scanner, Akane, desktop" width="440"></td><td><img src="screenshots/weather-scanner/akane-mobile.png" alt="Weather Scanner, Akane, phone" width="170"></td></tr>
<tr><td>Default</td><td><img src="screenshots/weather-scanner/default-desktop.png" alt="Weather Scanner, Default, desktop" width="440"></td><td><img src="screenshots/weather-scanner/default-mobile.png" alt="Weather Scanner, Default, phone" width="170"></td></tr>
<tr><td>Dark Neon</td><td><img src="screenshots/weather-scanner/dark-neon-desktop.png" alt="Weather Scanner, Dark Neon, desktop" width="440"></td><td><img src="screenshots/weather-scanner/dark-neon-mobile.png" alt="Weather Scanner, Dark Neon, phone" width="170"></td></tr>
<tr><td>Daylight</td><td><img src="screenshots/weather-scanner/daylight-desktop.png" alt="Weather Scanner, Daylight, desktop" width="440"></td><td><img src="screenshots/weather-scanner/daylight-mobile.png" alt="Weather Scanner, Daylight, phone" width="170"></td></tr>
<tr><td>80s</td><td><img src="screenshots/weather-scanner/synthwave-desktop.png" alt="Weather Scanner, 80s, desktop" width="440"></td><td><img src="screenshots/weather-scanner/synthwave-mobile.png" alt="Weather Scanner, 80s, phone" width="170"></td></tr>
<tr><td>ASCII Terminal, color</td><td><img src="screenshots/weather-scanner/ascii-color-desktop.png" alt="Weather Scanner, ASCII Terminal, color, desktop" width="440"></td><td><img src="screenshots/weather-scanner/ascii-color-mobile.png" alt="Weather Scanner, ASCII Terminal, color, phone" width="170"></td></tr>
<tr><td>ASCII Terminal, green</td><td><img src="screenshots/weather-scanner/ascii-mono-desktop.png" alt="Weather Scanner, ASCII Terminal, green, desktop" width="440"></td><td><img src="screenshots/weather-scanner/ascii-mono-mobile.png" alt="Weather Scanner, ASCII Terminal, green, phone" width="170"></td></tr>
<tr><td>ASCII Terminal, amber</td><td><img src="screenshots/weather-scanner/ascii-amber-desktop.png" alt="Weather Scanner, ASCII Terminal, amber, desktop" width="440"></td><td><img src="screenshots/weather-scanner/ascii-amber-mobile.png" alt="Weather Scanner, ASCII Terminal, amber, phone" width="170"></td></tr>
<tr><td>ASCII Terminal, red</td><td><img src="screenshots/weather-scanner/ascii-red-desktop.png" alt="Weather Scanner, ASCII Terminal, red, desktop" width="440"></td><td><img src="screenshots/weather-scanner/ascii-red-mobile.png" alt="Weather Scanner, ASCII Terminal, red, phone" width="170"></td></tr>
<tr><td>BBS ANSI</td><td><img src="screenshots/weather-scanner/bbs-desktop.png" alt="Weather Scanner, BBS ANSI, desktop" width="440"></td><td><img src="screenshots/weather-scanner/bbs-mobile.png" alt="Weather Scanner, BBS ANSI, phone" width="170"></td></tr>
<tr><td>Oklahoma State</td><td><img src="screenshots/weather-scanner/osu-desktop.png" alt="Weather Scanner, Oklahoma State, desktop" width="440"></td><td><img src="screenshots/weather-scanner/osu-mobile.png" alt="Weather Scanner, Oklahoma State, phone" width="170"></td></tr>
<tr><td>Midnight Bloom</td><td><img src="screenshots/weather-scanner/midnight-bloom-desktop.png" alt="Weather Scanner, Midnight Bloom, desktop" width="440"></td><td><img src="screenshots/weather-scanner/midnight-bloom-mobile.png" alt="Weather Scanner, Midnight Bloom, phone" width="170"></td></tr>
<tr><td>Peacock</td><td><img src="screenshots/weather-scanner/peacock-desktop.png" alt="Weather Scanner, Peacock, desktop" width="440"></td><td><img src="screenshots/weather-scanner/peacock-mobile.png" alt="Weather Scanner, Peacock, phone" width="170"></td></tr>
<tr><td>Electric Dream</td><td><img src="screenshots/weather-scanner/electric-dream-desktop.png" alt="Weather Scanner, Electric Dream, desktop" width="440"></td><td><img src="screenshots/weather-scanner/electric-dream-mobile.png" alt="Weather Scanner, Electric Dream, phone" width="170"></td></tr>
<tr><td>Christmas</td><td><img src="screenshots/weather-scanner/christmas-desktop.png" alt="Weather Scanner, Christmas, desktop" width="440"></td><td><img src="screenshots/weather-scanner/christmas-mobile.png" alt="Weather Scanner, Christmas, phone" width="170"></td></tr>
</table>

## Kalshi 15-minute bot

A trading bot for Kalshi's 15-minute up/down markets, written in Go. It watches spot price on an independent feed, decides when a YES or NO position is allowed, and manages the exit. A hard max-loss and a hard max-bet are applied before an order can be built.

**Features**

- A non-scrolling terminal UI (Bubble Tea) with the book, feed health, and the session.
- A read-only web dashboard. It reads the bot's own log and trade record. It does not reach the exchange.
- An offline check of the bot's books against fill and settlement records, and a backtester that replays recorded sessions.
- Paper mode and live mode are separate. New ideas land as log-only shadows before they can place a paper trade.

**Stack.** Go for the bot, the terminal UI, and the dashboard. Python for offline research scripts. SQLite for the trade record. YAML for configuration. No release tags.

**Status.** Private. Main has 1,206 commits, from 12 September 2026 through 9 November 2026. Agent branches continued through 15 December 2026. Twelve pull requests, all from `cursor/` branches and all opened by a Cursor agent: one merged, eleven open, ten of those still drafts. The newest draft keeps paper trading on one spot-based rule and retires the older paper entry rules. That change is not on main, so the pictures below are unchanged. The bot is treated as paper research. These pictures are the project's own synthetic UI fixtures, not a live session. A note in the dashboard fixture that cited an account balance was removed before the screenshot. The prices in the terminal fixture are placeholders, and the banner says paper trading.

**Code.** 49,548 production lines (Go 28,328, Python 20,978, shell 141, YAML 59, SQL 42) and 79,175 test lines (Go 59,395, Python 19,501, plus 279 lines of HTML fixtures). 1,896 Go `Test` functions and 2,039 Python `test_` functions. 1,019 tracked files, 612 of them planning notes excluded from the line counts. Twelve `cursor/` branches.

### Kalshi 15-minute bot pictures

The dashboard fixture is wide, so the phone shot is the same page at 390×844. The terminal shots use the project's 100-column and 80-column text fixtures.

<table>
<tr><th></th><th>Desktop, 1440×900</th><th>Phone, 390×844</th></tr>
<tr>
<td>Web dashboard</td>
<td><img src="screenshots/kalshi15-bot/dashboard-desktop.png" alt="Kalshi bot read-only dashboard, synthetic fixture, desktop" width="440"></td>
<td><img src="screenshots/kalshi15-bot/dashboard-mobile.png" alt="Kalshi bot read-only dashboard, synthetic fixture, phone" width="170"></td>
</tr>
<tr>
<td>Terminal UI</td>
<td><img src="screenshots/kalshi15-bot/tui-desktop.png" alt="Kalshi bot paper-trading terminal, wide fixture" width="440"></td>
<td><img src="screenshots/kalshi15-bot/tui-narrow-mobile.png" alt="Kalshi bot paper-trading terminal, narrow fixture" width="170"></td>
</tr>
</table>

## Nest Runtime

A home dashboard that lines up heating and cooling runtime with the outdoor weather, one zone at a time. It is built for a house with two independent gas furnaces and air conditioners. From that record it estimates how fast each zone loses heat, the outdoor temperature where the equipment breaks even, and whether a change is a sudden fault or a slow drift. Runtime becomes a season cost and a short forecast.

**Features**

- A card per zone: heat-loss rate, balance point, season cost, how tightly the fit holds, and short-cycling.
- An energy signature, daily runtime against outdoor temperature. The slope is the heat-loss rate. Where the line crosses zero is the balance point.
- A control chart of weather-normalized residuals, so a step change separates from gradual drift.
- Monthly cost, and a 7-day forecast of runtime and spend.
- A synthetic season, so the page runs with no thermostat account. A separate logger can later write live status and hourly weather into the same tables.

**Stack.** Python standard library, SQLite, and a small HTML dashboard. Charts load in the browser. No third-party Python packages.

**Status.** Private. The repository is `nest_runtime`. Main has 13 commits, from 29 June 2026 through 25 July 2026, and that is the only branch. No pull requests, no release tags, and no test suite. The pictures are the synthetic season, not a live thermostat. A footer line that named a weather station was left off these shots.

**Code.** 1,792 production lines (Python 1,212, JavaScript 390, CSS 110, HTML 73, shell 7) across 24 tracked files.

### Nest Runtime pictures

One dark dashboard. The top is the zone summary. Below it, the signature, the residual chart, monthly cost, and the 7-day forecast.

<table>
<tr><th></th><th>Desktop, 1440×900</th><th>Phone, 390×844</th></tr>
<tr>
<td>Zone summary</td>
<td><img src="screenshots/nest-runtime/dashboard-desktop.png" alt="Nest Runtime zone summary on a desktop, synthetic season" width="440"></td>
<td><img src="screenshots/nest-runtime/dashboard-mobile.png" alt="Nest Runtime zone summary on a phone, synthetic season" width="170"></td>
</tr>
<tr>
<td>Charts</td>
<td><img src="screenshots/nest-runtime/charts-desktop.png" alt="Nest Runtime energy signature and cost charts on a desktop" width="440"></td>
<td><img src="screenshots/nest-runtime/charts-mobile.png" alt="Nest Runtime energy signature and cost charts on a phone" width="170"></td>
</tr>
</table>

## How the numbers were counted

- Commits on main: `git rev-list --count main`.
- Commits on all branches: `git rev-list --count --all`, so a commit reachable from more than one branch is counted once.
- Dates are the commit timestamps on those histories.
- Tracked files: `git ls-files` on main.
- Lines: `cloc` 1.98, the `code` column only. Test files are `tests/`, `test_*.py`, `*_test.go`, and `testdata/`. Everything else in the code set is production. Excluded from both: `.planning`, `docs`, `screenshots`, the Rain-Watch design handoff, `fixtures`, vendored directories, markdown, JSON, and images.
- Tests: `check(` calls in Temp Logger, `def test_` in Python, and `func Test` in Go.
- Pull requests and `cursor/` branches were counted from the GitHub repository, including open, merged, and draft requests.
