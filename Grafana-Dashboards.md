After collecting data with Kasa Collector, you can visualize it using prebuilt Grafana dashboards. The links take you to the Grafana-hosted Dashboards. The number next to the link is the ID you can use in Grafana when importing. You can also find the latest JSON file under [grafana/shared](https://github.com/lux4rd0/kasa-collector/tree/main/grafana/shared).

## Available Dashboards

### [Kasa Collector - Device Details](https://grafana.com/grafana/dashboards/22015) - 22015

![Device Details Dashboard](https://labs.lux4rd0.com/wp-content/uploads/2024/10/kasa_collector-device_details.png)

### [Kasa Collector - Energy (By Device)](https://grafana.com/grafana/dashboards/14772) - 14772

The Energy dashboard provides panels representing Power, Watt-Hours, Current, and Voltage. Measurements are at the top for total combined information (and voltage average) and rows for both devices and plugs (as part of power strips). You can use the device and plug dropdown menus at the top of the dashboard to filter on each. If you choose a single device that happens to be a power strip, only the plugs for that power strip will be shown in the Plugs dropdown.

![Device Dashboard](https://labs.lux4rd0.com/wp-content/uploads/2021/07/kasa_collector-energy_by_device.jpg)

### [Kasa Collector - Energy (By Measurement)](https://grafana.com/grafana/dashboards/14762) - 14762

![Energy (By Measurement) Dashboard](https://labs.lux4rd0.com/wp-content/uploads/2021/07/kasa_collector-energy_by_measurement.jpg)

### [Kasa Collector - Energy (By Time)](https://grafana.com/grafana/dashboards/22014) - 22014

![Energy (By Time) Dashboard](https://labs.lux4rd0.com/wp-content/uploads/2024/10/kasa_collector-energy_by_time.png)

### [Kasa Collector - Status](https://grafana.com/grafana/dashboards/22015) - 22015

![Status Dashboard](https://labs.lux4rd0.com/wp-content/uploads/2024/10/kasa_collector-status.png)

For detailed setup, please follow the instructions in the Grafana [datasource documentation](https://docs.influxdata.com/influxdb/v2/tools/grafana/?t=InfluxQL#configure-your-influxdb-connection).