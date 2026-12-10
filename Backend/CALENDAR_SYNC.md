# Calendar sync with serenityhomessafaris.com

Hippo House is also sold on serenityhomessafaris.com. This backend keeps
both sites (and Airbnb) from selling the same night twice.

## What the code does

- **Import (Serenity -> here).** On every Airbnb sync (every
  `AIRBNB_SYNC_MINUTES`, default 15) the backend also reads Serenity's
  iCal feed and merges those nights into `airbnbBlockedDates`, the same
  collection the booking checks and holds already use. Each doc gets
  `source` (`airbnb`, `serenity` or `airbnb+serenity`) and `sources`.
  Status is in `settings/serenitySync`.
- **If Serenity's feed can't be read**, the last known Serenity nights are
  kept and bookings continue. Once the last good read is older than
  `SERENITY_MAX_STALE_HOURS` (default 24), the sync fails and bookings
  pause (same safety rule as for Airbnb).
- **Export (here -> Serenity and Airbnb).** `GET /api/calendar.ics?token=...`
  returns an iCal of confirmed `reservations` and manual `blockedDates`.
  Dates only: no names, contacts or amounts. It never includes the
  imported Airbnb/Serenity nights, so nothing echoes back.

## Environment (Render)

| Variable | Value |
|---|---|
| `SERENITY_ICAL_URL` | Serenity's feed for Hippo House, sent privately by Serenity (contains a token). |
| `HIPPO_ICAL_TOKEN` | A long random secret you create, e.g. `openssl rand -hex 24`. Several may be comma-separated (one per importer) so one can be revoked alone. Unset = export off. |
| `SERENITY_MAX_STALE_HOURS` | Optional, default 24. |

Both features are off until their variable is set.

## After deploying

1. Send Serenity, privately, your export link:
   `https://hippo-house-malindi-website.onrender.com/api/calendar.ics?token=<HIPPO_ICAL_TOKEN>`
2. Add the same link to the Hippo House Airbnb listing(s) under
   Availability -> Connect another calendar, so website bookings also block Airbnb.
3. Check `settings/serenitySync` shows `status: "success"`.

Note: a sleeping Render free instance does not sync. The existing
30-minute freshness check already pauses bookings until it wakes and syncs.
