As of now the base URL for all the endpoints would be http://bsafe.goje87.com:3000. And all the responses would be of below format.

#### Incase of success
```
{
  success: true,
  data: <responseData>
}
```

#### Incase of error
```
{
  success: false,
  error: {
    message: <errorMessageStr>,
    code: <errorCode>
  }
}
```

## Endpoints
* [[rideInfo|API rideInfo]]
* [[sensorData|API sensorData]]