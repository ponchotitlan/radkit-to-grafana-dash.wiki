This document describes the process for creating API endpoints that make use of your RADKit Server to query information about your network.

# The `fastapi-middleware` container
This process is enabled by the container `fastapi-middleware` created by the Docker Compose file of this repository. This container is based on a python image, and it leverages the official RADKit SDK for inspecting your RADKit server's device inventory, sending commands to the devices, and retrieving/parsing the results.

The container mounts a FastAPI web server as soon as it is created, and authenticates the user provided in the `config.yaml` file in the RADKit cloud.

> It is assumed that this user was previously onboarded in the RADKit cloud with the command `make onboard`. Please follow the instructions in the README of this repository for this step if you haven't done so.

Once the user is successfully authenticated, the FastAPI server is ready to receive API requests to any of its endpoints. Our task now is to create new endpoints that make use of our RADKit Server to query, parse and process configurations.

# API endpoints with the Python RADKit SDK
To get started, open the file `radkit-to-grafana-fastapi-middleware/main.py`. The `main()` function performs the user login in the RADKit cloud and RADKit Server using the data provided in the `config.yaml` file.

# API endpoint function
The creation of API endpoints in a FastAPI server consists on the following structure:

```
@app.operation_type("/my_url/{parameter}")
def my_function(parameter):
    # logic of my endpoint
    return result_of_this_operation
```

- `operation_type` can be any supported by a REST API (GET, PUT, POST, PATCH, DELETE)
- `/my_url/{parameter}` is the URL with optional parameters that we shall use to invoke this endpoint
- `def my_function(parameter)` is the function to be used when this endpoint is invoked. Any parameters passed in the URL must be specified as well

## The `service` object
A `service` variable is made available for other functions to use. This variable has access to many features of our service, such as the device inventory, and device-specific interactions.

For example, to see all the devices within our inventory, we can do the following:

```
@app.get("/devices")
def get_devices():
    '''
        Returns the list of devices available in the RADKit service inventory
    '''
    return { device.name for device in service.inventory.values() }
```

This will return a JSON with the names of all the devices in our inventory. You can test this using the `cURL` tool in your host terminal:

```
curl "http://localhost:8000/devices"
```

```
["p0-2e","p0-1e"]
```

To check all the available properties and parameters of the `service` object, check the [python SDK official documentation](https://radkit.cisco.com/docs/client_api/client_api.html#client-api-reference).

## Raw querying

It is possible to send specific CLI commands to any given target device using the `exec` method of the `service` object. The command will be received by the RADKit server, executed against the target device, and a raw result will be returned to our endpoint.

The following example demonstrates this raw command execution:

```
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

```
curl "http://localhost:8000/device/p0-1e/exec/show%20ip%20interface%20brief"
```

```
p0-1E#show ip interface brief\nInterface              IP-Address      OK? Method Status                Protocol\nVlan1                  unassigned      YES NVRAM  up                    up      \nVlan1021               192.168.113.1   YES NVRAM  up                    up      \nVlan1022               172.16.111.1    YES NVRAM  up                    up      \nVlan1023               172.16.113.1    YES NVRAM  up                    up      \nVlan1027               172.16.112.1    YES NVRAM  up                    up      \nGigabitEthernet0/0     10.48.172.58    YES NVRAM  up                    up      \nGigabitEthernet1/0/1   unassigned      YES unset  down                  down    \nGigabitEthernet1/0/2   192.168.112.35  YES NVRAM  up                    up      \nGigabitEthernet1/0/3   unassigned      YES unset  down                  down    \nGigabitEthernet1/0/4   unassigned      YES unset  up                    up      \nGigabitEthernet1/0/5   unassigned      YES unset  up                    up      \nGigabitEthernet1/0/6   unassigned      YES unset  up                    up      \nGigabitEthernet1/0/7   unassigned      YES unset  down                  down    \nGigabitEthernet1/0/8   unassigned      YES unset  down                  down    \nGigabitEthernet1/0/9   unassigned      YES unset  down                  down    \nGigabitEthernet1/0/10  unassigned      YES unset  down                  down    \nGigabitEthernet1/0/11  unassigned      YES unset  up                    up      \nGigabitEthernet1/0/12  unassigned      YES unset  down                  down    \nGigabitEthernet1/0/13  unassigned      YES unset  up                    up      \nGigabitEthernet1/0/14  unassigned      YES unset  down                  down    \nGigabitEthernet1/0/15  unassigned      YES unset  down                  down    \nGigabitEthernet1/0/16  unassigned      YES unset  down                  down    \nGigabitEthernet1/0/17  unassigned      YES unset  down                  down    \nGigabitEthernet1/0/18  unassigned      YES unset  down                  down    \nGigabitEthernet1/0/19  unassigned      YES unset  down                  down    \nGigabitEthernet1/0/20  unassigned      YES unset  down                  down    \nGigabitEthernet1/0/21  unassigned      YES unset  down                  down    \nGigabitEthernet1/0/22  unassigned      YES unset  down                  down    \nGigabitEthernet1/0/23  unassigned      YES unset  down                  down    \nGigabitEthernet1/0/24  unassigned      YES unset  down                  down    \nGigabitEthernet1/0/25  unassigned      YES unset  down                  down    \nGigabitEthernet1/0/26  unassigned      YES unset  down                  down    \nGigabitEthernet1/0/27  unassigned      YES unset  down                  down    \nGigabitEthernet1/0/28  unassigned      YES unset  down                  down    \nGigabitEthernet1/0/29  unassigned      YES unset  down                  down    \nGigabitEthernet1/0/30  unassigned      YES unset  down                  down    \nGigabitEthernet1/0/31  unassigned      YES unset  down                  down    \nGigabitEthernet1/0/32  unassigned      YES unset  down                  down    \nGigabitEthernet1/0/33  unassigned      YES unset  down                  down    \nGigabitEthernet1/0/34  unassigned      YES unset  down                  down    \nGigabitEthernet1/0/35  unassigned      YES unset  down                  down    \nGigabitEthernet1/0/36  unassigned      YES unset  down                  down    \nGigabitEthernet1/0/37  unassigned      YES unset  down                  down    \nGigabitEthernet1/0/38  unassigned      YES unset  down                  down    \nGigabitEthernet1/0/39  unassigned      YES unset  down                  down    \nGigabitEthernet1/0/40  unassigned      YES unset  down                  down    \nGigabitEthernet1/0/41  unassigned      YES unset  down                  down    \nGigabitEthernet1/0/42  unassigned      YES unset  down                  down    \nGigabitEthernet1/0/43  unassigned      YES unset  down                  down    \nGigabitEthernet1/0/44  unassigned      YES unset  down                  down    \nGigabitEthernet1/0/45  unassigned      YES unset  down                  down    \nGigabitEthernet1/0/46  unassigned      YES unset  down                  down    \nGigabitEthernet1/0/47  unassigned      YES unset  down                  down    \nGigabitEthernet1/0/48  unassigned      YES unset  down                  down    \nGigabitEthernet1/1/1   unassigned      YES unset  down                  down    \nGigabitEthernet1/1/2   unassigned      YES unset  down                  down    \nGigabitEthernet1/1/3   unassigned      YES unset  down                  down    \nGigabitEthernet1/1/4   unassigned      YES unset  down                  down    \nTe1/1/1                unassigned      YES unset  down                  down    \nTe1/1/2                unassigned      YES unset  down                  down    \nTe1/1/3                unassigned      YES unset  down                  down    \nTe1/1/4                unassigned      YES unset  down                  down    \nTe1/1/5                unassigned      YES unset  down                  down    \nTe1/1/6                unassigned      YES unset  down                  down    \nTe1/1/7                unassigned      YES unset  down                  down    \nTe1/1/8                unassigned      YES unset  down                  down    \nFo1/1/1                unassigned      YES unset  down                  down    \nFo1/1/2                unassigned      YES unset  down                  down    \nTwentyFiveGigE1/1/1    unassigned      YES unset  down                  down    \nTwentyFiveGigE1/1/2    unassigned      YES unset  down                  down    \nAp1/0/1                unassigned      YES unset  up                    up      \nAccessTunnel0          unassigned      YES unset  up                    up      \nAccessTunnel1          unassigned      YES unset  up                    up      \nL2LISP0                192.168.112.58  YES unset  up                    up      \nL2LISP0.8188           192.168.112.58  YES unset  up                    up      \nL2LISP0.8189           192.168.112.58  YES unset  up                    up      \nL2LISP0.8190           192.168.112.58  YES unset  up                    up      \nL2LISP0.8196           192.168.112.58  YES unset  up                    up      \nLISP0                  unassigned      YES unset  up                    up      \nLISP0.4097             192.168.112.58  YES unset  up                    up      \nLISP0.4099             172.16.112.1    YES unset  up                    up      \nLISP0.4100             172.16.113.1    YES unset  up                    up      \nLoopback0              192.168.112.58  YES NVRAM  up                    up      \nTunnel0                192.168.112.58  YES unset  up                    up      \np0-1E#"
```

## Genie parsing
The problem with the raw querying of arbitrary commands is that the processing of the results is due to be done manually. If you wanted to just report on a specific value or interface, it would be required to process this information using regex, textFSM or other tools.

However, the Cisco RADKit framework includes Genie. This is a utility which comprises a series of predefined parsers that take these raw inputs and automatically parse them into well-defined dictionaries. This translates into easier data handling for any purpose.

> Cisco maintains [a list of commands which are supported by Genie parsers](). As you can see, these are filtered based on command and platform. Sometimes a parser will be supported for IOS, but not for IOSXE, for example. If the parser that you need is not available, you can either [request it to the Cisco RADKit business unit](), or create it yourself. Instructions for creating and mounting are available [here](https://pubhub.devnetcloud.com/media/pyats-development-guide/docs/writeparser/writeparser.html) and [here](https://radkit.cisco.com/docs/integrations/genie_local_parsers.html).

For this example, you want to return only the `status` and `protocol` of the interfaces within the device. However, it is required to support both `iosxr` and `iosxe`, as the parser is different:

```
@app.get("/device/{device_name}/interfaces/brief")
def parse_ip_int(device_name: str) -> Any:
    '''
        Extracts the interfaces brief of a specific device.
        The result is parsed into a JSON object.
    '''
    device_type = 'iosxr' if service.inventory[device_name].device_type == 'IOS_XR' else 'iosxe'
    single_result = service.inventory[device_name].exec("show ip interface brief").wait()
    parsed = radkit_genie.parse(single_result, os=device_type)
    values = parsed[device_name]["show ip interface brief"].data
    
    for key in values['interface']:
        values['interface'][key]['name'] = key
        
        # Homologation of formats for JSON payload
        if device_type == 'iosxe':
            values['interface'][key]['interface_status'] = values['interface'][key]['status']
            values['interface'][key]['protocol_status'] = values['interface'][key]['protocol']

    return json.loads(json.dumps(values))
```

The Genie parser will try to guess the `os` type on a best-effort basis, however it is a good practice to provide it as well. It is possible to get this type with the property `device_type` of each device contained in our `service` instance.

To return the same JSON structure regardless of the `os`, you can do some data manipulation afterwards, as shown above.

When invoked, the endpoint returns the following result:

```
curl "http://localhost:8000/device/p0-1e/interfaces/brief"
```

```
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
    "GigabitEthernet1/0/1": {
      "ip_address": "unassigned",
      "interface_is_ok": "YES",
      "method": "unset",
      "status": "down",
      "protocol": "down",
      "name": "GigabitEthernet1/0/1",
      "interface_status": "down",
      "protocol_status": "down"
    },
    "GigabitEthernet1/0/2": {
      "ip_address": "192.168.112.35",
      "interface_is_ok": "YES",
      "method": "NVRAM",
      "status": "up",
      "protocol": "up",
      "name": "GigabitEthernet1/0/2",
      "interface_status": "up",
      "protocol_status": "up"
    },
. . .
```

## InfluxDB for time-series data

## References

