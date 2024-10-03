After collecting data with Kasa Collector, you can visualize it using prebuilt Grafana dashboards. The links take you to the Grafana-hosted Dashboards. The number next to the link is the ID you can use in Grafana when importing. You can also find the latest JSON file under [grafana/shared](https://github.com/lux4rd0/kasa-collector/tree/main/grafana/shared).

## Available Dashboards

### [Kasa Collector - Device Details](https://grafana.com/grafana/dashboards/22015) - 22015

The Kasa Collector Device Details overviews connected smart devices and plugs, focusing on their state, software version, and network connectivity. The device table shows key details such as device names, models, firmware versions, and current on/off status. A second panel lists individual plugs on power strips, showing their state and usage duration. A real-time graph at the bottom tracks each device's signal strength over time. You can filter the dashboard by device, plug, and time zone using the dropdown menus at the top.

![Device Details Dashboard](https://labs.lux4rd0.com/wp-content/uploads/2024/10/kasa_collector-device_details.png)

### [Kasa Collector - Energy (By Device)](https://grafana.com/grafana/dashboards/14772) - 14772

The Energy (By Device) dashboard provides panels representing Power, Watt-Hours, Current, and Voltage. Measurements are at the top for total combined information (and voltage average) and rows for both devices and plugs (as part of power strips). You can use the device and plug dropdown menus at the top of the dashboard to filter on each. If you choose a single device that happens to be a power strip, only the plugs for that power strip will be shown in the Plugs dropdown.

![Device Dashboard](https://labs.lux4rd0.com/wp-content/uploads/2021/07/kasa_collector-energy_by_device.jpg)

### [Kasa Collector - Energy (By Measurement)](https://grafana.com/grafana/dashboards/14762) - 14762

The Energy (By Measurement) dashboard provides detailed insights into power, watt-hours, current, and voltage for both devices and plugs. At the top, combined power, watt-hours, current, and average voltage metrics are shown, offering a real-time summary of energy consumption across all devices. The Devices section includes separate charts for power, watt-hours, current, and voltage, allowing for a comparison of energy use between devices over time. Similarly, the Plugs section visualizes power, watt-hours, current, and voltage for individual plugs. An additional RSSI chart tracks the signal strength of devices, providing visibility into network performance and connectivity. This dashboard is designed for detailed energy analysis and performance monitoring.

![Energy (By Measurement) Dashboard](https://labs.lux4rd0.com/wp-content/uploads/2021/07/kasa_collector-energy_by_measurement.jpg)

### [Kasa Collector - Energy (By Time)](https://grafana.com/grafana/dashboards/22014) - 22014

The Energy (By Time) dashboard summarizes energy consumption and costs for devices and individual plugs over time. The Watt Hours panel shows the energy usage of each device per day, allowing for easy comparison of consumption patterns. A separate Plug panel details the energy usage of specific plugs on power strips, giving a granular view of power distribution across connected devices. The Cost panels provide the estimated daily cost of running each device and plug, helping you track energy expenses. You can monitor these trends across multiple days to identify usage patterns and adjust settings accordingly.

![Energy (By Time) Dashboard](https://labs.lux4rd0.com/wp-content/uploads/2024/10/kasa_collector-energy_by_time.png)

### [Kasa Collector - Status](https://grafana.com/grafana/dashboards/22015) - 22015

The Status dashboard provides real-time power consumption monitoring for devices and plugs across the network. It displays combined metrics for power, watt-hours, current, and voltage at the top, offering a snapshot of overall energy usage. The device panel shows the current power draw for each device, with dynamic graphs that visualize their consumption over time. A separate panel tracks power usage for individual plugs, giving detailed insight into the energy consumption of each connected plug. This dashboard is designed for continuous monitoring, allowing users to assess device activity and energy performance at a glance quickly.

![Status Dashboard](https://labs.lux4rd0.com/wp-content/uploads/2024/10/kasa_collector-status.png)

For detailed setup, please follow the instructions in the Grafana [datasource documentation](https://docs.influxdata.com/influxdb/v2/tools/grafana/?t=InfluxQL#configure-your-influxdb-connection).