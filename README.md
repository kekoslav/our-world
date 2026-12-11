# OUR WORLD 5.0 — The Golden Ticket

Start: `python3 -m http.server 8000` in this folder; open http://localhost:8000. Deploy all files together to a free static host, e.g. GitHub Pages. No dependencies or server database.

## Organizer (private gift setup)
Tap N&K in the header after the Christmas reveal. PIN: **2612**. Change it in `index.html` (function `enterOrganizer`) before deployment if desired. This is a convenience gate, not security; the code and prize are visible in the static source. Reorder unfinished missions with arrows; the final memory stays last. Completed missions and photos are not moved. Close the dialog to exit organizer mode.

## Missions
10 sequential photo missions. Taste requires food and rating 1–10; Guardian requires 1540; language requires matching three meanings; final requires three short answers. Photos are compressed and stored locally in IndexedDB. The app checks a photo is present, not its content or location. The reward appears automatically when the tenth mission is saved, with 5.5 seconds of confetti (unless reduced-motion is enabled). The Golden Ticket can be reopened in Passport.

## Storage
Version 5 uses a separate database because the mission set has changed. Old v4 backups are not accepted; keep them separately. Export v5 backup from Album and restore on another device manually. No cross-device sync. Clearing site data may erase memories. A public static site is not private access control; do not put actual booking references or personal photos in the repository.

## Test
JavaScript syntax and isolated mission logic tested (progress, locked missions, answers, reordering, backup and reward eligibility). Test real photo uploads, offline and Safari on the intended iPhone before gifting.

5.2: same v5 database and backups. Organizer: test mode is session-only; test mission uploads are real local entries until reset. Reward preview does not grant a reward. Reset deletes all local entries, countries and progress after confirmation. New missions open on 26 Feb 2027 17:15 UTC (scheduled arrival); organizer test mode bypasses this. Map search uses Polish labels and retains original data keys. No external dependencies.

5.2: Three distinct illustrated gift scenes, safer reveal save, hidden upcoming mission before arrival, improved mobile spacing and reward styling. Same database and reset.


## 5.3 Emotional Edition
Same IndexedDB and backup schema (v5). Adds mission-specific congratulations, stamp impact, private letter, PNG ticket and ten-photo postcard (both unlocked only after all missions), neutral link metadata, typed RESET confirmation and non-destructive replay. Optional agadir.jpg: see PHOTO-CREDITS.md. No remote photo request; offline SVG fallback. Test iPhone PNG downloads and HEIC decoding on target device.


## 6.0 – Usability release
Sticky close button on dialogs, explicit return to passport after reward, close via Escape, confetti cleanup and mobile sizing. Existing IndexedDB schema unchanged. Keep your existing agadir.jpg and correct photo attribution.
