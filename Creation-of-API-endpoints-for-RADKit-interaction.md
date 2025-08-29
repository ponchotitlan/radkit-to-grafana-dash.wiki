This document describes the process for creating API endpoints that make use of your RADKit Server to query information about your network.

# The `fastapi-middleware` container
This process is enabled by the container `fastapi-middleware` created by the Docker Compose file of this repository. This container is based on a python image, and it leverages the official RADKit SDK for inspecting your RADKit server's device inventory, sending commands to the devices, and retrieving/parsing the results.

The container mounts a FastAPI web server as soon as it is created, and authenticates the user provided in the `config.yaml` file in the RADKit cloud.

> It is assumed that this user was previously onboarded in the RADKit cloud with the command `make onboard`. Please follow the instructions in the README of this repository for this step if you haven't done so.

Once the user is successfully authenticated, the FastAPI server is ready to receive API requests to any of its endpoints. Our task now is to create new endpoints that make use of our RADKit Server to query, parse and process configurations.

# API endpoints with the Python RADKit SDK
## The `service` object

## Raw querying

## Genie parsing

## InfluxDB for time-series data 

