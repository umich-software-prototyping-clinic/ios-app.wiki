**Here is an example of how to add a button to the screen:**  

1. Find the "project navigator" in Xcode. We have attached a screenshot of what it looks like here:  

![] (http://www.weston-fl.com/blog/images/xcode4-select-sourcefile.jpg)  
2. Click on viewController.swift in the Project Navigator. This will bring up the file. In order to add a button, we will be adding code to this file.  
3. In the "ViewController" class, create a new function called "createButton()". The following steps guide you through the creation of the button:  
**First, we create the button:** 
```
let button = UIButton();
```
**Then, we add a "title" or name for the button:**
```
button.setTitle("Add", forState: .Normal)
```
**Then, we make the button blue in color**
```
button.setTitleColor(UIColor.blueColor(), forState: .Normal)
```
**After this, we add the position and size of the button**
```
button.frame = CGRectMake(200, 65, 46, 30) // X, Y, width, height
```
**Then, we add a target to the button so that the "buttonPressed" function is called whenever the button is pressed. We still need to define this function**
```
button.addTarget(self, action: "buttonPressed:", forControlEvents: .TouchUpInside)
```
**Then, we add the button to the view.**
```
self.view.addSubview(button)
```
     
4. Then add an action to the button by typing in the next line: button.addTarget(self,action: "printAction",forControlEvents: .TouchUpInside)  
5. Create a new function named "printAction" underneath this code and make it print some text to the screen  
6. Click the "play" button on the top left of Xcode and you should see this button in your application  
7. Every time you click this button, some text should print to the screen  
