In the monitoring-dashboard it is all about _Alerts_.
The [Kapacitor](https://www.influxdata.com/time-series-platform/kapacitor/) component constantly monitors all available data streams containing for example measurements taken from servers.
Based on this information, Kapacitor tries to detect unusual behavior and for each suspicious reading, an alert is thrown and forwarded to the monitoring-dashboard.

As each alert is assigned to a specific _topic_ (for example `cpu`), the dashboard can aggregate events and display them in a clear and intuitive way.
The dashboard-view as shown on the previous page, comprises of four big tiles: `Frontend`, `Backend`, `Network` and `Hardware`.
These tiles can either be highlighted in red, like Network in our example, meaning that there are acute _critical_ alerts belonging to the Network-domain.
An orange tile means that there is at least one current alert with the urgency level _warning_.
If a tile is green there are no pressing alerts that need you attention.
Each tile is linked to an alert-list: if you click on it, a list with all current alerts will open.

How alerts are produced in the first place, is described on the [next page](https://github.com/openHPI/monitoring-analytics/wiki/Usage%3A%20Alerts).
To learn how to [inspect](https://github.com/openHPI/monitoring-analytics/wiki/Usage%3A%20Inspect%20Alerts) occurred alerts, [configure](https://github.com/openHPI/monitoring-analytics/wiki/Usage%3A%20Configure%20Alerts) or [create](https://github.com/openHPI/monitoring-analytics/wiki/Usage%3A%20Create%20Alerts) new rules for alerts, refer to the corresponding subsections in the [Alerts-section](https://github.com/openHPI/monitoring-analytics/wiki/Usage%3A%20Alerts)

---
<div align="center">
<a href="https://github.com/openHPI/monitoring-analytics/wiki/Usage">Usage ◀️</a><a href="https://github.com/openHPI/monitoring-analytics/wiki/Usage%3A%20Alerts">▶️ Usage: Alerts</a>
</div>