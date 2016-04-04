Google Analytics is very specialized and offers many services for analytics. Before getting into the actual analytics, let us first download and put the files in the right place as the [tutorial](https://developers.google.com/analytics/devguides/collection/ios/v3/) on this is very unclear.

**CONFIGURATION OF GOOGLE ANALYTICS**

1. First, press the **GET A CONFIGURATION FILE** button on the page and follow the steps. This part is pretty simple and straightforward and does not need any explanation. 

   **NOTE:** In one of the steps, the iOS bundle id is asked for. In this spot select the bundle id from the iOS app and paste it.

2. Next, you will get a **.plist** file that you need to download. 

3. Now place this .plist file in the project directory like so, in the picture below.

![](http://i.imgur.com/tmBU7Jy.png)

Now after all of the above steps are done, we focus on overriding some functions in the AppDelegate.m function.

1. First, put the starter code given in the tutorial in the appropriate function in AppDelegate.m. It would look something like this.

![](http://i.imgur.com/abTgp5P.png)

2. Next, in order to track all the significant analytics of the application. There is a certain amount of code that needs to be included in the source code of the application.

   Code Usage And Analytics Capabilites:<br/>
   * Google Analytics can be used to track the following
     1. Monthly/Daily active use
     2. Session length/time in app # of sessions
     3. Screens viewed/time on screens per session
     4. Retention Rate — Over # of users
     5. Key events that move user towards “ultimate” in-app action
 