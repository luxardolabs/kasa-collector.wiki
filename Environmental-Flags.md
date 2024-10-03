# Environmental Flags

Kasa Collector can be configured with the following environment variables:

## Required Variables

- `KASA_COLLECTOR_INFLUXDB_URL`: InfluxDB instance URL.
  - Example: `http://influxdb.lux4rd0.com:8086`

- `KASA_COLLECTOR_INFLUXDB_TOKEN`: InfluxDB token.
  - Example: `your-influxdb-token`

- `KASA_COLLECTOR_INFLUXDB_ORG`: InfluxDB organization name.
  - Example: `Lux4rd0`

- `KASA_COLLECTOR_INFLUXDB_BUCKET`: InfluxDB bucket name.
  - Example: `kasa`

## Optional Variables

- `KASA_COLLECTOR_DATA_FETCH_INTERVAL`: How often to poll devices (in seconds).
  - Default: `15`
  
- `KASA_COLLECTOR_DEVICE_DISCOVERY_INTERVAL`: How often to discover devices (in seconds).
  - Default: `300`

- `KASA_COLLECTOR_WRITE_TO_FILE`: Whether to write data to JSON files.
  - Default: `false`

- `KASA_COLLECTOR_ENABLE_AUTO_DISCOVERY`: Enables/disables auto device discovery.
  - Default: `true`

For additional optional flags and explanations, please refer to the official documentation.