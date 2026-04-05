# CHANGELOG

All notable changes to KettleScore are noted here. I try to keep this updated but no promises.

---

## [2.4.1] - 2026-03-18

- Fixed a regression in blind box table assignment that caused judge rotation to skip lane 3 under certain KCBS 6-table configurations — this was silently wrong for a while and I'm embarrassed it took a competition to catch it (#1337)
- MBN whole hog scoring sheet now correctly separates appearance from taste weighted totals in the exported PDF; sanctioning body kept kicking back submissions and I finally figured out why
- Minor fixes

---

## [2.4.0] - 2026-01-09

- Added protest adjudication audit trail export — you can now generate a timestamped PDF of every score change, table reassignment, and override action taken during an event, which is what KCBS actually wants to see (#892)
- Cook team registration portal now supports multi-day event enrollment with per-day category opt-in; a few circuit organizers had been working around this with duplicate entries which was a mess
- Improved judge certification lookup to pull against the current KCBS master roster instead of the local cache, which was getting stale in weird ways
- Performance improvements

---

## [2.3.2] - 2025-10-22

- Patched a divide-by-zero that could crash result tabulation when a disqualified entry was the only submission in a category (#441); edge case but it happened at a 4-team ancillary and that was not a fun support call
- Turn-in time window validation now accounts for events running across a DST boundary, which I genuinely did not think about until someone ran a two-day October event in Tennessee

---

## [2.3.0] - 2025-08-03

- Rewrote the official results PDF renderer — tables render correctly past 30 entries now, previous layout would clip the bottom rows and nobody told me for months
- Added bulk cook team import via CSV with column mapping UI; manually entering 60 teams the night before a championship was the whole reason I built this thing, so this feels good to finally ship (#817)
- Score entry form now flags statistical outliers in real time when a judge's score falls more than 2 standard deviations from the table mean — doesn't block submission, just makes the table captain aware
- Minor fixes