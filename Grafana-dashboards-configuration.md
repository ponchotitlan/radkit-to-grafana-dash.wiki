The following guide describes the steps to setup your own Grafana dashboards using the container included in this project.

## Getting Started
Once all the containers of the `radkit-to-grafana` platform are up and running, navigate to the following address in your web browser:

```
http://localhost:3000/
```

Login using the default credentials provided in the `docker-compose.yml` file (by default: _admin/admin_). Dismiss the request to update the credentials if preferred.

![grafana login](https://github.com/ponchotitlan/radkit-to-grafana-dash/blob/main/wiki-images/g1.png)

Next, you need to create your data sources so your dashboards can retrieve data from the FastAPI server as well as from the InfluxDB database.

## Data Sources

Navigate to the left panel. Click on `Connections > Add new connection`

From the options available, install the source `Infinity`:

> TBD, screenshot of Infinity installation

Afterwards, navigate to `Connections > Data Sources`. Click on `Add data source` and type in the search box the name of each of the sources installed. Next, input the following configurations for each:

`1. Type: Infinity`

- **Name**: any name
- **Authentication**: `No Authentication`
- **URL, Headers and Params**: `Base URL`: http://host.docker.internal:8000 (this is the URL of your FastAPI container)
- **Network**: `Skip TLS certificate validation`

Next, click `Save and Test`. You should see the following result:

> TBD: Screenshot 3

`2. Type: InfluxDB` (pre-installed by default)

- **Name**: any name
- **Query language**: `Flux`
- **HTTP URL**: http://influxdb:8086/ (this is the URL of your InfluxDB container)
- **InfluxDB details**:
  - `Organization`: radkit-to-grafana
  - `Token`: radkit-to-grafana
  - `Default Bucket`: my-radkit-bucket

Next, click `Save and Test`. You should see the following result:

> TBD: Screenshot 4

## My dashboard
### Variables
### Current configurations dashboard
### Time-series dashboard
## References


