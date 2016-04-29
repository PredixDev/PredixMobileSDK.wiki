####Description: Connectivity Service
Returns state of network connectivity and authentication of the device

**Method:** _GET_

**URL:** _http://pmapi/connectivity_

**Output:** Standard HTTP status codes, and response data JSON array of connectivity flags.

Possible flags:
* Wifi
* Cell
* Offline
* Online
* Internet
* Authenticated
* OfflineAuthenticated

The below flag groups are exclusive, and only at most one flag from each of the below groups will be present in the connectivity release returned:

####Exclusive State Groups:

**Connection State:**
* Offline
* Online
* Internet

**Connection Type:**
* Wifi
* Cell

**Authenticated State:**
* Authenticated
* OfflineAuthenticated

**Connection State Group Notes:**
- "Online" indicates that a connection to the current target server is available.
- "Internet" indicates that the device reports that it is connected to the internet, but it is unable to connect to the current target server.
- "Offline" indicates that the device reports that no network connection currently exists.

**Connection Type Group Notes:**
- If "Online" or "Internet" is present, then either "Wifi" or "Cell" will also be present in the key list.

**Authenticated State Group Notes:**
- If the user has authenticated online, and has an active connection to the server, then "Authenticated" will be included in the key list.
- "Authenticated" will be included in the key list, if "Online" is present in the key list, and the user's session is still valid with the target server.
- "OfflineAuthenticated" will be included in the key list, if the user entered the app via offline authentication. 



**Examples:**

If a device is offline the response data will contain a single element: `["Offline"]`

If a device cannot access it's configured server, but can access the internet in general the response data will contain "Internet" but not "Online", i.e.: `["Internet", "Wifi"]`

If a device is online via Wifi, but the user is not authenticated the response data would be: `["Online", "Wifi"]`

If a device is online via Cell, with an authenticated user the response data would be: `["Online", "Cell", "Authenticated"]`