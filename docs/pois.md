# Driver POIs API

Truck parkings (14k+), free showers, services and supermarkets across Europe with coordinates. Results are sorted closest-first with distance_km. Locate by lat/lon or by city (+country).

**Endpoint:** `GET /api/v1/data/pois`
**Quota class:** cheap — 1000/day (Explorer), 50000/day (PAYG)

---

## Parameters

| Name | Description |
|------|-------------|
| `type` | parking\|autohof\|truck_stop\|shower\|restaurant\|supermarket\|industrial (comma-separable) |
| `lat` | Latitude |
| `lon` | Longitude |
| `city` | City name — alternative to lat/lon, resolved to coordinates |
| `country` | ISO-2 country code, disambiguates city (e.g. city=Brest needs FR vs BY) |
| `radius` | Radius km (default 25, max 150) |
| `limit` | Max results (default 50, max 500) |
| `lang` | Language for country names (default en) |


## Example

```bash
curl "https://nakordoni.eu/api/v1/data/pois?type=parking&lat=50.7&lon=23.9&radius=50" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

## Response fields

Inside the `data` object of the envelope. A field is `null`, absent or an empty list when we hold no value for it — never a placeholder.

| Field | Description |
|-------|-------------|
| `data.pois[].id` | POI ID, with type — which of the requested types this one is. |
| `data.pois[].name` | Name, with address. |
| `data.pois[].lat` | Coordinates, with lng and distance_km from the search point. |
| `data.pois[].country` | ISO-2 country, with country_code and country_name. |
| `data.pois[].amenities` | v2: array of amenity tokens: only facilities we hold as PRESENT (a facility a feed lists as absent is never included). The key is absent when we hold none. Same vocabulary as truck-parkings, e.g. toilets, shower, washing, restaurant, food, shop, fuel, diesel, adblue, lpg, ev_charging, wifi, atm, security, cctv, fenced, lighting, parking, truck_access, open_24h, accessible. v1 keeps its frozen list unchanged. |
| `data.pois[].details` | v2 only. Object with only the facts we hold: capacity (int), fee (bool), opening_hours (OSM-style string, "24/7" when always open), surface, lit (bool), phone, brand, services (English labels, e.g. "Truck wash"), parking_booking ("none" \| "possible" \| "required"). Omitted when we hold none. |
| `data.total_found` | Matches inside the radius; limit is how many were returned. search_location echoes the point searched. |


## Response envelope

```json
{
  "ok": true,
  "api_version": "1",
  "product": "pois",
  "attribution": "Data by nakordoni.eu",
  "data": [ ... ]
}
```

---

Full docs: https://nakordoni.eu/en/developers/docs#pois
*Auto-generated 2026-12-01 — regenerate: `sudo -u www-data php /var/www/html/helpers/push_github_docs.php`*