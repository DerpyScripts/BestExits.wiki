# Naming rules
In order for you to programmatically select specific exits off the platform, we follow a set of specific rules as to how we name them.

### From /platform/exits
When the exit type is set to `"exit"`, the name of the exit off the platform will usually equal to the name of the street where the street-level entrance to the station is located. If the exit leads to multiple streets, all names will be included, separated by a forward slash surrounded by spaces (`" / "`).  
The only exception to this is when there is a major landmark near the exit, such as Harrod's or the O2 arena, in which case the exit will be named after them instead of the streets.

### From /platform/interchanges
When using the platform interchangea API, the interchange will not be named (will be equal to `null`) as they should not be displayed to the user at the end of the journey, but rather be displayed between two steps of the journey where they need to change trains. Please use the `interchange_line` and `interchange_direction` properties to determine if the interchange is relevant to the user.