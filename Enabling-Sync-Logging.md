1. Launch Xcode and open your project that uses the Predix Mobile SDK
1. Click on the project name and press edit scheme ![](https://developer.apple.com/library/content/documentation/General/Conceptual/WatchKitProgrammingGuide/Art/edit_scheme_menu_2x.png)
1. Click on run
1. Click on Arguments, then add and check the following to the Arguments Passed On Launch section:

    -Log YES

    -LogSyncVerbose YES

![Example](https://github.com/couchbase/couchbase-lite-ios/wiki/logging.png)

**NOTE:**  You don't need the flags shown in the image, just Log and LogSyncVerbose

4. Press close and run the simulator
