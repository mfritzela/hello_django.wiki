# Sensors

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

## /sensors/{id}

* **GET** = Shows sensor with the specified id. If a sensor of the specified id does not exist in the database a 404 error is returned.
* **PUT/PATCH** = Update fields of sensor of the specified id.
* **DELETE** = Delete sensor with the specified id. (When a sensor is deleted all of the readings belonging to the sensor are also deleted, because `on_delete` of `SensorReadings`'s foreign key has been set to `CASCADE`).

## /sensors/{id}/readings

* **GET** = Shows readings of sensor with the specified id. If a sensor of the specified id does not exist it **it returns an empty list**

## /sensors/type/{type}

* **GET** = Lists sensors of the specified type. If the type specified is not one of the valid available types it returns an error 400 Bad Request.

## /sensors/type/{type}/readings

* **GET** = Shows readings of sensors of the specified type. If the type selected is not one of the valid available types **it returns an empty list**

## /sensors/location/{location}

* **GET**

## /sensors/location/{location}/readings

* **GET**

## /sensors/{id}/readings/stats

* **GET** = Shows statistics of readings of sensor with the specified id. The statistics returned are the average value of readings, and the minimum and maximum value.<br> Statistics can only be calculated for sensor readings of types `int` or `float` and for sensors that have at least one sensor reading. If statistics cannot be calculated an error 405 (Method Not Allowed) is returned

***

# Sensor Readings

| **Endpoint**                                 | **GET**                                                       | **POST**                             | **PUT/PATCH**               | **DELETE**                 |
|----------------------------------------------|---------------------------------------------------------------|--------------------------------------|-----------------------------|----------------------------|
| /readings                                    | Show collection of readings                                   | Create a new sensor reading instance |                             |                            |
| /readings/{id}                               | Show reading with id={id}                                     |                                      | Update reading with id={id} | Delete reading with id={id} |
| /readings/?timestamp={YYYY-MM-DDTHH:MM}      | Show readings created at the specified datetime               |                                      |                             |                            |
| /readings/?from_timestamp={YYYY-MM-DDTHH:MM} | Show readings created after the specified datetime            |                                      |                             |                            |
| /readings/?ordering={ordering_field}         | Show readings ordered by one of the specified ordering fields |                                      |                             |                            |

Notes:
1. URL parameters can be combined to create more complex queries. 
2. For the timestamp URL parameter, hours and minutes can be omitted (defaults to 00:00).
3. Ordering is ascending, but can be descending by prepending a `-` to the ordering field.

Example: `/readings/?from_timestamp=2022-11-08&ordering=-reading__value`

## /readings/{id}
* **GET** = Shows reading of the specified id. If a reading of the specified the id does not exist in the database a 404 error is returned.
* **PUT/PATCH** = Update fields of reading of the specified id.
* **DELETE** = Delete reading of the specified id.

## URL Parameters
### Timestamp and From_Timestamp

Using these URL parameters the user can filter readings based on their `timestamp` attribute.
The timestamp must be in the format `YYYY-MM-DDTHH:MM` but hours and minutes can be omitted (defaults to 00:00). So 2022-11-08 is equivalent to 2022-11-08T00:00.
* **timestamp** = lists exact matches to the value given
* **from_timestamp** = lists readings with timestamps greater than (>) the value given

### Ordering Fields

* reading__value
* timestamp