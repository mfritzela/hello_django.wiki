## Sensors

| **Endpoint**                          | **GET**                                              | **POST**                   | **PUT/PATCH**                             | **DELETE**                 |
|---------------------------------------|------------------------------------------------------|----------------------------|-------------------------------------------|----------------------------|
| /sensors                              | Show collection of sensors                           | Create new sensor instance |                                           |                            |
| /sensors/{id}                         | Show information of sensor with id={id}              |                            | Update information of sensor with id={id} | Delete sensor with id={id} |
| /sensors/{id}/readings                | Show readings of sensor with id={id}                 |                            |                                           |                            |
| /sensors/type/{type}                  | Show collection of sensors of type={type}            |                            |                                           |                            |
| /sensors/type/{type}/readings         | Show readings of sensors of type={type}              |                            |                                           |                            |
| /sensors/location/{location}          | Show collection of sensors where location={location} |                            |                                           |                            |
| /sensors/location/{location}/readings | Show readings of sensors where location={location}   |                            |                                           |                            |
| /sensors/{id}/readings/stats          | Show statistics of readings of sensor with id={id}   |                            |                                           |                            |

## Sensor Readings

| **Endpoint**                                 | **GET**                                                       | **POST**                             | **PUT/PATCH**               | **DELETE**                 |
|----------------------------------------------|---------------------------------------------------------------|--------------------------------------|-----------------------------|----------------------------|
| /readings                                    | Show collection of readings                                   | Create a new sensor reading instance |                             |                            |
| /readings/{id}                               | Show reading with id={id}                                     |                                      | Update reading with id={id} | Delete sensor with id={id} |
| /readings/?timestamp={YYYY-MM-DDTHH:MM}      | Show readings created at the specified datetime               |                                      |                             |                            |
| /readings/?from_timestamp={YYYY-MM-DDTHH:MM} | Show readings created after the specified datetime            |                                      |                             |                            |
| /readings/?ordering={ordering_field}         | Show readings ordered by one of the specified ordering fields |                                      |                             |                            |

Notes:
1. URL parameters can be conbined to create more complex queries. 
2. For the timestamp URL parameter, hours and minutes can be ommited (defaults to 00:00).
3. Ordering is asceding, but can be descending by prepending a `-` to the odering field.

Example: `/readings/?from_timestamp=2022-11-08&ordering=-reading__value`

### Ordering Fields

* reading__value
* timestamp