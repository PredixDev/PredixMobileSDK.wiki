####Description: Data Access Low level Service
Passes requests to local Couchbase REST API

**URL:** _http://pmapi/cdb/_**databasename**_/..._

If **databasename** is not yet created locally the database will be created, if it is the expected database name as configured for the application. The tilde character can also be used to represent the database name in all CDB service calls.

After creation, the request will be forwarded to the Couchbase REST API by replacing the host name, and removing the first path component (cdb). All request components, headers, method, HTTP body, etc, will be passed to the Couchbase REST API system.

**Output:** Forwarded without change from the Couchbase REST API response.

[Couchbase Lite REST API documentation](http://developer.couchbase.com/documentation/mobile/1.1.0/develop/references/couchbase-lite/rest-api/index.html)