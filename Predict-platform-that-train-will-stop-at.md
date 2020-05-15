# /platform/predict
This endpoint returns the direction and platform number at which the train should arrive at.

> Please note that this is an **experimental** API that is only available for _most_ Underground, Overground and DLR stations. This API cannot currently predict the platform for National Rail trains. If a train may stop at more than one platform and it is not possible to determine which one it will use, more than one platform is returned.

***

### Request URL
```
https://arturs.site/apis/bestexits/platform/predict
```

### Parameters
| Parameter    | Description                                           | Example                          |
| ------------ | ----------------------------------------------------- | -------------------------------- |
| station_id   | The NAPTAN ID of the destination station              | 940GZZLUGFD                      |
| previous_id  | The NAPTAN ID of the previous station along the route | 940GZZLUPER                      |
| api_key      | Optional API key to stop rate-limiting                | 210c6efe0436ffd1bb28bf236ad75f83 |

***

### Example request (single platform)
```
https://arturs.site/apis/bestexits/platform/predict?station_id=940GZZLUGFD&previous_id=940GZZLUPER&api_key=210c6efe0436ffd1bb28bf236ad75f83
```
This will return the platform number and direction of the train arriving at Greenford (GFD) from Perivale (PER).

#### Response
```json
{
  "success": true,
  "platforms": [1],
  "direction": "westbound"
}
```

***

### Example request (multiple platforms)
```
https://arturs.site/apis/bestexits/platform/predict?station_id=940GZZLUBAN&previous_id=940GZZLUWLO&api_key=210c6efe0436ffd1bb28bf236ad75f83
```
This will return the direction of the train arriving at Bank (BAN) from Waterloo (WLO), and the platforms that it could possibly stop at.

#### Response
```json
{
  "success": true,
  "platforms": [7, 8],
  "direction": "westbound"
}
```

***

### Example request (error)
```
https://arturs.site/apis/bestexits/platform/predict?station_id=940GZZLUBAN&previous_id=940GZZLUHBN&api_key=210c6efe0436ffd1bb28bf236ad75f83
```
This will return the platform number and direction of the train arriving at Bank (BAN) from Holborn (HBN). This returns an error as the station named in `previous_id` must be exactly one stop away.

#### Response
```json
{
  "success": false,
  "error": "Invalid previous_id"
}
```

#### Possible errors
| Error message         | Explanation                                                                      |
| --------------------- | -------------------------------------------------------------------------------- |
| "Invalid api_key"     | The API key you submitted isn't valid. Contact for more information.             |
| "Invalid station_id"  | `station_id` does not match an Underground, Overground or DLR station.           |
| "Invalid previous_id" | `previous_id` doesn't match any stations adjacent to `station_id`.               |
| "Data not available"  | Data for `station_id` hasn't been collected yet.                                 |
| "Rate limit reached"  | Currently not used, but may be implemented in the future.                        |