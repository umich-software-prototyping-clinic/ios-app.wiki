Google Analytics is very specialized and offers many services for analytics. Before getting into the actual analytics, let us first download and put the files in the right place as the [tutorial](https://developers.google.com/analytics/devguides/collection/ios/v3/) on this is very unclear.

**CONFIGURATION OF GOOGLE ANALYTICS**

1. First, press the **GET A CONFIGURATION FILE** button on the page and follow the steps. This part is pretty simple and straightforward and does not need any explanation. 

   **NOTE:** In one of the steps, the iOS bundle id is asked for. In this spot select the bundle id from the iOS app and paste it.

2. Next, you will get a **.plist** file that you need to download. 

3. Now place this .plist file in the project directory like so, in the picture below.

![](http://i.imgur.com/tmBU7Jy.png)

**USING GOOGLE ANALYTICS**

*  First, put the starter code given in the tutorial in the appropriate function in AppDelegate.m. It would look something like this.

![](http://i.imgur.com/abTgp5P.png)

*   Next, in order to track all the significant analytics of the application. There is a certain amount of code that needs to be included in the source code of the application.

   Code Usage And Analytics Capabilites:<br/>
   * Include the following started code on your Home Screen inside the viewDidLoad function
     
     **let tracker = GAI.sharedInstance().defaultTracker<br/>**
     **let builder = GAIDictionaryBuilder.createScreenView()<br/>**
     **tracker.set(kGAIScreenName, value: "Home Screen")<br/>**

     Here is a screenshot to make things easier for you:
     ![](http://i.imgur.com/ILeIkgE.png)

     What this does is that it tracks all the functionalities given below.

   * Google Analytics can be used to track the following and are very easy to notice and understand just by using the Google Analytics interface.
     1. # of sessions
     2. # of users
     3. Active Users, organized hourly, daily, weekly, monthly (similar to retention rate)
     4. Session duration
     5. Screens per session
     6. Exact number of views on each screen (total, not per session)
      
   * Google Analytics Interface
     ![](http://i.imgur.com/dRkq6fS.png)

     By looking at the picture above, you can get an idea of what the interface looks like. Please learn more about some of the built-in features [here](https://github.com/umich-software-prototyping-clinic/web-app/wiki/Using-Google-Analytics)

*   Now that the basic functionality has been setup, this is an explanation of how some of the code would work and how to use it to track some important information (this is just an example):
    1. In the current application, put the code provided above in each of the pages and change the name of the pages appropriately. This should be able to give you session tracking on each of the pages.
    2. Put the same above code in the logout button function and name it something appropriate so that when the Parse sign-up and login page are visible, they are all under the same screen name.
    3. Another idea to explore is that associated with triggers. Just like in parse triggers can be put in each of the functions associated with each of the buttons like logout,login,sign-up etc to track how many times they have been clicked. Find the starter code [here](https://developers.google.com/analytics/devguides/collection/ios/v3/events#overview)
       
*   After all the above coding is done, go to the interface, click on Real time on the side bar and select the overview option and you can clearly see all the tracking in Real Time right there!

**NOTE**: One of the biggest advantage of using google analytics is the fact that tracking only takes place when the screen is loaded, or in general, a particular instance is loaded. 

*   Next, let us take a look at Google Analytics User Tracking
    Since users need their privacy about how long they are in an application and what screens they are viewing, google does not let us get information about specific users, but identifies each user with a unique ID to be a unique user.
    1. First go to [this link](https://support.google.com/analytics/answer/3123666) and set up the user ID page to make sure that user ID tracking can indeed be done and the functionality can be used.
    2. Now, paste the following code in your login area this way:
       ![](http://i.imgur.com/YzLKrS4.png)
       
       This code just sets the current user ID to the PFUser.current()?.username (which is the username you get from Parse) and sending the tracking information to Google Analytics. Here is a screenshot as proof that the uid is actually being sent:

      ![](http://i.imgur.com/L81Lky9.png)
       
      Note that &uid - pvsingh is the id being sent to Google Analytics which it recognizes as a unique user ID.
    3. Next, go to Google Analytics and view unique user analytics (this cannot be done in real time due to security issues again). Here is a screenshot on how it can be done:

       ![](http://i.imgur.com/O14JF7v.png)

      All the orange areas show that the user has not been tracked when the session was activated during that time or that there was no user login.

      The assigned and unassigned areas mean that the user has logged in and it shows the number of users that have logged in in a certain period of time and the unassigned shows the times the user has not logged in and is browsing the application, respectively. So assigned essentially shows the number of unique active users over a certain which is also justified in the Pi chart. In this example, there was only one user at the time the tracking took place. Hence, there is only 1 assigned user, which is pvsingh.

Good job! You are now done with tracking analytics for your application.
    