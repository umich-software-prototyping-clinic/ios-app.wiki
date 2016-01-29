
#TUTORIAL/START DEVELOPING

**1) Get familiar with Swift, the language that we have used to develop the iOS application by using these [Swift tutorials](http://www.raywenderlich.com/115253/swift-2-tutorial-a-quick-start)**

**2) Get familiar with the Object library in Xcode:**  
The Object library in Xcode contains all the different objects, such as button, text fields, tables, etc. that you will need while developing your application. Here is a screenshot of the Object library in Xcode:  
![] (http://appliftonews.ru/upload/img/103.png)

**3) Follow tutorials online as needed for help; few examples are available here: [Online tutorials](https://github.com/umich-software-prototyping-clinic/ios-app/wiki/Online-tutorials)**

**Here is an example of how to add a button to the screen:**  

1. Find the "project navigator" in Xcode. We have attached a screenshot of what it looks like here:  

![] (http://www.weston-fl.com/blog/images/xcode4-select-sourcefile.jpg)  
2. Click on viewController.swift in the Project Navigator. This will bring up the file.  
3. Create a new button by typing: let button = UIButton() in the file.  
4. Then add an action to the button by typing in the next line: button.addTarget(self,action: "printAction",forControlEvents: .TouchUpInside)  
5. Create a new function named "printAction" underneath this code and make it print some text to the screen  
6. Click the "play" button on the top left of Xcode and you should see this button in your application  
7. Every time you click this button, some text should print to the screen  
