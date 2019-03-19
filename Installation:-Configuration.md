There are two main parts for configuration:
[Kapacitor](https://github.com/openHPI/monitoring-analytics/wiki/Installation%3A-Configuration#kapacitor) and the [moda front end](https://github.com/openHPI/monitoring-analytics/wiki/Installation%3A-Configuration#front-end).
The Kapacitor part might work for you without any tweaks, the front end configuration however requires your attention in any case.

## Kapacitor
During the installation, Kapacitor was already pre-configured by an [configuration file provided](https://github.com/openHPI/monitoring-analytics/blob/master/config/kapacitor.conf) in this repository.
As long as the `hostname` and `influxDB`-instance do not change, the provided configuration should work out-of-the-box.

The following settings might be important:

 * The hostname for Kapacitor itself, as well as the InfluxDB instance can be set. 
 * Kapacitor is configured to load all available templates and scripts from the [kapacitor directory](https://github.com/openHPI/monitoring-analytics/tree/master/config/kapacitor) at startup. This can be disabled in the `[load]` section. The directory in mounted in the docker container under `/home/kapacitor`. ([Docs](https://docs.influxdata.com/kapacitor/v1.5/guides/load_directory/))
 * In order to not lose any data on restart, the `/var/lib/kapacitor` directory in the Kapacitor container is also a mounted volume. The physical path of this directory will be `lib/kapacitor` within the cloned monitoring-analytics repository. ([Docs](https://docs.influxdata.com/kapacitor/v1.5/administration/subscription-management/))
 * Similar to the data storage, logs will also be persisted and can be found in the clones repository under `log/kapacitor`.

An extensive description for the Kapacitor configuration can be found in the [official documentation](https://docs.influxdata.com/kapacitor/v1.5/administration/configuration/).
The configuration file is mounted into the Kapacitor docker container as `/etc/kapacitor/kapacitor.conf`.

## Front End
 1. Copy the template file in the monitoring-analytics repository:
    ```bash
    cp config/frontend/config-template.ts config/frontend/config.ts
    ```
 1. Adjust _all_ settings according to your needs (e.g. available `platforms` and the `baseURL`).

## Grafana (optional)
To enable the integration of Grafana Panel iframes in the Front End, you should make sure that the `cookie_samesite` attribute is set to `none` if Grafana is using a different host than the Front End. ([Docs](http://docs.grafana.org/installation/configuration/#cookie-samesite))

---
<div align="center">
<a href="https://github.com/openHPI/monitoring-analytics/wiki/Installation%3A%20Deployment">Installation: Deployment ◀️</a><a href="https://github.com/openHPI/monitoring-analytics/wiki/Usage">▶️ Usage</a>
</div>