The project includes a collection scheduler that uses a cron job to periodically collect data from RADKit via the FastAPI middleware and push it to InfluxDB.

The tool has two components:
1. Bash file for creating the cron job in your host (Linux-based only!)
2. Container image based on Python for running a python file which calls your FastAPI endpoints

Every time that the cron job is triggered, the bash script creates/runs a Docker image based on `radkit-to-grafana-collection-scheduler/Dockerfile`, which once created runs the file `main.py`. It is there where your code for invoking your API endpoints goes.

# ⏰ Setting up Data Collection (Cron Job)

1.  Navigate to the `radkit-to-grafana-collection-scheduler/` directory:

    ```bash
    cd radkit-to-grafana-collection-scheduler/
    ```

2.  To **add or update** the cron job, you need a `schedule.yaml` file defining the desired cron schedule. An example `schedule.yaml` might look like this to run every 5 minutes:

    ```yaml
    # schedule.yaml
    cron_schedule: "*/5 * * * *"
    ```

3.  Run the `create-cron-collection.sh` script to add or update the cron job:

    ```bash
    ./create-cron-collection.sh add schedule.yaml
    ```

4.  To **remove** the existing cron job created by this script:

    ```bash
    ./create-cron-collection.sh remove
    ```

# 🐍 API endpoint calls
Your code for invoking the relevant API endpoints from your FastAPI container must be implemented in the file `radkit-to-grafana-collection-scheduler/main.py`.

The relevant API endpoints must exist beforehand in your FastAPI container. For more information on how to do this, check [this guide](https://github.com/ponchotitlan/radkit-to-grafana-dash/wiki/API-endpoints-for-RADKit-interaction).

```python
import requests

def main():
    """
    Main function to execute all the API endpoint calls to your FastAPI container.
    Your calls will be executed whenever the cron job is triggered.
    The `requests` library is imported for this purpose.
    """
    pass

if __name__ == "__main__":
    main()
```