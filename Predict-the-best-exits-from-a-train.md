# /platform/exits
This endpoint returns the best section of a train to be in for a fast exit off the platform.

> Please note that each "exit" refers to an exit off the *platform*, not out of the station. A station with multiple street-level exits may have one exit per platform, and a station with one street-level exit may have multiple exits off the platform (usually for interchanges).

***

### Request URL
```
[NOT AVAILABLE YET]/platform/exits
```

### Parameters
| Parameter    | Description                                           | Example                          |
| ------------ | ----------------------------------------------------- | -------------------------------- |
| station_id   | The NAPTAN ID of the destination station              | 940GZZLUGFD                      |
| platform_no  | The platform that the train will arrive at.           | 1                                |
| previous_id  | The NAPTAN ID of the previous station along the route | 940GZZLUPER                      |
| api_key      | Optional API key to stop rate-limiting                | 210c6efe0436ffd1bb28bf236ad75f83 |

> The parameters `platform_no` and `previous_id` are **mutually exclusive**. We recommend that you use `platform_no` to specify at which platform the train will arrive for better accuracy. If you do not know at which platform the train will arrive, specify the NAPTAN ID of the station (using `previous_id`) that comes just before your destination (`station_id`). This will predict the platform at which the train will arrive, but decreases quickest exit accuracy for some stations.

***

### Response values
| Parameter    | Value                                                                    |
| ------------ | ------------------------------------------------------------------------ |
| success      | True by default, false if error occurred.                                |
| platform     | Platform number that you specified or was predicted<sup>[1]</sup>        |
| exits        | Array containing Exit objects that represent each exit off the platform  |

#### Exit object
[TODO: Add documentation for exit object]