Que : Is the SDK requesting for location permission from the user, because it is asking for CoreLocation framework to be added?

Ans : It does not ask the user for any location permission. It takes location of the user only if your app has taken permission from the user.

***


Que : What are the main things to be taken care of in project settings?

Ans : The main things to be taken care in project settings are

* Go to project settings,select 'Targets'. Click on 'Capabilities' tab. Turn 'ON' 'Background Modes' and select 'Background fetch' and 'Remote notifications'.

***



Que : Should I strip the '<', '>' and spaces before passing the push token via `[[NotifyManager sharedManager] registerForPushNotificationUsingDeviceToken:deviceToken]`?

Ans : NO. We do that for you. Just send the push token as such you are receiving from `-(void) application:(UIApplication *)application didRegisterForRemoteNotificationsWithDeviceToken:(NSData *)deviceToken`
