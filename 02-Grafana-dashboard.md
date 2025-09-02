This guide provides a step-by-step process for setting up and customizing your Grafana dashboards using the container included in this project.

# 🚀 Getting Started

Once the `radkit-to-grafana` platform containers are up and running, open your web browser and navigate to:

```
http://localhost:3000/
```

Log in using the default credentials specified in your `docker-compose.yml` file (`admin/admin`). You can choose to dismiss the request to update credentials if preferred.

![grafana login](https://github.com/ponchotitlan/radkit-to-grafana-dash/blob/main/wiki-images/g1.png)

Next, you'll need to configure your data sources, allowing your dashboards to retrieve information from both the FastAPI server and the InfluxDB database.

## 🗄️ Data Sources

From the left-hand panel in Grafana, click on `Connections` > `Add new connection`.

First, install the `Infinity` data source plugin:

![grafana](https://github.com/ponchotitlan/radkit-to-grafana-dash/blob/main/wiki-images/g3.png)

After installing `Infinity`, navigate to `Connections` > `Data Sources`. Click `Add data source` and search for each of the following sources to configure them:

### 1. Infinity Data Source

*   **Type**: `Infinity`
*   **Name**: Choose any descriptive name (e.g., `RADKit FastAPI`).
*   **Authentication**: `No Authentication`
*   **URL, Headers and Params**:
    *   `Base URL`: `http://host.docker.internal:8000` (This is the URL of your FastAPI container).
*   **Network**: Check `Skip TLS certificate validation`.

Click `Save and Test`. You should see a successful connection message:

![grafana](https://github.com/ponchotitlan/radkit-to-grafana-dash/blob/main/wiki-images/g4.png)

### 2. InfluxDB Data Source

*   **Type**: `InfluxDB` (This should be pre-installed).
*   **Name**: Choose any descriptive name (e.g., `RADKit InfluxDB`).
*   **Query language**: `Flux`
*   **HTTP URL**: `http://influxdb:8086/` (This is the URL of your InfluxDB container).
*   **InfluxDB details**:
    *   `Organization`: `radkit-to-grafana`
    *   `Token`: `radkit-to-grafana`
    *   `Default Bucket`: `my-radkit-bucket`

Click `Save and Test`. You should see a successful connection message:

![grafana](https://github.com/ponchotitlan/radkit-to-grafana-dash/blob/main/wiki-images/g5.png)

# 📊 Building Your Dashboard

Navigate back to the Grafana Home page. In the top-right corner, click `+` > `New dashboard`.

![grafana](https://github.com/ponchotitlan/radkit-to-grafana-dash/blob/main/wiki-images/g6.png)

## 🎛️ Dynamic Variables

Grafana's `Variables` feature allows you to create interactive elements, such as a pick-list of devices. When a device is selected, all charts and graphs on the dashboard will dynamically update to reflect information for that specific device.

To set up a variable that displays device names from your Cisco RADKit server inventory:

1.  Navigate to the top-right corner of your dashboard page and click `Settings` (gear icon) > `Variables` > `Add variable`.
2.  Configure the variable with the following details:
    *   **Variable Type**: `Query`
    *   **General/Name**: Provide a name (e.g., `Devices`).
    *   **Query options**:
        *   `Data Source`: Select your previously configured `Infinity` data source.
        *   `Query Type`: `Infinity`
        *   `Type`: `JSON`
        *   `Method`: `GET`
        *   `URL`: `/devices` (This corresponds to the FastAPI endpoint that returns all device names).

Click `Run Query`. You should see a list of all device names from your inventory:

![grafana](https://github.com/ponchotitlan/radkit-to-grafana-dash/blob/main/wiki-images/g7.png)

Once verified, click `Save dashboard` in the top-right corner. You now have a dynamic pick-list at the top of your dashboard for selecting devices.

## ⚙️ Visualizing Current Configurations

Let's create your first visualization: a table displaying the `Name`, `IP address`, `Interface Status`, and `Protocol Status` for the interfaces of the selected device.

1.  On your new dashboard page, click `+ Add visualization`.
2.  When prompted for a Data Source, select your `Infinity` data source.
3.  In the right panel, choose `Table` as your Visualization type.
4.  Populate the `Queries` section with these details:
    *   **Type**: `JSON`
    *   **Parser**: `JSONata`
    *   **Source**: `URL`
    *   **Format**: `Table`
    *   **Method**: `GET`
    *   **URL**: `/device/${Devices}/interfaces/brief`

> **Note**: The `${Devices}` variable in the URL will automatically be replaced with the value selected in your device pick-list.

Now, click the `Refresh` button. You should see a table populated with interface data.

![grafana](https://github.com/ponchotitlan/radkit-to-grafana-dash/blob/main/wiki-images/g8.png)

### Refining Columns

To remove unwanted columns or rename them:

1.  Navigate to the `Parsing options & Result fields` section.
2.  Under `Columns`, add a new row for each column you wish to keep.
    *   `Selector`: The original column name from the JSON data.
    *   `as >`: Your desired display name for the column.

![grafana](https://github.com/ponchotitlan/radkit-to-grafana-dash/blob/main/wiki-images/g9.png)

### Organizing Columns

To change the order of columns (e.g., move `🔌 Name` to the far left):

1.  Click the `Transformations` button (next to `Queries`).
2.  Add a new `Organize fields by name` transformation. This allows you to drag and drop columns to your preferred order.

![grafana](https://github.com/ponchotitlan/radkit-to-grafana-dash/blob/main/wiki-images/g10.png)

### Customizing Values with Emojis

To display emojis instead of text values (e.g., `up` and `down` for interface status):

1.  Navigate to the column options on the right panel and scroll down to the `Value Mappings` section.
2.  Click `Edit value mappings` and add conditions to map specific text values to corresponding emojis.

![grafana](https://github.com/ponchotitlan/radkit-to-grafana-dash/blob/main/wiki-images/g11_1.png)
![grafana](https://github.com/ponchotitlan/radkit-to-grafana-dash/blob/main/wiki-images/g11_2.png)

Save your changes and return to the main dashboard. Your new table is now ready, dynamically displaying data based on the selected device.

![grafana](https://github.com/ponchotitlan/radkit-to-grafana-dash/blob/main/wiki-images/g12.png)

## 📈 Visualizing Time-Series Data

Creating a time-series dashboard using InfluxDB and Flux query language follows a slightly different process.

> **Prerequisite**: Ensure your InfluxDB container already contains data records. This means the FastAPI endpoint `http://localhost:8000/device/your_device/interfaces/traffic` must have been invoked multiple times to record measurements with timestamps.

1.  In your main dashboard, create a new visualization.
2.  Select your `InfluxDB` data source.
3.  In the Flux query box, input the following query and click `Update` at the top of the panel:

```sql
from(bucket: "my-radkit-bucket")
    |> range(start: v.timeRangeStart, stop: v.timeRangeStop)
    |> filter(fn: (r) => r["_measurement"] == "interface_traffic")
    |> filter(fn: (r) => r["_field"] == "total_rate")
    |> filter(fn: (r) => r["device"] == "${Devices}")
```

This [Flux query](https://docs.influxdata.com/flux/v0/get-started/query-basics/) will extract all the records from the bucket `my-radkit-bucket` within the time range specified in your dashboard that match the selected device. Each record has an interface and a total rate in Mb/s.

![grafana](https://github.com/ponchotitlan/radkit-to-grafana-dash/blob/main/wiki-images/g13.png)

Initially, the graph might not look organized. You need to fine-tune its rendering:

1.  Navigate to the right panel and adjust the following settings:
    *   **Legend**:
        *   `Visibility`: `On`
        *   `Mode`: `Table`
        *   `Placement`: `Right`
    *   **Line**:
        *   `Opacity`: Adjust as desired.
        *   `Width`: Adjust as desired.
    *   **Data Type**:`Mb/s`

![grafana](https://github.com/ponchotitlan/radkit-to-grafana-dash/blob/main/wiki-images/g14.png)

### Renaming Legends

To show interface names in the Legends table instead of query strings:

1.  In the lower panel, click `Add transformation`.
2.  Search for and select `Rename fields by regex`.

![grafana](https://github.com/ponchotitlan/radkit-to-grafana-dash/blob/main/wiki-images/g15.png)

3.  Add the following information:
    *   **Match**: `.*interface="([^"]+)".*`
    *   **Replace**: `$1`

This regular expression will extract and display only the interface name in the legend:

![grafana](https://github.com/ponchotitlan/radkit-to-grafana-dash/blob/main/wiki-images/g16.png)

Save the changes and return to the main page. Your new time-series visualization will now be available.

![grafana](https://github.com/ponchotitlan/radkit-to-grafana-dash/blob/main/wiki-images/g17.png)

By default, the graph shows measurements for all interfaces within the specified time-frame. You can click on any interface name in the table legend to filter and display only that specific interface's timeline.

![grafana](https://github.com/ponchotitlan/radkit-to-grafana-dash/blob/main/wiki-images/g18.png)

# 🐳 Saving Your Dashboard as a Docker Image

Once your Grafana dashboard is configured to your liking, it's a good practice to save it as a new Docker image and push it to a container image registry.

To save your current Grafana container state as a new image, use the following command:

```bash
docker commit grafana your_new_image_name:image_tag
```

Here, grafana refers to the name of your Grafana container as defined in your Docker Compose file. If you don't have a personal container image registry, you can utilize the [GitHub Container Registry (GHCR)](https://medium.com/devopsturkiye/pushing-docker-images-to-githubs-registry-manual-and-automated-methods-19cce3544eb1) for this purpose.

# 🔗 References
*   [Getting started with the Flux query language](https://docs.influxdata.com/flux/v0/get-started/query-basics/)