(For a list of available notifications that you can subscribe to, click [here](https://github.com/PredixDev/PredixMobileSDK/wiki/Posted-Notifications))

In addition to subscribing to notifications using Javascript via the ([Notify Service](https://github.com/PredixDev/PredixMobileSDK/wiki/Notify)), you can write native Java code within the Android/Desktop container apps and subscribe to standard or custom notifications.

### Examples

In order to use the ```@Subscribe``` tag, you will need to import the Guava EventBus library (```com.google.common.eventbus.Subscribe```).


#### Subscribing to [ReachabilityWatcherNotification](https://github.com/PredixDev/PredixMobileSDK/wiki/Posted-Notifications#connectivity):

```java 
    ...
    @Subscribe
    public void listenForReachabilityChanges(ReachabilityWatcherNotification reachabilityNotification) {
        Set<ReachabilityStatus> notification = reachabilityNotification.getPayload();
        if (notification.contains(ReachabilityStatus.Authenticated) && notification.contains(ReachabilityStatus.Online)) {
            PredixSDKLogger.debug("We are now authenticated and online!");
        }
    }
    ...
```
#### Creating and subscribing to custom notifications:

You can subscribe to custom notifications(extending ```NotificationBase```) natively or by using NotifyService. For example, you can subscribe to notification name, "TemperatureChangedNotification", to receive all temperature change notifications as shown in the example below:

```java 
public class temperatureApp
{
    private int temperature = 72;

    // Calling setTemperature will notify users about temperature changes (posting a notification)
    public void setTemperature(int currentTemperature)
    {
        temperature = currentTemperature;
        NotificationBus.defaultInstance().postNotification(new TemperatureChangedNotification());
    }
}

class temperatureAppUser
{
    private static int hot = 90;
    private static int cold = 32;

    // Subscribe our listeners (annotated with @Subcribe) to sent notifcations
    public void startListening() {
        PlatformImpl.instance.getNotificationRegistrar().registerListener(this);
    }

    // Unsubscribe listeners in this class from notification
    public void stopListening() {
        PlatformImpl.instance.getNotificationRegistrar().unRegisterListener(this);
    }

    // As a user of the temperature app (subscriber to temperature notifications), the user
    // will determine how to go about their day
    @Subscribe
    public void temperatureChangedNotificationListener(TemperatureChangedNotification notification)
    {
        int newTemperature = notification.getPayload();
        if (newTemperature >= hot)
        {
            PredixSDKLogger.info("Looks like it's pretty hot today!");
        }
        else if (newTemperature <= cold)
        {
            PredixSDKLogger.info("I shouldn't forget my heavy jacket today");
        }
    }
}

// This is our custom notification which extends com.ge.predix.mobile.platform.NotificationBase
class TemperatureChangedNotification extends NotificationBase<Integer>
{
    public TemperatureChangedNotification(Integer temperature)
    {
        super(temperature);
    }

    @Override
    public String getName()
    {
        return "TemperatureChangedNotification";
    }
}

```

---
