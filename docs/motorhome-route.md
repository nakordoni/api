# Motorhome Route API

Motorhome routing API for private motorhomes (beta). Send origin, destination, weight and the size of your motorhome and get a route that keeps to every height, weight, width, length and axle-load limit and every "no trucks" / weight-category sign, with motorhome tolls priced per country (VAT included, truck rates never used), motorhome speed limits per country and weight class in the ETA, campsites, camper stops, parkings and priced fuel stations along the line, border crossings with their wait, and dated driving bans that still apply to your weight. include=rest gives a motorhome break and overnight plan (recommendations, not EU 561/2006); include=fuel_plan plans where to refuel. Same engine and same answer as the Truck Route API with vehicle_type=motorhome, with its own daily allowance.

**Endpoint:** `GET /api/v2/data/motorhome-route`
**Quota class:** mhroute — 1000/day (Explorer), 50000/day (PAYG)

---

## Parameters

| Name | Description |
|------|-------------|
| `from` | Origin as lat,lon (required unless from_city is given), e.g. 52.2297,21.0122 |
| `to` | Destination as lat,lon (required unless to_city is given) |
| `from_city` | Origin city name instead of coordinates (add from_country for accuracy) |
| `from_country` | ISO 3166-1 alpha-2 country of from_city, e.g. PL |
| `to_city` | Destination city name instead of coordinates |
| `to_country` | ISO 3166-1 alpha-2 country of to_city |
| `via` | Up to 5 waypoints as lat,lon\|lat,lon |
| `vehicle_type` | Optional. motorhome (the default and only value). Any other value, e.g. truck, is rejected with 400; use truck-route for trucks. |
| `height` | Vehicle height in metres (1.0–5.0) |
| `weight` | Gross vehicle weight in tonnes (1–60), required: speed limits, signs, toll classes and bans depend on it |
| `length` | Vehicle length in metres (2–30) |
| `width` | Vehicle width in metres (1.0–3.5) |
| `axle_load` | Axle load in tonnes (1–20) |
| `axles` | Number of axles (2–12); used for routing and for motorhome toll classes |
| `trailers` | Number of trailers (0–3); a trailer changes which bans apply (Austria and Slovakia) and toll classes |
| `hazmat` | Dangerous goods: 0 (default), 1 = ADR load with class not given, or a comma list of ADR classes 1–9 and/or explosive, gas, flammable, flammable_solid, oxidizing, poison, radioactive, corrosive, harmful_to_water |
| `adr_tunnel` | ADR tunnel restriction code of the load: B, C, D or E. Tunnels whose category forbids it are avoided (implies hazmat) |
| `avoid` | Comma list of tolls, ferries, motorways, borders, tunnels, unpaved, low_emission_zones |
| `emission_class` | Vehicle emission class euro0 … euro6; used for low-emission-zone checks and distance-toll rates (AT, CZ, SI, BG; Euro 6 assumed when not sent) |
| `alternatives` | Number of alternative routes, 0–2 (default 0; routes without via points only) |
| `geometry` | polyline5 (default), polyline6 or geojson |
| `arrive_at` | Wanted arrival as RFC 3339; the departure is planned backwards including breaks and rests (instead of depart_at) |
| `route_type` | fastest (default) or eco |
| `include` | Comma list of fuel, parking, rest (default: fuel, parking). rest = the motorhome break and overnight plan (only when sent). weigh is not offered (warning include_not_available). Add fuel_plan (needs tank_l) for refuelling stops |
| `corridor_km` | Max distance from the route for fuel, parking and weigh stations, 0.2–5 km (default 2) |
| `fuel` | Fuel grades to price, comma list (default diesel) |
| `tank_l` | include=fuel_plan: usable tank size in litres, 20–1500 (required with fuel_plan) |
| `consumption_l100` | include=fuel_plan: consumption in litres per 100 km, 3–60 (default 13) |
| `start_fuel_pct` | include=fuel_plan: tank level at departure in %, 5–100 (default 100) |
| `reserve_pct` | include=fuel_plan: the plan never lets the tank drop below this %, 5–50 (default 15). The grade planned is the first one in fuel |
| `rest_every_min` | include=rest: a break after at most this many minutes of driving, 60–300 (default 150, a recommendation: private motorhomes up to 7.5 t have no binding driving-time law) |
| `break_min` | include=rest: break length in minutes, 5–120 (default 20) |
| `day_drive_max_min` | include=rest: overnight stop when the day's driving reaches this many minutes, 120–720 (default 540 = 9 h, a recommendation, not a legal limit) |
| `night_min` | include=rest: minimum overnight stop length in minutes, 60–900 (default 600) |
| `night_start_after` | include=rest: HH:MM local time, 12:00–21:30 (default 17:00). When the day would run past 22:00, the overnight stop is placed at a parking reached between this time and 22:00 (local time at the stop), within the break and daily-driving limits |
| `night_end_not_before` | include=rest: HH:MM local time, 04:00–11:00 (default 07:00, a recommendation). An overnight stop never ends before this time at the stop location; it is lengthened instead |
| `goods_or_towing` | include=rest: 0 or 1 (default 0). Send 1 when the motorhome carries goods or tows (own car, trailer, horse). With weight over 7.5 t, EU 561/2006 is then applied on the EU/EEA parts of the route: a 45-minute break after at most 4 h 30 of driving, at most 9 h driving per day (the 10 h extension is not planned), a daily rest of at least 11 h; those rows have rule eu561_motorhome. The 15 + 30 split break is not planned; weekly limits are not checked. Not applied in Switzerland (low to medium confidence) and outside EU/EEA. At or below 7.5 t, or with 0, the motorhome plan is unchanged |
| `depart_at` | Departure as ISO 8601 with time zone, up to 14 days ahead (default: now) |
| `aliases` | Accepted for easy switching: depart → depart_at, departAt, arriveAt, vehicleHeight, vehicleWidth, vehicleLength, vehicleWeight (kg or t), vehicleAxleWeight / axleWeight → axle_load, vehicleNumberOfAxles / axleCount → axles, vehicleTrailers → trailers, vehicleAdrTunnelRestrictionCode → adr_tunnel, vehicleEmissionClass → emission_class, maxAlternatives → alternatives, waypoints → via |
| `traffic` | forecast (default), live or off. forecast = learned recurring congestion + live traffic near the departure + roadworks, closures and weather at the passing time; live = current traffic without the learned pattern; off = no traffic layer (free-flow drive time) |
| `lang` | Language code for names and messages (default en) |
| `crew` | Truck only (EU 561/2006 driver hours): not accepted, 400 bad_request. Use truck-route for trucks. |
| `driven_since_break_min` | Truck only (EU 561/2006 driver hours): not accepted, 400 bad_request. Use truck-route for trucks. |
| `driven_today_min` | Truck only (EU 561/2006 driver hours): not accepted, 400 bad_request. Use truck-route for trucks. |
| `driven_week_min` | Truck only (EU 561/2006 driver hours): not accepted, 400 bad_request. Use truck-route for trucks. |
| `driven_last_week_min` | Truck only (EU 561/2006 driver hours): not accepted, 400 bad_request. Use truck-route for trucks. |
| `reduced_daily_rests_used` | Truck only (EU 561/2006 driver hours): not accepted, 400 bad_request. Use truck-route for trucks. |
| `extended_days_used` | Truck only (EU 561/2006 driver hours): not accepted, 400 bad_request. Use truck-route for trucks. |
| `last_weekly_rest_end` | Truck only (EU 561/2006 driver hours): not accepted, 400 bad_request. Use truck-route for trucks. |
| `reduced_weekly_ok` | Truck only (EU 561/2006 driver hours): not accepted, 400 bad_request. Use truck-route for trucks. |


## Example

```bash
curl "https://nakordoni.eu/api/v2/data/motorhome-route?from=47.8095,13.0550&to=46.0569,14.5058&weight=4.8&height=3.2&length=7.65&width=2.34&axles=2" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

## Response fields

Inside the `data` object of the envelope. A field is `null`, absent or an empty list when we hold no value for it — never a placeholder.

| Field | Description |
|-------|-------------|
| `data.route` | distance_m, duration_s (pure driving), geometry (format in geometry_format), bbox, countries (ISO codes in order), departure_at, toll_distance_m, fuel_l, ascent_m, descent_m, legal, avoid; with arrive_at also arrive_at_requested. |
| `data.route.country_split[]` | Per country in route order: country, km, duration_min. |
| `data.route.low_emission_zones_avoided[]` | Only with avoid=low_emission_zones: zones the route was moved out of (name, country); low_emission_zones_on_route[] lists any that could not be avoided. |
| `data.tolls` | Motorhome tolls: currency (EUR), priced true, vat included, total_eur, complete, by_country[] for every country on the line (country, system: none, exempt, vignette, distance, flat_daily or section; category, km_toll, amount in EUR incl. VAT or null when not priced yet, currency, priced, status confirmed or likely, tariff, period for vignettes, reference = official operator page, note), objects[] (bridges with their own toll, priced per crossing), coverage_note. complete is false when any country or crossing is not priced. Classes follow weight (up to / over 3.5 t), height and axles. Truck (HGV) rates are never used. |
| `data.vehicle` | The vehicle as understood: height_m, weight_t, length_m, width_m, axle_load_t, axles, trailers, emission_class, type = motorhome, beta: true and beta_note. |
| `data.alternatives[]` | Only with alternatives: distance_m, duration_s, forecast_duration_s (with traffic), tolls (currency, total_eur, complete, by_country) and geometry for each alternative route. Alternatives are planned without time-dependent restrictions and are not ban-checked; the main route is. Empty when no reasonable alternative exists. |
| `data.route.restriction_hits[]` | Restrictions for this vehicle still on the line: kind, name, country, at_km. A zone that holds one of your via points is entered only on the legs into and out of that via: it is listed with exempt=true and reason=via_inside_zone and does not make route.legal false. |
| `data.route.truck_bans[]` | Dated driving bans on the route with applies (false where the ban does not apply to a motorhome of this weight) and motorhome_note: name, kind, country, details, min_weight_t, window_from, window_to, eta_at_ban, eta_at_ban_free, km_from_start, applies, active, avoided. |
| `data.route.border_crossings[]` | Crossings on the route: name, ppid, from_country, to_country, lat, lon, km_from_start, status; wait_min = time on the exit side + the entry side at the planned arrival (wait_at), null when neither side is measured (wait_minutes = same value, legacy name); wait_sides[] (side country, role exit\|entry, ppid, min, basis live\|forecast, note when not measured); wait_notes[]; wait_capped (a side over 48 h is planned at 48 h); registration_required = an electronic-queue lane: register before arriving. v2: the time to get a slot is not included in the wait. v3: Ukraine-exit truck lanes use the eCherha published wait as wait_min (fresh data only, never capped; entry side included; stale = wait_min null + warning echerha_wait_unverified) and add registration_wait_minutes, registration_wait_source (echerha), registration_wait_at, registration_note (localized) and registration_url. |
| `data.route.warnings[]` | code and message, e.g. motorhome_beta, include_not_available, restrictions_on_route, low_emission_zone_on_route, closure_on_route, tolls_not_fully_avoided, arrive_at_not_reachable. |
| `data.route.closures_on_route[]` | German motorways: closures, roadworks and traffic warnings within 150 m of the line whose time window overlaps the moment the truck passes: type (closure, roadwork, warning), road, title, km_from_start, eta, from, to, full_closure, lorry_specific (text names lorries or a weight limit), lat, lon. The route is not changed around them. |
| `data.traffic_forecast` | Unless traffic=off: model, mode, duration_base, duration_s_free, duration_s_forecast, delay_s (recurring, live, roadworks, weather, total), hotspots[] (km_from_start, km_to, eta, delay_s, reason recurring\|live\|roadworks\|lane_closure\|closure\|weather, label, road, confidence low\|medium\|high, dow_hour, delay_by_reason, country; jam_frequency and road_condition where known), weather_on_route[], closures_avoided[], recommended_alternative (a forecast-faster alternative is only recommended — the primary route is never swapped), coverage (how much data backed the plan, with a note), calc_ms. The forecast timeline drives the ETA, rest plan, ban timing and border-wait timing. A planning estimate; data collection started in September 2026. |
| `data.rest_plan[]` | Only with include=rest (motorhome recommendations, not EU 561/2006): type break or overnight, start_at, end_at, duration_min, km_from_start, parking (a parkings[] row or null), reason, rule (motorhome, or eu561_motorhome with goods_or_towing=1 over 7.5 t in EU/EEA), drive_before_min, tz (time zone of the stop), start_local and end_local (local time at the stop), warning (no_parking_in_window when no parking was found before the stop was due; the stop is then at the due point). Stops are placed at the most suitable parking before they are due, never later: rest areas, Autohof and truck stops with services first, lorry-only parkings last; overnight stops prefer toilets, showers, water, RV dump and electricity. Overnight rows also carry country (ISO 3166-1 alpha-2), hint (overnight-parking hint for that country in English, or null) and hint_confidence (high, medium, low or null). Hints are information from secondary sources, not legal advice and never a ban; local signs and municipal rules apply. Examples: PT 48 h in the same municipality, not in protected, Natura 2000 or coastal zones; NL municipal, usually up to 3 days; DE one night to restore fitness to drive; DE, ES, FR, IT, NL and DK no camping setup (awning, chairs, tables). In HR, SI, IS and ME (low confidence) campsites, aires and camper stops in our parking data rank first for the overnight stop; other parkings are still used when none is in reach. Default values (150 min, 9 h, 07:00) are recommendations, not legal limits. |
| `data.assumptions[]` | With include=rest: the break and overnight values used (sent or default) and how stops are placed, in plain text. |
| `data.rest_warnings[]` | With include=rest: code, km_from_start, message, e.g. no_parking_in_window when a stop had to be placed at the due point. |
| `data.fuel_plan` | Only with include=fuel_plan: grade, tank_l, consumption_l100, start_fuel_pct, reserve_pct, stops[] (km_from_start, station = a fuel_stations[] row, litres, est_price_per_l, est_cost and currency in the station currency, est_cost_eur, price_updated_at, fuel_left_on_arrival_pct, below_reserve when no station was in range), total_litres, total_est_cost (EUR, priced stops only), total_currency, fuel_left_at_destination_pct, warnings[] (code, km_from_start, message: fuel_gap, no_station_to_destination, price_unknown). Each stop is the cheapest station per litre within range that keeps the reserve; it buys enough to reach a cheaper station further on, or the destination, else a full tank. stops is empty when the tank covers the trip. |
| `data.waits[]` | Forced waits on the timeline: ban_wait (a driving ban) and border_wait, same shape as rest_plan. |
| `data.eta` | Arrival time including driving, the motorhome breaks and overnight stops (include=rest), ban waits and border waits; with driving_time_min and total_time_min. |
| `data.fuel_stations[]` | name, brand, lat, lon, country, km_from_start, distance_from_route_km, detour_km, prices[] (fuel_type, price, currency, stale), price_updated_at. A fuel price last confirmed more than 90 days ago is not returned (the same rule as the fuel products; see Price age on the fuel-stations page). |
| `data.parkings[]` | name, type (parking, rest_area, truck_stop, autohof, campsite, camper_stop), lat, lon, country, km_from_start, distance_from_route_km, detour_km, capacity, secure, amenities[], opening_hours; id = the ext_id of this place for the POI Opinion API (ext_source parking: opinions with stars and recommend, overnight votes, photos, videos); user opinions, overnight_votes and photos where we hold them (approved content only); camper_summary on some rows = our summary of what users say about the place. Sending include replaces the default (fuel, parking): with include=rest also send parking (include=parking,rest) to keep parkings[]. rest_plan[].parking is the same row with the same id. |
| `data.coverage` | corridor_km, countries_on_route, fuel_grades, fuel countries with sparse or no price data, truncated lists, measured_at. |
| `data.resolved_locations` | Only with from_city/to_city: query, lat, lon, label of the geocoded point. |
| `data.disclaimer` | The rest plan is a planning aid with recommended values, not legal advice. |
| `data.attribution` | List of credits to display: always "Data by nakordoni.eu". |


## Response envelope

```json
{
  "ok": true,
  "api_version": "1",
  "product": "motorhome-route",
  "attribution": "Data by nakordoni.eu",
  "data": [ ... ]
}
```

---

Full docs: https://nakordoni.eu/en/developers/docs#motorhome-route
*Auto-generated 2026-12-01 — regenerate: `sudo -u www-data php /var/www/html/helpers/push_github_docs.php`*