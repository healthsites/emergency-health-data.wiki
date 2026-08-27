Quick-reference links to live `healthsites.io` facility maps for the river corridor affected by the 26 August 2026 glacier collapse and flash flood along the Nepal–Tibet border (Lhende Khola → Bhote Koshi → Trishuli River). Intended for first responders and coordinating agencies to quickly locate mapped health facilities near affected settlements.

**Note:** these links open `healthsites.io`'s place-search map view. Coverage depends on existing OpenStreetMap data for each area — a missing pin means a facility may be unmapped, not that none exists. Cross-check with the datasets in [Related Datasets](#related-datasets) below.

## Facility Maps by Location

River corridor, border (north) to downstream (south):

| Location | District / Region | Map Link |
|---|---|---|
| Kyirong | Tibet Autonomous Region (China), border | https://healthsites.io/map?place=Kyirong |
| Rasuwagadhi | Rasuwa, Nepal — border crossing | https://healthsites.io/map?place=Rasuwagadhi |
| Timure | Rasuwa | https://healthsites.io/map?place=Timure |
| Dhunche | Rasuwa — district HQ | https://healthsites.io/map?place=Dhunche |
| Ramche | Rasuwa | https://healthsites.io/map?place=Ramche |
| Betrawati | Rasuwa / Nuwakot border | https://healthsites.io/map?place=Betrawati |
| Trishuli Bazar | Nuwakot | https://healthsites.io/map?place=Trishuli%20Bazar |
| Devighat | Nuwakot | https://healthsites.io/map?place=Devighat |
| Bidur | Nuwakot — district HQ | https://healthsites.io/map?place=Bidur |
| Kalikasthan | Nuwakot | https://healthsites.io/map?place=Kalikasthan |

## District-Level Overviews

| District | Map Link |
|---|---|
| Rasuwa | https://healthsites.io/map?place=Rasuwa |
| Nuwakot | https://healthsites.io/map?place=Nuwakot |

## Related Datasets

## Related Datasets

| Dataset | Link |
|---|---|
| Nepal Healthsites (HDX mirror of healthsites.io) | https://data.humdata.org/dataset/nepal-healthsites |
| HOTOSM Nepal Flood 2026 — Upstream dataset | https://huggingface.co/datasets/hotosm/nepal_flood_2026/tree/main/upperstream |

## API Access

For programmatic or bulk access (e.g. feeding a response dashboard), use the `healthsites.io` API v3 `facilities/list` endpoint with an `extent` bounding box covering the corridor:

```
GET https://healthsites.io/api/v3/facilities/?api-key=<YOUR_KEY>&extent=84.95,27.75,85.65,28.45&country=Nepal&output=geojson
```

Full API documentation: https://healthsites.io/api/docs/

---
*Compiled for the healthsites.io Nepal flood response effort, August 2026.*