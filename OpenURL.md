####Description: Opens URL on device external to app


This service is available on the iOS, MacOS, and Electron for Windows platforms.


**Method:** _POST_

**URL:** _http://pmapi/openurl_

**Input:** JSON dictionary

Dictionary must contain element: url

**Output:** Standard HTTP status codes only. No data returned.

---
**Example Input JSONs**

Open mail app, and start new message:

    {

      "url": "mailto://someone@example.com?Subject=Hello%20again"
    
    }

Initiate a phone call:

    {

      "url": "tel:1-800-555-1212"
    
    }

Open Facebook:

    {

      "url": "fb://feed"
    
    }

Open Page in Safari:

    {

      "url": "https://www.google.com"
    
    }