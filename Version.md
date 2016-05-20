####Description: Returns version and device information

**Method:** _GET_

**URL:** _http://pmapi/version_

**Output:** Status code 200, data in JSON dictionary form with the following keys:

#####Keys:
* **predix_mobile_sdk_version** : Version number of the Predix Mobile SDK
* **predix_mobile_sdk_build_version** : Build version number of the Predix Mobile SDK
* **application_version** : Version number of the current container app
* **application_build_version** : Build version number of the current container app
* **application_bundle_id** : Bundle Id of the iOS container app
* **electron_version** : Version number of Electron the client is using
* **java_version** : Version number of Java the Electron client is using
* **server_hostname** : Configured server hostname
* **device_model** : Hardware description or device type
* **device_OS** : Operating system name
* **device_OS_version** : Operating system version number
* **database_version** : Couchbase Lite version number
* **locale** : Current running locale

These keys provide for compatibility. May be deprecated in the future.
* **PredixMobileVersion** : Matches **predix_mobile_sdk_build_version**
* **ContainerVersion** : Matches **application_build_version**
* **SyncGateway** : Matches **server_hostname**


#####Platform Differences:

Due to differences in platforms, not all keys are supported, or even make sense on all platforms Predix Mobile supports.

The Electron client will not include these keys:
* predix_mobile_sdk_version
* predix_mobile_sdk_build_version
* application_version
* application_bundle_id
* PredixMobileVersion

The iOS client will not include these keys:
* electron_version
* java_version

#####Example response:

    {
        "locale":"en_US",
        "PredixMobileVersion":"1.7.361",
        "SyncGateway":"abc1234.run.aws-usw02-pr.ice.predix.io",
        "server_hostname":"abc1234.run.aws-usw02-pr.ice.predix.io",
        "ContainerVersion":"1.7",
        "database_version":"1.2.1 (unofficial)",
        "device_model":"iPhone",
        "application_bundle_id":"com.ge.ent.PredixMobileReferenceApp",
        "predix_mobile_sdk_version":"1.7",
        "device_OS":"iPhone OS",
        "device_OS_version":"9.3",
        "application_build_version":"1.7",
        "predix_mobile_sdk_build_version":"1.7.361",
        "application_version":"1.7"
    }