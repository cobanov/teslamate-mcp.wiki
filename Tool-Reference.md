# Tool Reference

57 tools: 47 predefined queries, 2 built-ins, and 8 MCP Apps chart tools. A 58th, `set_charging_cost`, appears when [write tools](Write-Tools) are enabled.

Every predefined tool accepts **optional filters** — `car_name` (case-insensitive substring match) almost everywhere, plus `days` windows, `limit` caps, and per-tool thresholds where they make sense. Calling a tool with no arguments returns the full classic report, so nothing you already had breaks.

A few tools need one argument: an id for the detail and route tools, `distance_km` for `get_trip_energy_estimate`, and `fuel_price_per_liter` for `get_fuel_savings`.

Run `teslamate-mcp list-tools` to print the live list with each tool's parameters.

## Vehicle

| Tool | Parameters | Returns |
|---|---|---|
| `get_basic_car_information` | `car_name` | Model, trim, colour, marketing name, supercharging status |
| `get_current_car_status` | `car_name` | What the car is doing now (driving, charging, online, asleep, or offline) and since when, plus the latest position: battery level, range, odometer, outside temperature, climate state, nearest address |
| `get_software_update_history` | `car_name` | Every firmware version with install dates |

## Units

Every tool returns metric values (km, km/h, °C, bar, m, Wh/km) and rated range, and the charts stay metric. This tool tells the assistant which units to answer in.

| Tool | Parameters | Returns |
|---|---|---|
| `get_unit_preferences` | none | The units set in TeslaMate: length (km or mi), temperature (C or F), pressure (bar or psi), preferred range (rated or ideal), and language. Its description carries the conversion factors |

## Battery & health

| Tool | Parameters | Returns |
|---|---|---|
| `get_battery_health_summary` | `car_name` | Latest snapshot: battery level, rated/ideal/estimated range, health percentage |
| `get_battery_degradation_over_time` | `car_name`, `days` | Monthly rated-range trend |
| `get_battery_capacity_trend` | `car_name`, `days`, `min_soc_delta` | Usable capacity in kWh estimated from charging sessions (energy added ÷ SOC gained). A real energy-based degradation signal rather than a rated-range heuristic |
| `get_daily_battery_usage_patterns` | `car_name`, `days`, `min_swing_pct` | Daily SOC swing, highs and lows |
| `get_soc_hygiene` | `car_name`, `days` | Share of samples above 80% and below 20% SOC — battery-care habits |
| `get_tire_pressure_weekly_trends` | `car_name`, `days` | Weekly average pressure per corner |

## Sleep & state

TeslaMate logs whether each car is online, asleep, or offline. These tools read that log. Many cars report offline rather than asleep while sleeping, so read both as not awake.

| Tool | Parameters | Returns |
|---|---|---|
| `get_state_history` | `car_name`, `days` | Per car and local day: hours online, asleep, and offline, driving and charging hours, idle awake hours (online while parked and not charging), wake-ups, and the share of the day asleep or offline |
| `get_idle_awake_periods` | `car_name`, `days`, `min_idle_minutes`, `limit` | The online periods that kept the car awake while parked, longest idle time first, with where it was parked |

## Timeline

| Tool | Parameters | Returns |
|---|---|---|
| `get_timeline` | `car_name`, `start_date`, `end_date`, `min_park_minutes`, `limit` | What the car did, in order: drives, charging sessions, the time parked between them, and software updates, with local times, places, battery %, kWh, cost, and the ids for follow-up tools. Defaults to the last 7 local days |

## Driving

| Tool | Parameters | Returns |
|---|---|---|
| `get_monthly_driving_summary` | `car_name`, `days` | Trips, distance, driving time, average outside temperature, and max speed per month |
| `get_daily_driving_patterns` | `car_name`, `days` | Distance by day of week |
| `get_drive_summary_per_day` | `car_name`, `days`, `limit` | One row per day with totals |
| `get_longest_drives_by_distance` | `car_name`, `days`, `min_distance_km`, `limit` | Longest drives with start/end locations |
| `get_total_distance_and_efficiency` | `car_name`, `days` | Lifetime (or windowed) drive count, total and average distance, average outside temperature, and average max speed |
| `get_period_comparison` | `car_name`, `days` | Last N days vs the N days before, one row per metric, with percent change |
| `get_activity_report` | `period`, `year`, `month`, `car_name` | A month by day or a year by month: drives, distance, driving hours, consumption, charging sessions, kWh added, cost, and outside temperature, with empty days included. Defaults to the current month |

## Trips

TeslaMate ends a drive every time the car parks, so one journey with a break and a charging stop is several drives. The trip tools merge a car's consecutive drives while each stop in between stays short: up to `max_stop_minutes` (default 30) without charging, or `max_charging_stop_minutes` (default 120) when the car charged during the stop. Overnight stops end a trip. `trip_id` is the trip's first drive id; any drive id in the trip also works.

| Tool | Parameters | Returns |
|---|---|---|
| `get_trips` | `car_name`, `start_date`, `end_date`, `min_distance_km`, `min_legs`, `location`, `limit`, `order_by`, `max_stop_minutes`, `max_charging_stop_minutes` | One row per trip: legs, stops and charging stops, distance, driving and stopped time, moving speed, battery % at start and end, kWh added on the way, ascent and descent. `location` matches any place the trip passed through |
| `get_trip_details` | `trip_id`, `max_stop_minutes`, `max_charging_stop_minutes` | The trip's drives and stops in order, with where and how long each stop lasted, and kWh and battery % for charging stops |
| `get_trip_route` | `trip_id`, `max_points`, `max_stop_minutes`, `max_charging_stop_minutes` | Downsampled GPS track across all the trip's drives, with elevation and the stop before each leg |

## Range estimate

| Tool | Parameters | Returns |
|---|---|---|
| `get_trip_energy_estimate` | `distance_km`, `outside_temp_c`, `start_soc`, `highway`, `car_name`, `days` | Expected and conservative (90th percentile) Wh/km from this car's own drives at a similar outside temperature, energy needed, usable capacity, full-battery range, and battery % on arrival. `highway=true` uses only long drives averaging 70 km/h or more. Elevation and wind are not modelled |

## Efficiency

| Tool | Parameters | Returns |
|---|---|---|
| `get_efficiency_by_month_and_temperature` | `car_name`, `days` | Average outside temperature, distance, and drive count per month |
| `get_average_efficiency_by_temperature` | `car_name`, `days` | Trip count, average distance, and range used as a percentage of distance, per temperature band |
| `get_unusual_power_consumption` | `car_name`, `days`, `threshold_pct`, `limit` | Drives whose range used exceeds `threshold_pct` (default 150) of the distance driven, highest first |
| `get_drive_efficiency_points` | `car_name`, `days`, `min_distance_km`, `limit` | One row per drive: outside temperature, distance, average speed, and Wh/km |

## Elevation

`get_drive_details` and `get_trips` report ascent and descent; `get_drive_route` and `get_trip_route` report elevation per point.

| Tool | Parameters | Returns |
|---|---|---|
| `get_efficiency_by_elevation` | `car_name`, `days`, `min_distance_km` | Wh/km by net climb per km (downhill to uphill), per car, against the car's flat drives. Net climb because GPS noise inflates ascent and descent alike |

## Charging

| Tool | Parameters | Returns |
|---|---|---|
| `get_all_charging_sessions_summary` | `car_name`, `days` | Session count, total energy, total cost |
| `get_charging_by_location` | `car_name`, `days`, `limit` | Energy and sessions grouped by address |
| `get_charging_by_geofence` | `car_name`, `days` | Totals per TeslaMate geofence (Home/Work/…) plus an "Ungeofenced" bucket, with the number of sessions that have no cost |
| `get_charging_efficiency` | `car_name`, `days` | kWh added vs kWh drawn, split AC and DC |
| `get_vampire_drain` | `car_name`, `days`, `min_gap_hours`, `limit` | Rated range lost while parked between drives, excluding gaps containing a charge |

## Costs

A session with no recorded cost counts as unknown, not free: averages per kWh use only the sessions that have a cost, and the reports say how many sessions lack one.

| Tool | Parameters | Returns |
|---|---|---|
| `get_charging_costs` | `group_by`, `car_name`, `start_date`, `end_date` | Cost breakdown grouped by month, location, or car, with the number of sessions that have no cost |
| `get_charging_cost_estimates` | `car_name`, `start_date`, `end_date`, `location`, `charger_type`, `price_per_kwh`, `session_fee`, `limit` | An estimated cost for each session with none, from the first basis that applies: free Supercharging, `price_per_kwh`, the geofence tariff, the median price paid at the same address, or the median price for the same charger type |
| `get_fuel_savings` | `fuel_price_per_liter`, `fuel_consumption_l_per_100km`, `electricity_price_per_kwh`, `car_name`, `days` | What the same distance would have cost in fuel against what charging cost, per car, with cost per 100 km both ways and a coverage figure when some sessions have no cost |

## Fast charging

A session is DC when a sample came from a fast charger, or had no AC phases while power flowed. A Tesla fast charger is `supercharger`; any other is `other_dc`.

| Tool | Parameters | Returns |
|---|---|---|
| `get_fast_charging_sessions` | `car_name`, `days`, `location`, `charger_type`, `order_by`, `limit` | DC sessions with charger type, connector, peak and average power, average power across 20-80%, minutes from 20% to 80%, whether the battery heater ran, and cost |
| `get_fast_charging_by_location` | `car_name`, `days`, `location`, `charger_type`, `min_sessions`, `order_by`, `limit` | The same per location and charger type, with price per kWh: which fast chargers are fastest and cheapest for your car |
| `get_charging_curve_comparison` | `charging_process_ids`, `car_name`, `location`, `charger_type`, `limit` | Power against battery % for several sessions, for overlaying their curves. Without ids it takes the latest DC sessions matching the filters |

## Locations

| Tool | Parameters | Returns |
|---|---|---|
| `get_most_visited_locations` | `car_name`, `days`, `limit` | Addresses ranked by visit count |
| `get_visited_places` | `car_name`, `days`, `min_arrivals`, `limit` | Places the car parked at, with coordinates, arrivals, hours parked, charging sessions and kWh there, and the last arrival |

## Search & detail

Use the search tools to find an id, then the detail tools to drill in.

| Tool | Parameters | Returns |
|---|---|---|
| `search_drives` | `car_name`, `start_date`, `end_date`, `min_distance_km`, `max_distance_km`, `location`, `limit`, `order_by` | Matching drives with ids |
| `search_charging_sessions` | `car_name`, `start_date`, `end_date`, `location`, `min_energy_kwh`, `limit` | Matching sessions with ids |
| `get_drive_details` | `drive_id` | Full statistics for one drive, including ascent and descent |
| `get_drive_route` | `drive_id`, `max_points` | Downsampled GPS track points, with elevation |
| `get_charging_curve` | `charging_process_id`, `max_points` | Downsampled power and SOC curve |

## MCP Apps

Interactive counterparts of eight query tools. Each takes the same parameters as its backing query. On Apps-capable clients they render a chart inline in the conversation; everywhere else they return exactly the same rows as their backing query.

| Tool | Backing query | Chart |
|---|---|---|
| `show_charging_curve` | `get_charging_curve` | Power and SOC against time |
| `show_charging_curve_comparison` | `get_charging_curve_comparison` | Several sessions' power against battery %, overlaid, with the highest peak and the best 20-80% average called out |
| `show_battery_degradation` | `get_battery_degradation_over_time` | Multi-car monthly trend with per-car deltas |
| `show_drive_route` | `get_drive_route` | Route over a basemap with start/end markers, a scale bar, and an elevation profile linked to the map on hover |
| `show_trip_route` | `get_trip_route` | The whole trip over a basemap, with a marker at every stop, charging stops highlighted, and an elevation profile |
| `show_activity_report` | `get_activity_report` | Monthly or yearly dashboard: totals, plus bar and line charts per day or month |
| `show_visited_places` | `get_visited_places` | Map of where the car parks, sized by arrivals, charging places highlighted |
| `show_efficiency_vs_temperature` | `get_drive_efficiency_points` | Every drive's Wh/km against outside temperature, sized by distance, with the average per 5 °C band and the cold-weather penalty |

The route, trip, and places maps draw a low-detail basemap (Esri gray canvas, light or dark to match the client). The viewer's browser fetches the tiles, which tells Esri the rough area being viewed; set `MAP_TILES=false` to keep the maps offline (see [Configuration](Configuration)).

The charts do not render through the Cloudflare MCP Server Portal, which rewrites `ui://` resource URIs. Connect through Cloudflare Access directly instead; see [Deployment](Deployment).

## Built-ins

| Tool | Parameters | Returns |
|---|---|---|
| `get_database_schema` | `table`, `refresh` | Compact table list, full column detail for one table, or a forced re-read after DDL changes |
| `run_sql` | `query` | Executes a custom `SELECT` or `WITH … SELECT` |

`run_sql` runs inside a PostgreSQL `READ ONLY` transaction that is always rolled back, with `statement_timeout`, `lock_timeout`, and a row cap: the query runs through a server-side cursor and at most `CUSTOM_SQL_ROW_LIMIT` rows are fetched, whatever `LIMIT` it has. Even SQL that gets past the Python-side checks cannot modify the database.

## Server instructions

The server sends MCP `instructions`, which clients hand to the model once per connection: how to read units, UTC timestamps against `REPORT_TIMEZONE`, and unknown costs, plus a short map from kind of question to tool (trips vs drives, sleep, range planning, charging, costs, overviews, and charts vs their data twins). Cost writes are mentioned only when they are enabled.

## Prompts

Eleven one-click workflows that name the tools to call, in order:

| Prompt | Arguments | What it does |
|---|---|---|
| `status_report` | none | What the car is doing, where it is, battery level, climate state, and firmware |
| `summarize_driving` | `window` (default "last 30 days") | Driving totals, peak day, and the longest journeys |
| `analyze_battery_health` | none | Capacity trend, rated-range degradation, and the charging habits behind them |
| `analyze_charging` | none | Where and how fast the car charges, AC vs DC losses, and costs, with missing costs estimated |
| `find_anomalies` | none | Unusual consumption, checked against weather, tire pressure, hills, and sleep |
| `weather_efficiency` | none | How temperature changes consumption, and the expected winter range loss |
| `diagnose_sleep` | `days` (default 14) | Why the car is not sleeping or loses battery while parked |
| `plan_trip` | `destination` (required), `outside_temp_c` | Whether a drive is possible on the current charge, from the car's own history |
| `review_trip` | `which` (default "the latest trip") | One road trip: legs, stops, charging, and energy |
| `monthly_recap` | `month` (default "this month") | A month's driving, charging, costs, and places |
| `charging_costs_and_savings` | `fuel_price_per_liter`, `fuel_consumption_l_per_100km` (default 7) | What charging cost, with missing costs estimated, compared with a petrol car |

Enabling write tools adds a twelfth, `backfill_costs_from_receipts`.

## Resources

- `teslamate://queries` — the catalog of predefined queries
- `teslamate://queries/{name}`: one query's SQL
- `ui://` resources backing each MCP App, one per chart, served at `ui://teslamate/<hash>/<name>.html`. A changed view gets a new hash and so a new URI, while unchanged views stay cacheable
