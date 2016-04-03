There are 2 ways of getting analytics in iOS-app development. 

The first way of doing it is by using just the [Parse Dashboard](https://github.com/umich-software-prototyping-clinic/web-app/wiki/Using-Parse-for-Analytics). In order to be able to use this, the following code needs to be pasted in the AppDelegate.swift file, in the func application:

**Parse.enableLocalDatastore()**
**Parse.setApplicationId("[YOUR APPLICATION ID]", clientKey:**  **"[YOUR KEY]")**
**PFAnalytics.trackAppOpenedWithLaunchOptionsInBackground(launchOptions, block: nil)**

This is a screenshot of that:
![](http://i.imgur.com/5ps6wAQ.png)

Note: Ignore all the other code in the function for now except the Parse code

This overrides the function and sets up the Parse analytics instance, to be able to send all the analytics data to the Parse Dashboard for tracking.

This wiki contains information about Custom Analysis of iOS applications.

**PARSE CUSTOM ANALYTICS**

There are a number of ways to track analytics using code on Parse, but the easiest and best way to do it is by using triggers. Simply put a trigger on every page where once clicked or loaded will trigger a function that will send all the information 

In order to understand this better, let's do an example of this and how to track it.

1. First type **PFAnalytics.trackEvent("@Openpage");** in the **viewDidLoad()** function in your ViewController function of Choice that you would like to track.

2. Next, all you have to do is run the application locally and the tracking should begin.

3. Go to the Parse Dashboard -> Analytics -> Explorer -> Tables -> Add Query -> Choose Option from Recent Queries.

4. You should see a table of different values for each of the events that you have put

5. Next, just click on Run Query

Here is a screenshot showing all the above options:

![](http://i.imgur.com/m9zgFp0.png?1)

Note: Unfortunately Parse has changed a bit and writing custom code for tracking on Charts is not an option anymore. They have a built-in mechanism of making custom events from predefined analytics functions.

The second way of doing it is by using [Google Analytics](https://github.com/umich-software-prototyping-clinic/ios-app/wiki/Google-Analytics) , which is my personal preference.