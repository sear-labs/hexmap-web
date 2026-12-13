# Decisions

One line per decision: date — decision — why — who decided (code standard, Part 2c). Lines dated
before 2026-12-12 were backfilled that day from the changelog, the pull requests and the chat
transcripts, with the date each decision was made.

2026-09-27 — Move the lab's interactive hexagon maps into their own library — reusable by other projects, starting with tarrant-landvalue-gis — Jones
2026-09-27 — Name it hexmap-web — the standard's subject-method form — Jones
2026-09-27 — Public, under the MIT licence — a general tool that holds no data — Jones
2026-09-27 — Semantic versioning, with the public API in `hexmap_web.__all__`; projects pin a tagged release — projects depend on it — Jones (approved in PR #1)
2026-09-27 — Pin deck.gl 9.4.0 and MapLibre GL 5.x from jsdelivr — MapLibre 6 ships ES modules only — Jones (approved in PR #1)
2026-09-28 — Add diverging metrics — first needed by hsr-robotaxi-scenarios, for time saved — Jones
2026-09-28 — Add toggles that slice the data — ercot-grid-analysis needs maps by season and time of day — Jones
2026-10-01 — Credit the basemap on the 3D map itself — OpenStreetMap and CARTO require credit where the map is shown — Jones
2026-12-13 — Project type: PI-led — his tool, built under his direction with AI tools — Jones
