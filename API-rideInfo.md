Following endpoints perform actions on the documents belonging to collection `rideInfo`.

## POST /rideInfo
Creates a new document in rideInfo indicating the status and few other details of a ride. It creates a ride with default status as `inprogress`.

### Query Params

* `rideId`: CAP generated ID for ride (required).
* `startedAt`: Time when the ride was started (required).
* `userId`: userId of user posting the data (required).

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