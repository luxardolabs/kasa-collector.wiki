# Deploying Kasa Collector

You can deploy Kasa Collector using Docker by following the steps below.

## Docker Compose

Use the following example `docker-compose.yaml` file:

```yaml
name: kasa-collector

services:
  kasa-collector:
    container_name: kasa-collector
    environment:
      KASA_COLLECTOR_INFLUXDB_BUCKET: kasa
      KASA_COLLECTOR_INFLUXDB_ORG: Lux4rd0
      KASA_COLLECTOR_INFLUXDB_TOKEN: TOKEN
      KASA_COLLECTOR_INFLUXDB_URL: http://influxdb.lux4rd0.com:8086
      KASA_COLLECTOR_TPLINK_USERNAME: user@example.com  # Optional
      KASA_COLLECTOR_TPLINK_PASSWORD: yourpassword       # Optional
      KASA_COLLECTOR_DEVICE_HOSTS: "10.50.0.101,10.50.0.102"  # Optional
      KASA_COLLECTOR_ENABLE_AUTO_DISCOVERY: false        # Optional
      TZ: America/Chicago
    image: lux4rd0/kasa-collector:latest
    network_mode: host
    restart: always
```

## Docker Run

Alternatively, you can use this `docker run` command:

```bash
docker run -d \
      --name=kasa-collector \
      -e KASA_COLLECTOR_INFLUXDB_BUCKET=kasa \
      -e KASA_COLLECTOR_INFLUXDB_ORG=Lux4rd0 \
      -e KASA_COLLECTOR_INFLUXDB_TOKEN=TOKEN \
      -e KASA_COLLECTOR_INFLUXDB_URL=http://influxdb.lux4rd0.com:8086 \
      -e KASA_COLLECTOR_TPLINK_USERNAME=user@example.com \  # Optional
      -e KASA_COLLECTOR_TPLINK_PASSWORD=yourpassword \     # Optional
      -e KASA_COLLECTOR_DEVICE_HOSTS="10.50.0.101,10.50.0.102" \  # Optional
      -e KASA_COLLECTOR_ENABLE_AUTO_DISCOVERY=false \      # Optional
      -e TZ=America/Chicago \
      --restart always \
      --network host \
      lux4rd0/kasa-collector:latest
```

Make sure to configure your InfluxDB details and timezone in the environmental variables before running the command.

After successful setup, move on to the [How It Works](How-It-Works) section to understand Kasa Collector's data collection mechanism.