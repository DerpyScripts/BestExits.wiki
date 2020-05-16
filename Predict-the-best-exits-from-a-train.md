# /platform/exits
This endpoint returns the best section of a train to be in for a fast exit off the platform.

> Please note that each "exit" refers to an exit off the *platform*, not out of the station. A station with multiple street-level exits may have one exit per platform, and a station with one street-level exit may have multiple exits off the platform (usually for interchanges).

***

### Request URL
```
https://arturs.site/apis/bestexits/platform/exits
```

### Parameters
| Parameter     | Description                                           | Example                              |
| ------------- | ----------------------------------------------------- | ------------------------------------ |
| `station_id`  | The NAPTAN ID of the destination station              | `"940GZZLUGFD"`                      |
| `platform_no` | The platform that the train will arrive at.           | `1`                                  |
| `previous_id` | The NAPTAN ID of the previous station along the route | `"940GZZLUPER"`                      |
| `api_key`     | Optional API key to stop rate-limiting                | `"210c6efe0436ffd1bb28bf236ad75f83"` |

> The parameters `platform_no` and `previous_id` are **mutually exclusive**. We recommend that you use `platform_no` to specify at which platform the train will arrive for better accuracy. If you do not know at which platform the train will arrive, specify the NAPTAN ID of the station (using `previous_id`) that comes just before your destination (`station_id`). This will predict the platform at which the train will arrive, but decreases quickest exit accuracy for some stations.

***

### Response values
| Parameter    | Value                                                                    |
| ------------ | ------------------------------------------------------------------------ |
| `success`    | `true` by default, `false` if error occurred.                            |
| `platform`   | Platform number that you specified or was predicted<sup>[1]</sup>.       |
| `direction`  | The direction in which the train is travelling. Possible values: [`"northbound"`, `"eastbound"`, `"southbound"`, `"westbound"`].                                            |
| `side`       | The side on which the doors of the train will open at the platform. Possible values: [`"left"`, `"right"`, `"both"`, `null`]<sup>[2]</sup>.                                               |
| `exits`      | Array containing Exit objects that represent each exit off the platform. |

#### Exit object
| Parameter    | Value                                                                    |
| ------------ | ------------------------------------------------------------------------ |
| `name`       | The name of the exit off the platform<sup>[3]</sup>.                     |
| `type`       | Type of exit. Possible values: [`"exit"`, `"interchange"`].              |
| `mode`       | Travel mode of the next platform. Possible values: [`"underground"`, `"overground"`, `"dlr"`, `"tfl-rail"`, `"national-rail"`]                                                          |
| `line`       | Tube line if `mode` is `"underground"` (separated by commas in alphabetical order if more than one line use the platform(s)), National Rail line (as defined in the TfL API) if `mode` is `"national-rail", `null` for any other value.                                                               |
| `direction`  | Direction of next platform. Possible values: [`"northbound"`, `"eastbound"`, `"southbound"`, `"westbound"`, `null`]. Null if there are multiple platforms that don't go in the same direction. |
| `sections`   | Array containing best sections of a train to be on for a fast exit. Possible values in array: [`"front"`, `"middle"`, `"back"`]<sup>[2]</sup>.                                          |
| `carriage`   | Integer representing best carriage from the front of the train to be on for a fast exit<sup>[2][4]</sup>.                                                                                |
| `door`       | Integer representing best door from the front of the carriage to be on for a fast exit<sup>[2][4]</sup>.                                                                                |

***

<sup>[1]</sup> If you specify `platform_no`, this value is equal to the value you specified. If you specified `previous_id`, this will contain a prediction of what platform the train may arrive on. If we are unable to predict the single platform, this value will be an array containing all the possible platforms.  
<sup>[2]</sup> When you specify `previous_id` instead of a `platform_no`, this value may be equal to `null` for some stations if we are unable to accurately predict what platform the train will arrive at.  
<sup>[3]</sup> There are specific exit naming rules that we follow, so you can programmatically determine what each exit leads to. [More info](https://github.com/DerpyScripts/BestExits/wiki/Rules-for-naming-exits).  
<sup>[4]</sup> If the exit off the platform is large, or two platforms are adjacent to each other, the `carriage` and/or `door` may be equal to null (`door` will never be specified if carriage is `null`).

***

### Example request (specific platform)
```
https://arturs.site/apis/bestexits/platform/exits?station_id=940GZZLUGFD&platform_no=1&api_key=210c6efe0436ffd1bb28bf236ad75f83
```
This will return the best exits from platform 1 (westbound) at Greenford (GFD). In this case there are 2 exits: one to the station exit, the other to the National Rail bay platform. The best carriage and door are null for the interchange<sup>[3]</sup> because the two platforms are adjacent.

#### Response
```json
{
  "success": true,
  "platform": 1,
  "direction": "westbound",
  "side": "right",
  "exits": [
    {
      "name": "Oldfield Lane South",
      "type": "exit",
      "sections": ["front"],
      "carriage": 1,
      "door": 1
    },
    {
      "name": "National Rail platform",
      "type": "interchange",
      "sections": ["middle", "back"],
      "carriage": null,
      "door": null
    }
  ]
}
```

***

### Example request (error)
```
https://arturs.site/apis/bestexits/platform/exits?station_id=940GZZLUBAN&previous_id=940GZZLUHBN&api_key=210c6efe0436ffd1bb28bf236ad75f83
```
This should return the platform number and direction of the train arriving at Bank (BAN) from Holborn (HBN). However this returns an error as the station named in `previous_id` must be exactly one stop away.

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
| "Invalid platform_no" | `platform_no` isn't numeric or doesn't match a platform at `station_id`.         |
| "Invalid previous_id" | `previous_id` doesn't match any stations adjacent to `station_id`.               |
| "Missing platform_no or previous_id" | Either `platform_no` or `previous_id` must be specified.          |
| "Data not available"  | Data for `station_id` hasn't been collected yet.                                 |