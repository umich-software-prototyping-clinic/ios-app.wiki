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
**Then, we make the button blue in color:**
```
button.setTitleColor(UIColor.blueColor(), forState: .Normal)
```
**After this, we add the position and size of the button:**
```
button.frame = CGRectMake(200, 65, 46, 30) // X, Y, width, height
```
**Then, we add a target to the button so that the "buttonPressed" function is called whenever the button is pressed. We still need to define this function.**
```
button.addTarget(self, action: "buttonPressed:", forControlEvents: .TouchUpInside)
```
**Then, we add the button to the view:**
```
self.view.addSubview(button)
```
*After the above steps, the "createButton()" function should have the following code:*  
```
func createButton () {
        let button = UIButton();
        button.setTitle("Add", forState: .Normal)
        button.setTitleColor(UIColor.blueColor(), forState: .Normal)
        button.frame = CGRectMake(200, 65, 46, 30) // X, Y, width, height
        button.addTarget(self, action: "buttonPressed:", forControlEvents: .TouchUpInside)
        self.view.addSubview(button)
    }
```
**Now, we will define the "buttonPressed" function, which will also be placed in the ViewController Class. This function
will create an alert message that will pop up when the button is pressed. Here is the code for this function:** 
```
func buttonPressed(sender: UIButton!) {
        var alertView = UIAlertView();
        alertView.addButtonWithTitle("OK");
        alertView.title = "Alert";
        alertView.message = "Button Pressed!!!";
        alertView.show();
    }
```


