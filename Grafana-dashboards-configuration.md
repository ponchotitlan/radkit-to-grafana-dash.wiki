The following guide describes the steps to setup your own Grafana dashboards using the container included in this project.

## 🚀 Getting Started
Once all the containers of the `radkit-to-grafana` platform are up and running, navigate to the following address in your web browser:

```
http://localhost:3000/
```

Login using the default credentials provided in the `docker-compose.yml` file (by default: _admin/admin_). Dismiss the request to update the credentials if preferred.

![grafana login](https://github.com/ponchotitlan/radkit-to-grafana-dash/blob/main/wiki-images/g1.png)

Next, you need to create your data sources so your dashboards can retrieve data from the FastAPI server as well as from the InfluxDB database.

## 🗄️ Data Sources

Navigate to the left panel. Click on `Connections > Add new connection`

From the options available, install the source `Infinity`:

![grafana](https://github.com/ponchotitlan/radkit-to-grafana-dash/blob/main/wiki-images/g3.png)

Afterwards, navigate to `Connections > Data Sources`. Click on `Add data source` and type in the search box the name of each of the sources installed. Next, input the following configurations for each:

`1. Type: Infinity`

- **Name**: any name
- **Authentication**: `No Authentication`
- **URL, Headers and Params**: `Base URL`: http://host.docker.internal:8000 (this is the URL of your FastAPI container)
- **Network**: `Skip TLS certificate validation`

Next, click `Save and Test`. You should see the following result:

![grafana](https://github.com/ponchotitlan/radkit-to-grafana-dash/blob/main/wiki-images/g4.png)

`2. Type: InfluxDB` (pre-installed by default)

- **Name**: any name
- **Query language**: `Flux`
- **HTTP URL**: http://influxdb:8086/ (this is the URL of your InfluxDB container)
- **InfluxDB details**:
  - `Organization`: radkit-to-grafana
  - `Token`: radkit-to-grafana
  - `Default Bucket`: my-radkit-bucket

Next, click `Save and Test`. You should see the following result:

![grafana](https://github.com/ponchotitlan/radkit-to-grafana-dash/blob/main/wiki-images/g5.png)

## 📊 My dashboard
Navigate to the Home page, and on the top-right corner click `+ > New dashboard`.

![grafana](https://github.com/ponchotitlan/radkit-to-grafana-dash/blob/main/wiki-images/g6.png)

### 🎛️ Variables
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

![grafana](https://github.com/ponchotitlan/radkit-to-grafana-dash/blob/main/wiki-images/g7.png)

Once verified, click `Save dashboard` in the top-right corner of the page. Now, you have a pick-list available for selecting any device of interest.

### ⚙️ Current configs visualizations
Next, you will create your first visualization with real data from any given device of choice. For this example, you will create a chart that shows the following information of the chosen device's interfaces:

- `Name`
- `IP address`
- `Interface Status`
- `Protocol Status`

In your new dashboard page, click `+ Add visualization`. When prompted for a Data Source, select the `Infinity` type one that you created previously. 

In the right panel, select `Table` as your Visualization. Populate the `Queries` section with the following details:

- **Type**: JSON
- **Parser**: JSONata
- **Source**: URL
- **Format**: Table
- **Method**: GET
- **URL**: /device/${Devices}/interfaces/brief

> Note here: for the URL, you are using the variable `${Devices}`. Whichever value is selected in the Devices pick-list will populate this placeholder automatically!

Now, click the `Refresh` button. You should see a table popping up.

![grafana](https://github.com/ponchotitlan/radkit-to-grafana-dash/blob/main/wiki-images/g8.png)

What if you want to get rid of unwanted columns? For that, you can use the `Parsing options & Result fields` section. Navigate to the `Columns` section within that part, and add a new row for each of the columns that you want to keep. 

`Selector` is the original name of the column as per the JSON data, and `as >` is any given name that you want to provide.

![grafana](https://github.com/ponchotitlan/radkit-to-grafana-dash/blob/main/wiki-images/g9.png)

Next, you would likely want to change the order of the columns. For instance, the column `🔌 Name` should go all the way to the left.

For doing so, click on the `Transformations` button next to the Queries, and add a new `Organize fields by name` transformation. This allows you to rearrange the existing columns at will.

![grafana](https://github.com/ponchotitlan/radkit-to-grafana-dash/blob/main/wiki-images/g10.png)

Last but not least, instead of showing the `up` and `down` values in the columns `🔀 Interface Status` and `⚙️ Protocol Status`, you want to show corresponding emojis.

For doing so, navigate to the column to the right and scroll down to the `Value Mappings` section. Click on `Edit value mappings` and add two conditions to display emojis instead of a specific value.

![grafana](https://github.com/ponchotitlan/radkit-to-grafana-dash/blob/main/wiki-images/g11_1.png)
![grafana](https://github.com/ponchotitlan/radkit-to-grafana-dash/blob/main/wiki-images/g11_2.png)

Now, save your changes and go back to the main dashboard. Your new table is ready for display, and the data will change to reflect the actual configurations based on which device is setup in the top pick-list.

![grafana](https://github.com/ponchotitlan/radkit-to-grafana-dash/blob/main/wiki-images/g12.png)

### 📈 Time-series visualizations
Creating a time-series dashboard using InfluxDB and the Flux query language is a bit different.

> At this moment, it is implied that your InfluxDB container already contains records. This is, the API endpoint `http://localhost:8000/device/your_device/interfaces/traffic` was invoked several times, and for each a measurement was recorded with a timestamp.

In your main dashboard, create a new visualization, and select your InfluxDB data source.

![grafana](https://github.com/ponchotitlan/radkit-to-grafana-dash/blob/main/wiki-images/g13.png)

At first, it won't look very tidy. You need to add some fine-tuning so it can render properly the data from your interfaces.

Navigate to the right panel, and do the following changes:

- **Legend**:
  - `Visibility`: On
  - `Mode`: Table
  - `Placement`: Right

- **Line**:
  - `Opacity`: At will
  - `Width`: At will

![grafana](https://github.com/ponchotitlan/radkit-to-grafana-dash/blob/main/wiki-images/g14.png)

It starts to look better now. However, let's show in the Legends table the name of the interfaces instead of the query string.

For this, on the lower panel click on `Add transformation` and search for `Rename fields by regex`.

![grafana](https://github.com/ponchotitlan/radkit-to-grafana-dash/blob/main/wiki-images/g15.png)

Add the following information:

- **Match**: `.*interface="([^"]+)".*`
- **Replace**: $1

This will match the name of the interface and keep in the table:

![grafana](https://github.com/ponchotitlan/radkit-to-grafana-dash/blob/main/wiki-images/g16.png)

Save the changes and return to the main page. Your new visualization shall be available.

![grafana](https://github.com/ponchotitlan/radkit-to-grafana-dash/blob/main/wiki-images/g17.png)

The default state shows the measurements of all the interfaces within the specified time-frame. You can click on any in the table to filter that specific timeline.

![grafana](https://github.com/ponchotitlan/radkit-to-grafana-dash/blob/main/wiki-images/g18.png)

### 🐳 Saving your dashboard

At this point, it is ideal to save your Grafana dashboard as a new container image and post it in a container image registry.

For saving your container as a new image, you can issue the following command:

```
docker commit grafana your_new_image_name:image_tag
```

In this case, `grafana` is the name of your Grafana container as per the Docker Compose file. Now, if you do not have a container image registry of your own, you can use the [GitHub Container Registry (GHCR)](https://medium.com/devopsturkiye/pushing-docker-images-to-githubs-registry-manual-and-automated-methods-19cce3544eb1) for this purpose.