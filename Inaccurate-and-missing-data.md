# Inaccurate and missing data
Due to how data is collected, stored, and processed before being served, the API is unable to provide platform and exit predictions for some stations and some specific platforms.  
This is usually due to one line using a large number of platforms at one station, or multiple lines sharing the same route while having separate platforms.
The stations listed below will not return any information regarding the predicted platform number, door opening side, nor the best sections, carriages, and doors to be at for a fast exit. No error will be thrown, the values will simply be equal to null. An array of possible platforms will usually still be provided, but no specific prediction will be made.
> Most issues in the table below will be fixed in the near future with the addition of an optional 'line' parameter, that will make predicting platforms easier. They will still return no data if this parameter is not used.

| Station                        | Lines/Platforms                                                            |
| ------------------------------ | -------------------------------------------------------------------------- |
| Euston                         | Northbound Northern line (both branches) and Victoria line                 |
| King's Cross / St Pancras      | Southbound Northern line and northbound Victoria line                      |
| Charing Cross                  | Northbound Northern line and northbound Bakerloo line                      |
| Embankment                     | Northern line and Bakerloo line platforms                                  |
| Waterloo                       | Southbound Northern line and southbound Bakerloo line                      |
| Baker Street                   | Northbound Metropolitan line and westbound Circle/H&C line                 |

### Other smaller issues
Predictions are loose and unspecific for any station where one line uses more than one platform in one direction. This will almost always set the door opening side value to null, and will usually also remove the door and carriage if the exits for the different platforms don't line up to each other.  
If the API isn't able to accurately predict the platform or exit locations, it won't return it when requested so as to not confuse users with inaccurate information.  
We class an accurate prediction as when a train uses one specific platform for nearly all timetabled passenger services, with the exceptions of depot entries and exits. An example of an inaccurate prediction is when a station or line operator decides what platform a train should enter, usually based on if other platforms are taken (e.g. Earl's Court, where sections, carriages and doors are returned, but door opening side is set to null).