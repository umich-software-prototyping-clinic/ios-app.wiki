There are 2 ways of getting analytics in iOS-app development. 

The first way of doing it is by using just the [Parse Dashboard](https://github.com/umich-software-prototyping-clinic/web-app/wiki/Using-Parse-for-Analytics). In order to be able to use this, the following code needs to be pasted in the AppDelegate.swift file, in the func application:

**Parse.enableLocalDatastore()**
**Parse.setApplicationId("UupX0XrYIW7e8oCslrIA3jN6pwxy2eYU4hKSEABn", clientKey:**  **"nCS4k20DeYONBOXoiOxwW1bzjRx9gjlyrMVvN09R")**
**PFAnalytics.trackAppOpenedWithLaunchOptionsInBackground(launchOptions, block: nil)**

This overrides the function and sets up the Parse analytics instance, to be able to send all the analytics data to the Parse Dashboard for tracking.

This wiki contains information about Custom Analysis of iOS applications.

Parse does not have the best analytics so Google Analytics is used as well.

**PARSE CUSTOM ANALYTICS**