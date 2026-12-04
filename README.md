# Lap

Local-first running tracker. No account, GPS, backend or telemetry.

## Deploy

Settings → Pages → Deploy from a branch → main → / (root) → Save.

## Use

Track distance is fixed at 300 m per lap (10 laps = 3 km). Existing and imported distances are recalculated from saved lap counts; elapsed times and notes are unchanged.

Open the site, configure goals and shift anchor, then add plans and logs. Data stays in localStorage in the browser. Export JSON regularly; clearing browser data may erase records. Import lap.plan.v1 for plans or lap.training.v1 for backups. Plan import does not modify logs. Older v1 backups remain importable; only running settings, plans and records are retained. No personal records are committed.

Offline support requires a successful initial HTTPS visit. Browser and device testing remain pending.
