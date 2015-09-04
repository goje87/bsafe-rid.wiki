Following endpoints are the ones that are supported.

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