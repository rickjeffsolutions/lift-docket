# CHANGELOG

All notable changes to LiftDocket are documented here.

---

## [2.4.1] - 2026-03-31

- Fixed a nasty edge case where permit renewal calculations were off by one day for jurisdictions that observe DST differently (looking at you, Arizona) — closes #1421
- Patched the AHJ report ingester to handle the new column format that NYC DOB quietly pushed in their March export update
- Minor fixes

---

## [2.4.0] - 2026-02-14

- Added 90-day compliance horizon view to the portfolio dashboard — you can now filter by unit type (traction, hydraulic, escalator) and sort by days-to-expiry across all buildings at once, which is basically the feature everyone's been asking for since launch (#1337)
- Violation history now carries forward penalty amounts from prior inspection cycles so building managers can see cumulative exposure, not just the most recent write-up (#892)
- Reworked the inspector scheduling module to avoid double-booking conflicts when multiple buildings in the same portfolio share a preferred vendor; the old behavior was silently dropping the second appointment which was bad
- Performance improvements

---

## [2.3.2] - 2025-11-03

- Emergency patch for the jurisdiction sync job that was failing silently on Chicago and Toronto feeds after their respective portal updates in late October — affected users would have had stale permit data for up to 72 hours, sorry about that (#1388)
- Tightened up the 30/60/90 day alert emails so they actually respect the per-building notification preferences instead of just blasting the account owner every time

---

## [2.2.0] - 2025-08-19

- Rolled out initial support for ingesting modernized inspection report formats from California DOSH and British Columbia Safety Authority — took longer than expected because BC's PDF export is genuinely cursed (#441)
- Added a bulk CSV export for violation history so compliance teams can pull everything into their own reporting tools without screenshotting individual unit pages
- Minor fixes