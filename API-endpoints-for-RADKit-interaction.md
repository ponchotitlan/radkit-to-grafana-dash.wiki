This document describes the process for creating API endpoints that make use of your RADKit Server to query information about your network.

# 📦 The `fastapi-middleware` container
This process is enabled by the container `fastapi-middleware` created by the Docker Compose file of this repository. This container is based on a python image, and it leverages the official RADKit SDK for inspecting your RADKit server's device inventory, sending commands to the devices, and retrieving/parsing the results.

The container mounts a FastAPI web server as soon as it is created, and authenticates the user provided in the `config.yaml` file in the RADKit cloud.

> It is assumed that this user was previously onboarded in the RADKit cloud with the command `make onboard`. Please follow the instructions in the README of this repository for this step if you haven't done so.

Once the user is successfully authenticated, the FastAPI server is ready to receive API requests to any of its endpoints. Our task now is to create new endpoints that make use of our RADKit Server to query, parse and process configurations.

# 🐍 API endpoints with the Python RADKit SDK
To get started, open the file `radkit-to-grafana-fastapi-middleware/main.py`. The `main()` function performs the user login in the RADKit cloud and RADKit Server using the data provided in the `config.yaml` file.

## ⚙️ API endpoint function
The creation of API endpoints in a FastAPI server consists on the following structure:

```python
@app.operation_type("/my_url/{parameter}")
def my_function(parameter):
    # logic of my endpoint
    return result_of_this_operation
```

- `operation_type` can be any supported by a REST API (GET, PUT, POST, PATCH, DELETE)
- `/my_url/{parameter}` is the URL with optional parameters that we shall use to invoke this endpoint
- `def my_function(parameter)` is the function to be used when this endpoint is invoked. Any parameters passed in the URL must be specified as well

## 🤝 The `service` object
A `service` variable is made available for other functions to use. This variable has access to many features of our service, such as the device inventory, and device-specific interactions.

For example, to see all the devices within our inventory, we can do the following:

```python
@app.get("/devices")
def get_devices():
    '''
        Returns the list of devices available in the RADKit service inventory
    '''
    return { device.name for device in service.inventory.values() }
```

This will return a JSON with the names of all the devices in our inventory. You can test this using the `cURL` tool in your host terminal:

```bash
curl "http://localhost:8000/devices"
```

```python
["p0-2e","p0-1e"]
```

To check all the available properties and parameters of the `service` object, check the [python SDK official documentation](https://radkit.cisco.com/docs/client_api/client_api.html#client-api-reference).

## 🔍 Raw querying

It is possible to send specific CLI commands to any given target device using the `exec` method of the `service` object. The command will be received by the RADKit server, executed against the target device, and a raw result will be returned to our endpoint.

The following example demonstrates this raw command execution:

```python
@app.get("/device/{device_name}/exec/{cmd}")
def exec_show_cmd(device_name: str, cmd:str) -> Any:
    '''
        Executes a CLI command on a specific device.
        Results are returned in a raw format.
    '''
    single_result = service.inventory[device_name].exec(cmd).wait()
    return single_result.result.data
```

Testing with `cURL` using the command `show ip interface brief` on the device `p0-1e` returns the following result:

```bash
curl "http://localhost:8000/device/p0-1e/exec/show%20ip%20interface%20brief"
```

```
p0-1E#show ip interface brief\nInterface              IP-Address      OK? Method Status                Protocol\nVlan1                  unassigned      YES NVRAM  up                    up      \nGigabitEthernet0/0     10.48.172.58    YES NVRAM  up                    up      \nGigabitEthernet1/0/1   unassigned      YES unset  down                  down    \nGigabitEthernet1/0/2   192.168.112.35  YES NVRAM  up                    up      \nGigabitEthernet1/0/3   unassigned      YES unset  down                  down    \nGigabitEthernet1/0/4   unassigned      YES unset  up                    up . . ."
```

## 🪄 Genie parsing
The problem with the raw querying of arbitrary commands is that the processing of the results is due to be done manually. If you wanted to just report on a specific value or interface, it would be required to process this information using regex, textFSM or other tools.

However, the Cisco RADKit framework includes Genie. This is a utility which comprises a series of predefined parsers that take these raw inputs and automatically parse them into well-defined dictionaries. This translates into easier data handling for any purpose.

> Cisco maintains [a list of commands which are supported by Genie parsers](https://developer.cisco.com/docs/genie-docs/). As you can see, these are filtered based on command and platform. Sometimes a parser will be supported for IOS, but not for IOSXE, for example. If the parser that you need is not available, you can either [request it to the Cisco RADKit business unit](), or create it yourself. Instructions for creating and mounting are available [here](https://pubhub.devnetcloud.com/media/pyats-development-guide/docs/writeparser/writeparser.html) and [here](https://radkit.cisco.com/docs/integrations/genie_local_parsers.html).

For this example, you want to return only the `status` and `protocol` of the interfaces within the device. However, it is required to support both `iosxr` and `iosxe`, as the parser is different:

```python
import radkit_genie

@app.get("/device/{device_name}/interfaces/brief")
def parse_ip_int(device_name: str) -> Any:
    '''
        Extracts the interfaces brief of a specific device.
        The result is parsed onto a JSON object.
    '''
    interfaces_list = []
    
    device_type = 'iosxr' if service.inventory[device_name].device_type == 'IOS_XR' else 'iosxe'
    single_result = service.inventory[device_name].exec("show ip interface brief").wait()
    parsed = radkit_genie.parse(single_result, os=device_type)
    values = parsed[device_name]["show ip interface brief"].data
```

The output up to this point looks like this:

```python
        {
            "interface": {
                "Vlan1": {
                "ip_address": "unassigned",
                "interface_is_ok": "YES",
                "method": "NVRAM",
                "status": "up",
                "protocol": "up",
                "name": "Vlan1",
                "interface_status": "up",
                "protocol_status": "up"
                },
                "GigabitEthernet0/0": {
                "ip_address": "10.48.172.58",
                "interface_is_ok": "YES",
                "method": "NVRAM",
                "status": "up",
                "protocol": "up",
                "name": "GigabitEthernet0/0",
                "interface_status": "up",
                "protocol_status": "up"
                },
                . . .
```

The Genie parser will try to guess the `os` type on a best-effort basis, however it is a good practice to provide it as well. It is possible to get this type with the property `device_type` of each device contained in our `service` instance.

Although this is a nice dictionary structure, what we need is an output with elements inside of a list, so that they are easily rendered in our Grafana dashboard. Also, to return the same JSON structure regardless of the `os`, you can do some data manipulation afterwards, as shown below:

```python
    # Going through all the interfaces in the "interface" dictionary
    for interface_name in values['interface'].keys():
        
        # Homologation of formats for JSON payload. `status` and `protocol` are called differently on iosxe devices
        if device_type == 'iosxe':
            values['interface'][interface_name]['interface_status'] = values['interface'][interface_name]['status']
            values['interface'][interface_name]['protocol_status'] = values['interface'][interface_name]['protocol']
            
        interface_dict = values['interface'][interface_name]
        interface_dict['name'] = interface_name
        interfaces_list.append(interface_dict)
     return json.loads(json.dumps(interfaces_list))
```

The complete function looks like this:

```python
@app.get("/device/{device_name}/interfaces/brief")
def parse_ip_int(device_name: str) -> Any:
    '''
        Extracts the interfaces brief of a specific device.
        The result is parsed onto a JSON object.
    '''
    interfaces_list = []
    
    device_type = 'iosxr' if service.inventory[device_name].device_type == 'IOS_XR' else 'iosxe'
    single_result = service.inventory[device_name].exec("show ip interface brief").wait()
    parsed = radkit_genie.parse(single_result, os=device_type)
    values = parsed[device_name]["show ip interface brief"].data
    
    # Going through all the interfaces in the "interface" dictionary
    for interface_name in values['interface'].keys():
        
        # Homologation of formats for JSON payload. `status` and `protocol` are called differently on iosxe devices
        if device_type == 'iosxe':
            values['interface'][interface_name]['interface_status'] = values['interface'][interface_name]['status']
            values['interface'][interface_name]['protocol_status'] = values['interface'][interface_name]['protocol']
            
        interface_dict = values['interface'][interface_name]
        interface_dict['name'] = interface_name
        interfaces_list.append(interface_dict)
       
    return json.loads(json.dumps(interfaces_list))
```

When invoked, the endpoint returns the following result:

```bash
curl "http://localhost:8000/device/p0-1e/interfaces/brief"
```

```python
        [
            {
                "ip_address": "unassigned",
                "interface_is_ok": "YES",
                "method": "NVRAM",
                "status": "up",
                "protocol": "up",
                "name": "Vlan1"
            },
            {
                "ip_address": "192.168.113.1",
                "interface_is_ok": "YES",
                "method": "NVRAM",
                "status": "up",
                "protocol": "up",
                "name": "Vlan1021"
            },
            {
                "ip_address": "172.16.111.1",
                "interface_is_ok": "YES",
                "method": "NVRAM",
                "status": "up",
                "protocol": "up",
                "name": "Vlan1022"
            },
            . . .
        ]
```

This list formatting will make it straightforward to render in a Grafana dashboard, as described in this Wiki later on.

## ⏱️ InfluxDB for time-series data
The endpoints previously shown correspond to the current status of your device configurations. However, what if you want to track the changes of any specific configuration over time?

A good practice is to use a time-series database for the purpose. This way, it is easy to render evolution over time in dashboards and more. The most preferred database engine for this purpose is InfluxDB, and this project creates and links a container with a database ready for use.

For this example, you want to show the evolution of the traffic rate in all the interfaces of a specific device.

The following function will do the following:

1. Use the RADKit service to execute the command `show interfaces` in the specified device
2. Use the Genie parser to transform the results into a Python dictionary
3. Take the values `rate_in` and `rate-out` of each interface entry
4. Create a record in the InfluxDB container under the bucket `my-radkit-bucket` (setup in the Docker Compose service) with these measurements

```python
from radkit_client.sync import Client
from influxdb_client import InfluxDBClient, Point
from influxdb_client.client.write_api import SYNCHRONOUS

INFLUXDB_URL = "http://influxdb:8086"
INFLUXDB_TOKEN = "radkit-to-grafana"
INFLUXDB_ORG = "radkit-to-grafana"
INFLUXDB_BUCKET = "my-radkit-bucket"

@app.get("/device/{device_name}/interfaces/traffic")
def get_interface_traffic(device_name: str) -> Any:
    '''
        Extracts the traffic of each interface (using the command "show interfaces").
        Adds the values `in_rate` and `out_rate`.
        Writes in the InfluxDB default bucket a measurement with this format:
            { interface_name: total_traffic_bits_sec }
    '''

    influxdb_points = []

    raw_result = service.inventory[device_name].exec("show interfaces").wait()
    parsed_result = radkit_genie.parse(raw_result).to_dict()

    for interface in parsed_result[device_name]["show interfaces"]:
        if "rate" in parsed_result[device_name]["show interfaces"][interface]["counters"].keys():
            in_rate = parsed_result[device_name]["show interfaces"][interface]["counters"]["rate"]["in_rate"]
            out_rate = parsed_result[device_name]["show interfaces"][interface]["counters"]["rate"]["out_rate"]
            total_rate = in_rate + out_rate
        else:
            total_rate = 0
        
        influxdb_points.append(
            Point("interface_traffic") \
                .tag("device", device_name) \
                .tag("interface", str(interface)) \
                .field("total_rate", total_rate)
            )
    
    try:
        with InfluxDBClient(url=INFLUXDB_URL, token=INFLUXDB_TOKEN, org=INFLUXDB_ORG) as client:
            write_api = client.write_api(write_options=SYNCHRONOUS)
            write_api.write(bucket=INFLUXDB_BUCKET, org=INFLUXDB_ORG, record=influxdb_points)
            return {"status": True, "msg": f"{len(influxdb_points)} traffic points successfully written to InfluxDB."}

    except Exception as e:
        print(f"Error writing to InfluxDB: {e}")
        return {"status": True, "msg": f"Error: {e}"}
```

When invoked via cURL, this endpoint will return a confirmation message, and a record will be created in the InfluxDB container with a timestamp:

```bash
curl "http://localhost:8000/device/p0-1e/interfaces/traffic"
```

```python
{"status":true,"msg":"84 traffic points successfully written to InfluxDB."}
```

To verify the creation of the measurements in InfluxDB, you can navigate to the container's web UI and explore the data visually:

```
http://localhost:8086/
``` 

![influxdb login](https://github.com/ponchotitlan/radkit-to-grafana-dash/blob/main/wiki-images/i1.png)

Login using the credentials specified in the Docker Compose service (`admin/cisco123`). On the left bar, click on the up-arrow icon, then navigate to `Buckets`:

![influxdb query](https://github.com/ponchotitlan/radkit-to-grafana-dash/blob/main/wiki-images/i2.png)

# 🔗 References
*   [Python SDK Official Documentation](https://radkit.cisco.com/docs/client_api/client_api.html#client-api-reference)
*   [List of Commands Supported by Genie Parsers](https://developer.cisco.com/docs/genie-docs/)
*   [Instructions for Creating and Mounting Genie Parsers (pyATS Development Guide)](https://pubhub.devnetcloud.com/media/pyats-development-guide/docs/writeparser/writeparser.html)
*   [Instructions for Creating and Mounting Genie Parsers (RADKit Documentation)](https://radkit.cisco.com/docs/integrations/genie_local_parsers.html)

