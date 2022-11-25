List of calls to demonstrate API functionality (this is not an exhaustive list)

Sensors:
* List all sensors: `/myapi/sensors/`
* List sensors of type Humidity: `/myapi/sensors/type/Humidity`
* List readings of sensors located in B1: `/myapi/sensors/location/B1/readings/`
* List readings with timestamp 2022-11-08T16:25:00: `/myapi/readings/?timestamp=2022-11-08T16:25:00Z`
* List readings of sensor with id 2: `http://127.0.0.1:8000/myapi/sensors/5/readings/`
* Show statistics of readings of sensor with id 2: `http://127.0.0.1:8000/myapi/sensors/5/readings/stats/`

Readings:
* List all readings: `/myapi/readings/`
* Show reading with id 5: `/myapi/readings/5/`
* List all readings ordered by reading value (descending): `/myapi/readings/?ordering=-reading__value`
* List all readings of a specified datetime: `/myapi/readings/?from_timestamp=2022-11-08`
