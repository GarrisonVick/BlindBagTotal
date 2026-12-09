# Blind Bag Tracker

Fast North Carolina duck blind bag tracker. Tap a hunter, tap the bird. Every tap is checked against NC daily limits and species caps. Shows legal shooting hours for the nearest town, a shooting-time countdown, and a daily bag limits card. Works offline after the first load.

## Put it on your phone
1. Repo **Settings → Pages** → Branch **main**, folder **/(root)** → Save.
2. On your iPhone, open the Pages link in **Safari while you have signal** and wait a few seconds.
3. **Share → Add to Home Screen.** It now opens from the icon, full screen, even with no signal.

## Updating
- Edit `index.html`, then change `VERSION` in `sw.js` (e.g. `bbt-v1` → `bbt-v2`) so phones pick up the new version.
- Limits are from the NCWRC 2026–27 migratory game bird proclamation. They must be updated every season.

## Notes
- Counts are saved on the phone only. One person in the blind keeps the tally for everyone.
- Each hunter can only fill their own bag; party hunting migratory birds is illegal.
- Always confirm rules at ncwildlife.gov before hunting.
