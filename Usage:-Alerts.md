## Where do Alerts come from?
The Kapacitor component is connected to the InfluxDB and receives updates for each new data point entry.
These data streams are processed using so called _TICK_-scripts.
Such a script acts similar to an SQL query, but is performed on each single data point.
Data can for example be filtered, aggregated and further processed.
To create alerts based on this information, alert-conditions can be defined for the two alert levels _warning_ and _critical_.
> By this, one can for example compute the mean cpu usage for a specific server for the last 15 minutes.
A rule could express something like "throw a warning alert if the mean was above 70% usage and a critical alert if it was above 80%".

CONTINUE

---
<div align="center">
<a href="https://github.com/openHPI/monitoring-analytics/wiki/Usage%3A%20Overview">Usage: Overview ◀️</a><a href="https://github.com/openHPI/monitoring-analytics/wiki/Usage%3A%20Inspect%20Alerts">▶️ Usage: Inspect Alerts</a>
</div>