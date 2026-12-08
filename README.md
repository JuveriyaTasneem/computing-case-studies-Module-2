Module 2 — Smart Agriculture: Edge Irrigation Control (MQTT)
Student: Juveriya Tasneem · USN 1NC23CI024
Live demo: https://module-2-smart-agriculture-irrigation-e0bti6.freebuff.site/
A single self-contained HTML file: open `index.html` in any browser (or double-click it).
No build step, no dependencies, no internet required.
What the demo shows
Soil-moisture telemetry published over MQTT topics, with a live message log
Edge decision logic with hysteresis: pump ON below 30 %, OFF at or above 40 %
(prevents relay chatter around the threshold)
Per-zone sensor readings, pump state and valve control
Edge-side decision log and water-usage summary
Local autonomy: decisions run on the node, the cloud only receives summaries
Open it
Live: https://module-2-smart-agriculture-irrigation-e0bti6.freebuff.site/
Locally: double-click `index.html`
