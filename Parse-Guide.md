# # Host a Parse API with [back4app](https://www.back4app.com/)

1. **Sign up** for an account on back4app
2. In the apps tab, press **Build new Parse app** and enter an app name. You can change the app name later if you need to.
![newapp](http://i.imgur.com/f8fqjwr.png)
3. Go back to the apps tab and click on your app to view it. Click on **Parse Dashboard**.
![newapp](http://i.imgur.com/aPVR1dq.png)
4. Add a user: 
**In the Core tab, add a User class.**
![](http://i.imgur.com/EHDdEaR.png)
![](http://i.imgur.com/JF8Qf1D.png)
**Add a name column** - The name should be 'name' 
![](http://i.imgur.com/f9tyl0U.png)
![](http://i.imgur.com/wWtkZlj.png)
5. Get your keys
**Go to the settings tab. Then go to the keys page.**
![](http://i.imgur.com/66w9VL4.png)
![](http://i.imgur.com/lIsh2rL.png)
**Copy down the Application ID, JavaScript Key, and REST API keys. Don't publish these because they identify your program to Parse.**
You can simply paste the keys into a word document or some other temporary place. The copy button may not work, but selecting the text, right-clicking and selecting copy should work if this is an issue.

# Add keys to the app
### Now, you should have the following two keys that you need to be able to connect to parse: Application ID and Client key
1. Open the project in Xcode
Open **Xcode**, and use **File > Open**. Select **AppDelegate.swift** and click the open button. This will open the file.
2. Now, you want to add the following function in the file and then add in your keys in front of the keys specified (i.e. Application ID and Client key)
![](https://github.com/umich-software-prototyping-clinic/ios-app/blob/master/screenshots/parse.keys.png)
3. Use **File > Save** to save the file.

## Now your app can talk to Parse!
You can now go to step 5 in the [setup guide](https://github.com/umich-software-prototyping-clinic/ios-app/wiki)