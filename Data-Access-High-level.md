####Description: Data Access High level
Couchbase management and other high-level capabilities

For all calls described below **databaseName** must be the expected database name as configured for the application, or the tilde "~" character, which can be used to represent the configured database name in all DB service calls. If **databasename** is not yet created locally the database will be created at the time the call is made.

#####Replication Configuration
**Method:** _POST_

**URL:** _http://pmapi/db/_**databaseName**_/replication_

**Optional Query:** _wait_ or _wait=true_
Declaring _wait_ will cause the DBService to not be complete until initial replication has occurred.

**Input:** JSON dictionary specifying the URL for replication:

    {
        "replicationURL" : "https://myserver.com/mypath/databaseName"
    }

**Output:** Standard HTTP status codes.

Replication will be automatically started, and will continue as long as the device has connectivity and is authenticated. If connectivity and/or authentication is lost, replication will resume once connectivity and authentication is reestablished. _See [Connectivity Service](./Connectivity-Service)_

---
**Method:** _GET_

**URL:** _http://pmapi/db/_**databaseName**_/replication_

**Output:** Standard HTTP status codes. 404 if Replication has not been configured yet. JSON dictionary containing information about replication status. Dictionary will contain two top-level elements: **push** and **pull** for the two replication directions. Each top-level element will contain a dictionary containing **status**, **changesCount**, and **completedChangesCount**. Optionally, if there have been recent replication errors there may be the elements **lastErrorCode** and **lastErrorDescription**.

Possible values for the **status** element are:

* Active
* Idle
* Offline
* Stopped

**Examples:**

A normal replication status when no replication is occurring:

    {
      "push" : {
                  "status" : "Idle",
                  "changesCount" : "0",  
                  "completedChangesCount" : "0"
               }
      "pull" : {
                  "status" : "Idle",
                  "changesCount" : "0",  
                  "completedChangesCount" : "0"
               }
    }

A normal replication status an active replication is occurring:

    {
      "push" : {
                  "status" : "Active",
                  "changesCount" : "10",  
                  "completedChangesCount" : "3"
               }
      "pull" : {
                  "status" : "Idle",
                  "changesCount" : "0",  
                  "completedChangesCount" : "0"
               }
    }

A replication status after a problem:

    {
      "push" : {
                  "status" : "Idle",
                  "changesCount" : "0",  
                  "completedChangesCount" : "0"
                  "lastErrorCode" : "123"
                  "lastErrorDescription" : "This is a description of the push error"
               }
      "pull" : {
                  "status" : "Idle",
                  "changesCount" : "0",  
                  "completedChangesCount" : "0"
                  "lastErrorCode" : "123"
                  "lastErrorDescription" : "This is a description of the pull error"
               }
    }

---
#####Document retrieval
**Method:** _GET_

**URL:** _http://pmapi/db/_**databaseName**_/document/_**documentId**

**Output:** Standard HTTP status codes and JSON of properties from document with id of **documentId**.

---
#####Document retrieval by type
**Method:** _GET_

**URL:** _http://pmapi/db/_**databaseName**_/type/_**type**

**Output:** Standard HTTP status codes and JSON array of properties from documents with type of **type**.


---
#####Shutting down Couchbase
**Method:** _POST_

**URL:** _http://pmapi/db/close_

**Output:** Standard HTTP status codes.

Closes the local Couchbase manager and cleans up all associated objects. Any replication is stopped and replication objects are cleaned up.

---
#####Document attachment retrieval
**Method:** _GET_

**URL:** _http://pmapi/db/_**databaseName**_/attachments/_**documentId**

**Output:** Standard HTTP status codes and JSON indicating success and path of attachment file:

    {
        "ok" : "true"
        "attachments_path" : "root_path_to_unzipped_attachments"
    }


---
#####Adding attachments
**Method:** _POST_

**URL:** _http://pmapi/db/_**databaseName**_/attachments/_**documentId**

**Input:** HTTP Body contains dictionary with following key/values:

**Headers:** The request header "Content-Type" should be set to the value "application/json" (e.g. "Content-Type: application/json")

* **contenttype:**  MIME Content type of attachment
* **name:** Optional name to use for attachment. Defaults to filename in URL if not provided
* **url:** URL of attachment.  (Note: On iOS, can be a local or remote URL, e.g. file://, http://, etc.).

_**OR**_

**URL:** _http://pmapi/db/_**databaseName**_/attachments/_**documentId**?contenttype=_type_&name=_name.ext_

**Input:** HTTP Body contains raw binary data of attachment

**Headers:** The request header "Content-Type" should be set to the value "application/octet-stream" (e.g. "Content-Type: application/octet-stream")

###### Query String Parameters:
* **contenttype:**  MIME Content type of attachment
* **name:** Name to use for attachment.

**Output:**
* 201 - New attachment created. Data return will be properties of document
* 400 - Bad request, path or HTTP body values are incorrect
* 404 - **documentId** was not found
* 500 - Error saving attachment. Error description will be in data return.
