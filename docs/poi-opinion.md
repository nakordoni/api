# POI Opinion API

Send what your users think about any POI that our APIs return (truck parkings, campsites, camper stops, fuel stations, cameras and more): a star rating with a text opinion, a reply to a published opinion, a helpful / not helpful vote on an opinion, an "overnight stay OK?" vote on the place, photos and short videos (of an opinion or of the place itself, with the position and view direction where the file has it). Opinions, replies, photos and videos are published only after moderation. Uploads are safe to resend: send client_upload_id and keep the file on the device while the answer says retryable (storage full or busy), then send it again after retry_after seconds; action upload_status tells whether uploads are accepted now. Compress on the device before uploading to save call units (see client_checks); larger photos and longer videos are still accepted but compressed or trimmed by the server at more call units. Published content comes back in the truck-route answer on each parking row: opinions (average stars, count, the newest opinions with replies, votes, photos and videos), overnight_votes, place photos and place videos. Wrong position? action propose_location sends a corrected position (lat, lng, optional entrance_lat / entrance_lng, note, photo_id) for a parking row: at most 2000 m from the published point (more: 422 move_too_far), one open proposal per end user and place (a resend replaces it), checked by a moderator before the published position changes. Identify the POI with ext_source and ext_id (ext_id = the id field of the row in our API answer). Send user_ref, your own stable id of the end user: limits and votes count per end user.

**Endpoint:** `GET /api/v2/data/poi-opinion`
**Quota class:** cheap — 1000/day (Explorer), 50000/day (PAYG)

---

## Parameters

| Name | Description |
|------|-------------|
| `action` | (JSON body or query) submit (default) \| reply \| vote \| vote_overnight \| add_photo \| add_place_photo \| add_video \| add_place_video \| upload_status \| propose_location \| mine. |
| `user_ref` | (JSON body or query, required) Your stable id of the end user (1-128 characters; send a hash, not an e-mail). One end user = one vote per opinion / place; per end user per day at most 5 opinions, 20 replies, 200 votes (vote and vote_overnight together) and 20 photos. |
| `ext_source` | (JSON body or query) POI kind as in our answers: parking (truck-route parkings incl. campsite and camper_stop rows), poi, fuel, camera, report, limit, incident. For submit, vote_overnight, add_place_photo, propose_location (parking only). |
| `ext_id` | (JSON body or query) The id field of that POI row in our API answer. |
| `lat` | (JSON body or query) POI latitude — required with lng, name (and country) the first time a POI gets an opinion, vote or place photo. For add_photo: the photo position when the image has no GPS. For propose_location: the proposed new latitude (with lng, required). |
| `lng` | (JSON body or query) POI longitude (see lat). |
| `name` | (JSON body or query) POI name (first use of a POI). |
| `country` | (JSON body or query) POI country ISO code (first use of a POI). |
| `stars` | (JSON body, submit) 1-5. |
| `text` | (JSON body) submit: 10-2000 characters; reply: 2-1000 characters. Texts with offensive words are refused with 422 profanity_needs_edit and the flagged words (nothing is stored). |
| `lang` | (JSON body) Language of the text: en, de, fr, it, pl, uk, ru, cs, sk, ro, hu, bg, mk, ka (default en). |
| `author_name` | (JSON body, optional) Shown name, at most 100 characters (default "Driver"). |
| `recommend` | (JSON body, submit, optional) true / false. |
| `opinion_id` | (JSON body or query) reply / vote / add_photo: the opinion id (vote also takes a reply id). A reply to a reply joins the top opinion (one level). |
| `vote` | (JSON body, vote) up \| down \| none. Changing the vote replaces it; the same vote again changes nothing. |
| `overnight_ok` | (JSON body, vote_overnight) yes \| no \| none — is an overnight stay OK at this place. |
| `image_base64` | (JSON body) One photo, JPEG / PNG / WebP, up to 8 MB as sent; up to 25 MB accepted and re-encoded by the server (JPEG, longest side 2560 px, x2 call units, answer compressed_by_server, original_bytes, stored_bytes; pictures over 24 megapixels are downscaled the same way and the answer adds original_megapixels), at least 200 x 200 px (or the multipart field "image" with the other fields in the query). submit (optional), add_photo (own opinion), add_place_photo (photo of the place). At most 5 photos per end user per place (place and opinion photos together, rejected ones do not count), at most 4 photos per opinion and 20 per end user per day. GPS position, altitude, view direction and capture time are read from the photo EXIF; the published file carries no metadata. |
| `photo_lat` | (JSON body or query) submit / add_place_photo: photo position when the image has no GPS, with photo_lng, photo_heading (0-359) and photo_captured_at (ISO 8601). add_photo uses lat, lng, heading, captured_at. |
| `photo_lng` | (JSON body or query) See photo_lat. |
| `photo_heading` | (JSON body or query) See photo_lat. |
| `photo_captured_at` | (JSON body or query) See photo_lat. |
| `heading` | (JSON body or query) add_photo / add_video: view direction 0-359 when the file has none (add_place_video accepts it too). |
| `captured_at` | (JSON body or query) add_photo / add_video: capture time ISO 8601 when the file has none (add_place_video accepts it too). Always the time the photo / video was TAKEN, also when it is uploaded later. |
| `video` | (multipart form field) add_video (own opinion) / add_place_video (video of the place): ONE video, MP4, MOV or WebM (the file content is checked, not the name), at most 95 MB; up to 60 seconds served as sent, up to 180 seconds accepted and trimmed by the server to the first 60 seconds (x2 call units, answer trimmed_by_server, original_seconds). The other fields go as form fields or in the query. At most 1 video per end user per place (place and opinion videos together, rejected ones do not count), 3 per end user per day. Position, view direction and capture time are read from the video metadata (else lat / lng / heading / captured_at; video_lat ... for add_place_video); the published video is converted to MP4 (H.264, at most 1280 px) and carries no metadata. Published only after moderation. |
| `video_base64` | (JSON body) A small video (at most 8 MB) instead of the multipart field "video". |
| `video_lat` | (JSON body or query) add_place_video: video position when the video has none, with video_lng, video_heading (0-359), video_captured_at (ISO 8601). |
| `video_lng` | (JSON body or query) See video_lat. |
| `video_heading` | (JSON body or query) See video_lat. |
| `video_captured_at` | (JSON body or query) See video_lat. |
| `client_upload_id` | (JSON body or query, optional) add_photo / add_place_photo / add_video / add_place_video: your id of this upload (a UUID, at most 64 characters), kept per end user. Sending the same upload again with the same client_upload_id answers the first result again (same photo / video id, replayed true): nothing is stored twice and no limit counts twice. |
| `entrance_lat` | (JSON body, propose_location, optional) Position of the entrance of the place, with entrance_lng (both or neither). Kept for the moderator; it is not published. |
| `entrance_lng` | (JSON body, propose_location, optional) See entrance_lat. |
| `note` | (JSON body, propose_location, optional) Why the position is wrong, at most 500 characters (shown to the moderator only). |
| `photo_id` | (JSON body, propose_location, optional) Id of an approved photo of this same place that shows the right position (the photo id from the photos[] of the truck-route row). |


## Example

```bash
curl "https://nakordoni.eu/api/v2/data/poi-opinion" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

## Response fields

Inside the `data` object of the envelope. A field is `null`, absent or an empty list when we hold no value for it — never a placeholder.

| Field | Description |
|-------|-------------|
| `data.success` | true when the request was accepted. |
| `data.opinion_id` | submit: id of the new opinion (status pending until moderation). reply: reply_id and the top opinion_id. |
| `data.status` | pending — the opinion / reply / photo is published only after moderation. |
| `data.photos[] / photo` | Photos accepted with the request: id, status pending, width, height, lat, lng, heading, captured_at, geo_source (exif \| client \| none), flags (far_from_poi, future_capture). |
| `data.user_vote` | vote: up \| down \| null after the call; changed, up_votes, down_votes of that opinion. |
| `data.overnight_votes` | vote_overnight: yes, no, last_vote_at of the place; overnight_ok = this end user's vote. |
| `data.video` | add_video / add_place_video: id, status pending, processing queued (converted in the background), duration_s, width, height, lat, lng, heading, captured_at, geo_source (exif \| client \| none), flags (far_from_poi, future_capture). |
| `usage.units` | Only on a call that the server had to compress or trim: the call units of this call (x2 photo compression, x2 video trim), with units_extra and units_reason (photo_server_compress \| video_server_trim); also in the X-Devapi-Units header. |
| `data.replayed` | true when the answer is the stored result of an earlier upload with the same client_upload_id. |
| `data.accepting_uploads` | upload_status (user_ref + ext_source + ext_id, no file): accepting_uploads true \| false, reason (storage_full \| moderation_backlog \| storage_quota \| null), retry_after (seconds or null), photo_slots_left_for_this_place, video_slots_left_for_this_place. Own limit 60 per minute per API key; not counted against opinions or votes. |
| `data.items[]` | mine: the end user's own opinions and replies with their moderation status (pending \| approved \| rejected). |
| `data.proposal_id` | propose_location: id of the proposal, status pending until a moderator rules on it; replaced true when it replaced the open proposal of the same end user for the same place (same proposal_id). Approved: the position in the truck-route parkings[] rows (lat, lon) changes; opinions, photos, videos and votes of the place stay attached. |
| `error.code` | bad_request, user_ref_required, bad_ext_source, bad_ext_id, poi_details_required, bad_stars, bad_text, bad_vote, bad_overnight_ok, bad_photo_geo, bad_video_geo, image_required, video_required, upload_failed, bad_client_upload_id, bad_location, bad_entrance, bad_note, 404 opinion_not_found / poi_not_found, 409 not_approved / opinion_rejected / client_upload_id_used, 413 payload_too_large, 422 move_too_far (the proposed position is over 2000 m from the published one) / location_unchanged / bad_photo_ref / profanity_needs_edit (error.flagged) / not_an_image / not_a_video / unsupported_video_format / video_too_long (over 180 s) (422 = fix the request, error.retryable false), 403 key_blocked (error.action, error.reason: this action is blocked for the API key), 429 rate_limited (per end user per day: 5 opinions, 20 replies, 200 votes; or per API key: opinions 30/min 1000/day, replies 30/min 1000/day, votes 120/min 10000/day, propose_location 30/min 1000/day, 20/day per end user; Retry-After header) / photo_limit_place / photo_limit_opinion / video_limit_place (error.retryable false) / moderation_backlog (too many photos, or 1000 opinions and replies, of this key wait for moderation; Retry-After) / storage_quota (media storage of this key used up), 507 storage_full. storage_full (retry_after 3600), moderation_backlog (3600) and storage_quota (86400) carry error.retry_after (seconds), error.retryable true and a Retry-After header: keep the file on the device and send it again later with the same client_upload_id. |


## Response envelope

```json
{
  "ok": true,
  "api_version": "1",
  "product": "poi-opinion",
  "attribution": "Data by nakordoni.eu",
  "data": [ ... ]
}
```

---

Full docs: https://nakordoni.eu/en/developers/docs#poi-opinion
*Auto-generated 2026-12-01 — regenerate: `sudo -u www-data php /var/www/html/helpers/push_github_docs.php`*