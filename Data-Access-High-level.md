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
**Method:** _PUT_

**URL:** _http://pmapi/db/_**databaseName**_/replication/pull

**Input:** JSON dictionary specifying the service-side channels to add or remove from replication restrictions:

    {
        "add" : ["channelOne", "channelTwo"]
        "remove" : ["channelThree", "channelFour"]
    }

Alternatively the boolean value **removeall**: 

    {
        "removeall" : true
    }

Either **add**, **remove** or both, or the **removeall** parameter must be included.

If **removeall** is included and true, and **add** or **remove** is also included, the **add** or **remove** will be ignored and all channels will be removed from the restrictions.

If **removeall** is included and not true, and **add** or **remove** is also included, the **removeall** will be ignored, and the **add** or **remove** values will be used to configure the channel restrictions.

If pull channels are configured before initial replication is setup (see POST above) then the channel configuration provided will be used for the default configuration when replication is first established.

**Output:**  HTTP Status codes:
- 200 (OK) if inputs are valid, and the channels configuration operation was successful. 
- 400 (Bad Request) if the input dictionary was missing, invalid, or did not contain expected parameters.
   
**A word about channel configuration**

Adding channels *restricts* the documents that are sent from the server to the client to only those documents associated with the configured channels. If no channels are configured, the user will receive all documents to which they have access. Because documents such as the pm-app document and the web-app documents are used in the general control of Predix Mobile, take care if using this channel restriction as you could cause the system to not replicate critical documents the system needs to function.

---
**Method:** _PUT_

**URL:** _http://pmapi/db/_**databaseName**_/replication/push

Sets the active filter and parameters. Only one filter can be active at a time.

**Input:** JSON dictionary specifying the client-side filter to use in determing what documents to send to the server.

    {
        "filter" : "myFilter"
        "parameters" : {"someKey", "someValue"}
    }

The **filter** parameter is required, the **parameters** parameter may be included.

The **filter** parameter is the name of the filter, as defined within the Container code. The filter name must be predefined in the native code in order to use the filter.

The **parameters** parameter is supplied to the filter code when determining if a document should be replication from the client to the server.

**Output:**  HTTP Status codes:
- 200 (OK) if inputs are valid, and the filter configuration operation was successful. 
- 400 (Bad Request) if the input dictionary was missing, invalid, did not contain expected parameters, or if the named **filter** was not defined in the native container code.

Filters are used to restrict what data is sent from the client to the server, a complement of channels. As such, filters should be used with caution, as if they are used incorrectly they could prevent needed information from flowing to the server.

---
**Method:** _GET_

**URL:** _http://pmapi/db/_**databaseName**_/replication_

**Output:** Standard HTTP status codes. 404 if Replication has not been configured yet. JSON dictionary containing information about replication status. Dictionary will contain two top-level elements: **push** and **pull** for the two replication directions. Each top-level element will contain a dictionary containing **status**, **changesCount**, and **completedChangesCount**.

Optionally, if there have been recent replication errors there may be the elements **lastErrorCode** and **lastErrorDescription**.

If a Push replication filter has been configured the **push** section will have the element **filter** and if parameters for that filter have been configured, **parameters**

If a list of Pull replication channels have been configured, the **pull** section will have a string array **channels** element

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

A normal replication status when push filters, and pull channels have been configured

    {
      "push" : {
                  "status" : "Idle",
                  "changesCount" : "0",  
                  "completedChangesCount" : "0",
                  "filter" : "MyFilter",
                  "parameters" : {"parameterOne" : "someValue"}
               }
      "pull" : {
                  "status" : "Idle",
                  "changesCount" : "0",  
                  "completedChangesCount" : "0",
                  "channels" : ["channelOne", "channelTwo"]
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
