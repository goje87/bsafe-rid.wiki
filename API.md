As of now the base URL for all the endpoints would be http://bsafe.goje87.com:3000. And the responses would be of below format.

```
In case of success:
-------------------------------
{
  success: true,
  data: <responseData>
}


In case of error:
-------------------------------
{
  success: false,
  error: {
    message: <errorMessageStr>,
    code: <errorCode>
  }
}
```

## POST /rideInfo
Creates a new document in rideInfo indicating the status and few other details of a ride. It creates a ride with default status as `inprogress`.

### Query Params

* `rideId`: CAP generated ID for ride (required).
* `startedAt`: Time when the ride was started (required).

### Response

```
{
  success: true,
  data: {
    rideId: <rideId>,
    status: inprogress|completed,
    startedAt: <timestamp>
  }
}
```

## PUT /rideInfo/:rideId
Updates the ride info document of the given `rideId`.

### Query Params

* `status`: Status of the ride (enum: `inprogress`|`completed`).
* `endedAt`: Timestamp at which the ride ended.
* `startedAt`: Timestamp at which the ride started.

### Response

```
{
  success: true,
  data: {
    rideId: <rideId>,
    status: inprogress|completed,
    startedAt: <timestamp>,
    endedAt: <timestamp>
  }
}
```

## GET /rideInfo/:rideId
Gets the ride info document of the given `rideId`.

### Response

```
{
  success: true,
  data: {
    rideId: <rideId>,
    status: inprogress|completed,
    startedAt: <timestamp>,
    endedAt: <timestamp>
  }
}
```
