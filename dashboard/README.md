# Dashboard

Two versions of the "Flux ITP" web dashboard, in the order they were built (HTML/CSS/JS + Chart.js). Copied from the course repo, where the full commit history lives.

| Folder | When | What changed |
| --- | --- | --- |
| [01-fluxNS-feb](01-fluxNS-feb/) | Feb 2025 | First data dashboard: charts of logged readings, a view toggle and dark mode. `log.json` holds sample readings. |
| [02-fluxEntry-mar](02-fluxEntry-mar/) | Mar 2025 | Reworked around Time-of-Flight entries once data came in over MQTT. `TOF.json` holds real readings from 17 March 2025. This is also the version shown in the final presentation. |

To open one, serve its folder (for example `python3 -m http.server`) and visit it in a browser; it reads the JSON file next to it.
