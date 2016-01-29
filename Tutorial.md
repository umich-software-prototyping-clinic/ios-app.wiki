
#TUTORIAL/START DEVELOPING

**1) Get familiar with Swift, the language that we have used to develop the iOS application by using these [Swift tutorials](http://www.raywenderlich.com/115253/swift-2-tutorial-a-quick-start)**

**2) Get familiar with the Object library in Xcode:**  
The Object library in Xcode contains all the different objects, such as button, text fields, tables, etc. that you will need while developing your application. Here is a screenshot of the Object library in Xcode:  
[Object library] (http://dab1nmslvvntp.cloudfront.net/wp-content/uploads/2014/10/1414502867Screenshot-2014-10-28-13.49.45.png)

**3) Follow tutorials online as needed for help; few examples are available here: [Online tutorials](https://github.com/umich-software-prototyping-clinic/ios-app/wiki/Online-tutorials)**

**Example: Adding button to screen:**

1. In order to add a button to current screen that prints to screen, go to viewController.swift and create a new button by typing: let button = UIButton().

2. Then add an action to the button by typing: button.addTarget(self,action: "printAction",forControlEvents: .TouchUpInside)


The printAction function is a function you will write that will print something to the screen.

**Test the application locally by clicking on all the buttons and making sure that all the sign ups and local buttons work well.**