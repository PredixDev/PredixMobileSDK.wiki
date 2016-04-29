####Description: Connectivity Service
Returns state of network connectivity and authentication of the device

**Method:** _GET_

**URL:** _http://pmapi/connectivity_

**Output:** Standard HTTP status codes, and response data JSON array of connectivity flags.

**Possible flags:**
* Offline
* Internet
* Online
* Wifi
* Cell
* Authenticated
* OfflineAuthenticated

####Exclusive State Groups:

The flags in each of the below groups are exclusive, and at most one flag from each of the groups will be present in the connectivity result returned:

**Connection State:**
* Offline
* Internet
* Online

**Connection Type:**
* Wifi
* Cell

**Authenticated State:**
* Authenticated
* OfflineAuthenticated

**Connection State Group Notes:**
- "Online" indicates that a connection to the current target server is available.
- "Internet" indicates that the device reports it is connected to the internet, however a connection cannot be established with the current target server.
- "Offline" indicates that the device reports no network connection is currently available.

**Connection Type Group Notes:**
- If "Online" or "Internet" is present in the result list, then either "Wifi" or "Cell" will also be present in the result list.

**Authenticated State Group Notes:**
- "Authenticated" will be included in the result list, if "Online" is present in the result list, and the current user session is still active on the target server. (If the target server rejects the current user session as invalid, then "Authenticated" will not be included in the result list.)
- "OfflineAuthenticated" will be included in the result list, if the user session was created via offline authentication. 



**Examples:**

If a device is offline the response data will contain a single element: `["Offline"]`

If a device cannot access it's configured server, but can access the internet in general the response data will contain "Internet" but not "Online", i.e.: `["Internet", "Wifi"]`

If a device is online via Wifi, but the user is not authenticated the response data would be: `["Online", "Wifi"]`

If a device is online via Cell, with an authenticated user the response data would be: `["Online", "Cell", "Authenticated"]`