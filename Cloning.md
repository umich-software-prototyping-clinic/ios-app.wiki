#**INSTRUCTIONS TO CLONE/OPEN CODE** 

**A.1) The first option is to download the project:**

1. Go back to the repository in Github in which the project is present or open it in a new tab.

2. On the right just above the project files, there is an option that reads "Download ZIP"

3. Click on it and download it.

4. Open the files and you will find the ios-app project

![](https://github.com/umich-software-prototyping-clinic/ios-app/blob/master/screenshots/download.png)

**A.2) The second option is to use the command line on the terminal:**

1. The terminal is an interface in which you can type and execute text based commands. For now this is all you have to know. To find terminal on mac, type 'terminal' on spotlight search and select Terminal to open it. It should look something like this:
![](https://github.com/umich-software-prototyping-clinic/ios-app/blob/master/screenshots/terminal.png)

2. Now, on the command line open a folder in which you would like to put all you iOS app creations. To open a new folder just type the command: mkdir folder_name (here, 'folder_name' would be the name of the folder that you wish to have)

3. Then, go into the new folder that you created and type the command: cd folder_name. 
After that, type the command: git clone <project link> ios_application (or any other name of choice, this is just a name given on the local machine and will not affect the main files in the git repository). 

4. This will take all the files in the repository and put them on you local machine ( a local  machine is another way of saying personal computer but since this is code and we are using the actual operating system it is called a local machine).

![](https://github.com/umich-software-prototyping-clinic/ios-app/blob/master/screenshots/download1.png)

Note: If you don't remember where you made your repository, just write the following command on the terminal which will give you the path of the folder:
find ~/ -type f -name "folder_name"
      
**B) Download cocoapods to install pod files through this link https://cocoapods.org/**
  
  You don't have to worry about what this is for now. This is an extension or to put it more plainly, a library that will help your project run. Just go to the specified website and follow the instructions on how to download cocoapods. 

**C) After following the above steps install the podfiles by doing pod install on command line:**

1. Go to the command line again in the same folder where you cloned your iOS application.

2. Type "pod install" (Again, don't worry about what this is, only the person who wrote this would understand what it does!).

3. But other than that, cocoapods is needed in this application to use parse as the backend.

**D) Open project that you cloned in step 1 by clicking the "iOS app.xcworkspace" file in the project directory of the current application by just double clicking on it**

![](https://github.com/umich-software-prototyping-clinic/ios-app/blob/master/screenshots/download2.png)

**E) Once you opened it, on the top left, there will be a play button that you can use to run your application and right next to it will be the device that you can select to display it on. These devices range from iPhone 4s to iPhone 6s Plus. Run it on any one of them and it should work** 

![](https://github.com/umich-software-prototyping-clinic/ios-app/blob/master/screenshots/download3.png)
