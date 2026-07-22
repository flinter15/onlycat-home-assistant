# Changelog

## v2.0.9
### Reconcile missed push events
- Remember a bounded set of successfully processed event IDs per flap
- Replay every unseen event from the latest gateway page after reconnecting
- Reconcile the latest event page every 15 minutes to repair silent push gaps
- Fetch summaries only for unseen events and retry incomplete summaries later
---

## v2.0.8
### Recover dropped cloud connections
- Detect a missing Socket.IO namespace before sending API calls
- Reconnect with a single-flight exponential backoff loop
- Restore live subscriptions through the existing reconnect listeners
- Retry a call once when `BadNamespaceError` proves it was not sent
---

## v2.0.7
### Backfill complete event history
- Page backwards through gateway history using OnlyCat's `beforeGlobalId` cursor
- Add an explicit, manual-only `all_history` option
- Deduplicate paginated events and stop safely if a cursor does not advance
- Preserve base event data when an old detailed summary is unavailable
- Throttle gateway page and summary requests to at most one per second
---

## v2.0.6
### Retain exact event-summary attribution
- Publish event-summary RFID, direction, and action details on the flap event entity
- Fetch the latest event summary after reconnecting
- Add a bounded, throttled manual action to backfill gateway history into Recorder
- Keep historical replay isolated from live pet and device state
---

## v2.0.5
### Update dependencies
- Bump pytest-asyncio from 1.3.0 to 1.4.0 (#142)
- Bump actions/checkout from 6.0.2 to 6.0.3 (#141)
- Bump home-assistant/actions (#146)
- Bump pytest from 9.0.3 to 9.1.0 (#148)
- Bump python-socketio from 5.16.2 to 5.16.3 (#149)
### Reduce errors on camera stream and event summaries
- Stream Validation & Bug Fixes (#137)
---

## v2.0.4
### Update to HA 2026.5.3
- Introduce release mechanism and versioning
- Update test dependencies
- Fix translations on setup screen
---
