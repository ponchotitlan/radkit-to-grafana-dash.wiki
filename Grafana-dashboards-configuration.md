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
Navigate to the Home page, and on the top-right corner click `+ > New dashboard`.

> TBD: Screenshot 5

### Variables
Using our FastAPI endpoints, it is possible to query our Cisco RADKit server for elements of interest to show information specific about them. You can have, for example, a pick-list with the names of the devices available, and every time a device is selected, all the graphs and charts in this dashboard reflect the information of this specific device.

For this purpose, Grafana has the `Variables` feature. To setup a variable, navigate to the top-right corner of the page and click on `Settings > Variables > Add variable`.

To create a variable that displays the names of all the devices available in the Cisco RADKit server inventory, provide the following information:

- **Variable Type**: `Query`
- **General/Name**: Any given name
- **Query options**:
  - `Data Source`: Your Infinity Data Sourced previously setup
  - `Query Type`: Infinity
  - `Type`: JSON
  - `Method`: GET
  - `URL`: `/devices` (This is the API endpoint of our FastAPI container that returns the names of all the devices in the inventory)

Click `Run Query`. You should see all the device names of your inventory:

> TBD: Screenshot 6

Once verified, click `Save dashboard` in the top-right corner of the page. Now, you have a pick-list available for selecting any device of interest.

### Current configurations dashboard
Next, you will create your first visualization with real data from any given device of choice. For this example, you will create a chart that shows the following information of the chosen device's interfaces:

- `IP address`
- `Status`
- `Protocol`
- `Name`

In your new dashboard page, click `+ Add visualization`. When prompted for a Data Source, select the `Infinity` type one that you created previously. 

### Time-series dashboard
## References


