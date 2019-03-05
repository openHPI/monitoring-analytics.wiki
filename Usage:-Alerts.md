## Where do Alerts come from?
The Kapacitor component is connected to the InfluxDB and receives updates for each new data point entry.
These data streams are processed using so called _TICK_-scripts (defining tasks).
Such a script acts similar to an SQL query, but is performed on each single data point.
Data can for example be filtered, aggregated and further processed.
To create alerts based on this information, alert-conditions can be defined for the two alert levels _warning_ and _critical_.
> By this, one can for example compute the mean cpu usage for a specific server for the last 15 minutes.
A rule could express something like "throw a warning alert if the mean was above 70% usage and a critical alert if it was above 80%".

Kapacitor provides an [API](https://docs.influxdata.com/kapacitor/v1.5/working/api/) which can be used to retrieve occurred alerts, as well as to manage defined scripts (tasks).
This API is used by the front end to fetch and display all current alerts.

The [official documentation](https://docs.influxdata.com/kapacitor/v1.5/introduction/getting-started/) is well written and offers a good starting point to get to know Kapacitor, its functionalities, and the _TICK_-syntax better.

---
<div align="center">
<a href="https://github.com/openHPI/monitoring-analytics/wiki/Usage%3A%20Overview">Usage: Overview ◀️</a><a href="https://github.com/openHPI/monitoring-analytics/wiki/Usage%3A%20Inspect%20Alerts">▶️ Usage: Inspect Alerts</a>
</div>