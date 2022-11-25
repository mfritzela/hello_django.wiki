Django models are the Python classes that represent the objects in the database.

For this project, the following models are defined:

![image](https://user-images.githubusercontent.com/113194115/203940122-b7de80f2-7542-4ce9-964d-6c20cde8f4d1.png)

There are two models, for the Sensors and the Sensor Readings. They are linked by a foreign key, the SensorReading references the Sensor's primary key, defining a one-to-many relationship: A sensor can have more than one readings belonging to it, but each Sensor Reading belongs to a single Sensor. On a delete operation the behavior is set to CASCADE, meaning that if a sensor instance is deleted, all of its associated readings are deleted from the database.

### Sensor Model
The field `type` of the `Sensor` model is restricted to allow only valid sensor types (Humidity, Temperature, Acoustic).

### SensorReading Model
The field `reading` of the `SensorReading` model is defined to be a JSON field, to allow flexibilty for different types of reading data and possible extensions. `SensorReading` instances are expected to have a "type" and a "value" property (e.g. `{"type": "int", "value": 5}`) at minimum. <br> *It is assumed that each type of Sensor produces one type of reading only.*

