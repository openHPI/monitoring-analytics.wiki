To create new rules for alerts, just click the `Create new Task` button in the alert settings view. This will open a modal window that enables you to create a new _task_ using predefined _task templates_. You just have to select the template that you want to use in the dropdown menu at the top. Then you can provide the name of the task and all necessary task variables for this concrete template. A click on the `Create Task` button will create this task for you and automatically enable it in Kapacitor.

Important: Each task must contain the FQDN, host, system and role in the GROUP BY clause to be able to display the correct values for them. 

## Available Task Templates
With the installation of the monitoring dashboard, several predefined templates are shipped.
The template definitions can be found in the [corresponding folder](https://github.com/openHPI/monitoring-analytics/tree/master/config/kapacitor/templates).
So far, the following templates are available and can be instantiated right away:
 * `Hard Threshold`
 * `Mean Threshold`
 * `Derivative Threshold`
 * `Morgoth-[js|ks|sigma]+`

### Hard Threshold
If a certain value needs to be supervised, this template can should be used.
For example, if an alert should be thrown as soon as the disk usage exceeds 80 %.

### Mean Threshold
This template works like the hard threshold template, but sudden and short spikes can be flattened by using the mean value instead of every single data point.
In addition to the hard threshold parameters, a time window for calculating the mean value must be provided, as well as an interval when to start a new time window.

### Derivative Threshold
The derivation threshold template can be used to calculate the derivation of a value over an adjustable period of time.
This could be for example used to emit warnings, as soon as the usage of a disk increases faster than usual.

### Morgoth Templates
Morgoth provides an anomaly detection based on the values observed so far.
As this is a bit more complex, it has its [own chapter](https://github.com/openHPI/monitoring-analytics/wiki/Usage%3A%20Morgoth) in this wiki.

## Filling a Task Template
Different templates have different variables that must be set.
When creating a new task, the dashboard will automatically provide the needed input fields for the currently chosen template.
In the following, some variables the templates mostly have in common are briefly introduced by using an example.

Using the most basic template, `hard threshold`, we want to emit a warning as soon as the _cpu load_ exceeds 75 % and a critical alert if the value is higher than 90 %.
 * `measurement = "cpu"` (correlates to the measurements in your InfluxDB)
 * `where_filter = "lambda: TRUE"` (this is the default, means that no where filter will be applied)
 * `group_by = "host, role, system, fqdn"` (host is the most specific tag in this case, but the other, more high-level tags have to be included as well. Otherwise, they will be truncated and _not_ be available in the alert!)
 * `grafanaPanelId = '1'` (the ID of the panel you configured in Grafana for this measurement)
 * `grafanaDashboardName = 'abcdef/xvwxyz'` (the dashboard you configured the panel in)
 * `crit lambda = "\\"usage_idle\\" < 10"` (the lambda expression to evaluate whether a measurement exceeds the limit. _usage\_idle_ is a field in each _cpu_ measurement in the InfluxDB/Telegraf)
 * `warn lambda = "\\"usage_idle\\" < 25"`
 * `topic string = "hardware"` (correlates to the four tiles in the dashboard _frontend_, _backend_, _network_ and _hardware_)

---
<div align="center">
<a href="https://github.com/openHPI/monitoring-analytics/wiki/Usage%3A%20Configure%20Alerts">Usage: Configure Alerts ◀️</a><a href="https://github.com/openHPI/monitoring-analytics/wiki/Usage%3A%20Morgoth">▶️ Usage: Morgoth</a>
</div>