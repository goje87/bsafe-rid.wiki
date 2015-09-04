Following endpoints are used to perform actions on collection `sensorData`.

## POST /sensorData
Creates a new entry with the sensor readings given in the query strings.

### Query Params

* `rideId`: Ride ID to which the sensor data belongs to.
* `tagId`: ID of the tag to which the current portion of ride belongs to.
* `version`: 1, version of the packet format.
* `timestamp`: Timestamp at which the reading was recorded.
* `accX`, `accY`, `accZ`: Accelerometer readings in X, Y and Z axes.
* `geoLatitude`, `geoLongitude`: Geolocation readings for latitude and longitude.
* `geoAccuracy`: Accuracy of Geolocation's latitude and longitude readings.
* `geoAltitude`, `geoAltitudeAccuracy`: Geolocation readings for altitude (if available) and its accuracy.
* `geoHeading`: Horizontal direction in which the movement is headed.
* `geoSpeed`: Ground speed of the movement.

### Response 
```
{
  success: true,
  data: <createdObject>
}
```

## GET /sensorData/:rideId
Gets all sensor readings for the given `rideId`.

### Response 
```
{
}
```
