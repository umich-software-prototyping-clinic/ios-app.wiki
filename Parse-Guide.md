# We will sign up for Parse
You need your own parse account to use the template app. Accounts are free, but Parse starts charging after a certain level of activity. For an MVP, you will not reach that threshold.

1. Go to <a href="http://parse.com/" target="_blank">parse.com</a> and click the 'start now for free' button
**IMPORTANT: Right now there is currently no way to create accounts so you should use these login credentials. username: pvsingh94@gmail.com, pw: eecs498w16**
2. Signup and enter an app name. You can change the app name later if you need to.
3. Add a user
**In the Core tab, add a User class.**
![](http://i.imgur.com/zi3u66y.png)
![](http://i.imgur.com/n0hLMDn.png)
![](http://i.imgur.com/y1ZtNEp.png)
**Add a name column** - The name should be 'name' 
![](http://i.imgur.com/EOi16GO.png)
![](http://i.imgur.com/umohE4m.png)
3. Get your keys
**Go to the settings tab. Then go to the keys page.**
![](http://i.imgur.com/1zypkvT.png)
**Copy down the Application ID, JavaScript Key, and REST API keys. Don't publish these because they identify your program to Parse.**
You can simply paste the keys into a word document or some other temporary place. The copy button may not work, but selecting the text, right-clicking and selecting copy should work if this is an issue.
![](http://i.imgur.com/zWMyVOs.png)

# Add keys to the app
### Now, you should have the following two keys that we need to be able to connect to parse: Application ID and Client key
1. Open the project in Xcode
Open **Xcode**, and use **File > Open**. Select **AppDelegate.swift** and click the open button. This will open the file.
2. Now, you want to add the following function in the file and then add in your keys in front of the keys specified (i.e. Application ID and Client key)
![](https://github.com/umich-software-prototyping-clinic/ios-app/blob/master/screenshots/parse.keys.png)
3. Use **File > Save** to save the file.

## Now your app can talk to Parse!
You can now go to step 5 in the [setup guide](https://github.com/umich-software-prototyping-clinic/ios-app/wiki)