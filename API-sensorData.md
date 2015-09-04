`sensorData` is collection of sensor packets. Each packet (entry) holds the readings from location and motion sensors of the device. A sensor packet can look like below object.

```
{
  "timestamp": 1441308654919,
  "rideId": 69973,
  "tagId": 3,
  "geo": {
    "latitude": 12.9291352,
    "longitude": 77.6369049,
    "accuracy": 135.19500732421875,
    "altitude": null,
    "altitudeAccuracy": null,
    "heading": null,
    "speed": null
  },
  "acc": {
    "x": 2.079010009765625,
    "y": 6.55084228515625,
    "z": 7.060791015625
  }
}
```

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
  data: <createdSensorPacket>
}
```

## GET /sensorData/:rideId
Gets all sensor reading packets for the given `rideId`.

### Response 
```
{
  success: true,
  data: [
    <sensorPacket1>,
    <sensorPacket2>,
      .
      .
      .
  ]
}
```
