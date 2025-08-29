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

From the options available, provision the following two sources:

`1. Type: Infinity`

- **Connection URL**: http://host.docker.internal:8000 (this is the URL of your FastAPI container)
- **Authentication**: No Authentication
- **TLS Settings**: Skip TLS certificate validation

Next, click `Save and Test`. You should see the following result:

