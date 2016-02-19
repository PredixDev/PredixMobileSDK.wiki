####Description: Connectivity Service
Returns state of network connectivity and authentication of the device

**Method:** _GET_

**URL:** _http://pmapi/connectivity_

**Output:** Standard HTTP status codes, and response data JSON array of connectivity flags.

Possible flags:
* Offline
* Online
* Wifi
* Cell
* Authenticated
* OfflineAuthenticated
* Internet

**Examples:**

If a device is offline the response data will contain a single element: `["Offline"]`

If a device cannot access it's configured server, but can access the internet in general the response data will contain "Internet" but not "Online", i.e.: `["Internet", "Wifi"]`

If a device is online via Wifi, but the user is not authenticated the response data would be: `["Online", "Wifi"]`

If a device is online via Cell, with an authenticated user the response data would be: `["Online", "Cell", "Authenticated"]`