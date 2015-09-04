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
}
```

## POST /rideInfo
Created a new document in rideInfo indicating the status and few other details of a ride. It creates a ride with default status as `inprogress`.

### Request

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