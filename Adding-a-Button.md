**Here is an example of how to add a button to the screen:**  

1. Find the "project navigator" in Xcode. We have attached a screenshot of what it looks like here:  

![] (http://www.weston-fl.com/blog/images/xcode4-select-sourcefile.jpg)  
2. Click on viewController.swift in the Project Navigator. This will bring up the file. In order to add a button, we will be adding code to this file.  
3. In the "ViewController" class, create a new method called "createButton()". The following steps guide you through the creation of the button:  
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
**Then, we add a target to the button so that the "buttonPressed" method is called whenever the button is pressed. We still need to define this method.**
```
button.addTarget(self, action: "buttonPressed:", forControlEvents: .TouchUpInside)
```
**Then, we add the button to the view:**
```
self.view.addSubview(button)
```
*After the above steps, the "createButton()" method should have the following code:*  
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
**Now, we will define the "buttonPressed()" method, which will also be placed in the ViewController Class. This method
will create an alert message that will pop up when the button is pressed. Here is the code for this method:** 
```
func buttonPressed(sender: UIButton!) {
        var alertView = UIAlertView();
        alertView.addButtonWithTitle("OK");
        alertView.title = "Alert";
        alertView.message = "Button Pressed!!!";
        alertView.show();
    }
```
**Now, we need to call the "createButton()" method in the "viewDidLoad()" method. The updated "viewDidLoad()" method
will be the following:**  
```
override func viewDidLoad() {
        super.viewDidLoad()
        createButton()
    }
```

**You have now created a button. Here is a picture of the alert that should pop up when the button is clicked:**
![] (http://webindream.com/wp-content/uploads/2015/02/iOS-Simulator-Screen-Shot-Feb-18-2015-3.20.49-PM.png) 

## You have successfully added a button to you application! Nice job!


# Try it yourself!
Try exploring the <a href="http://getbootstrap.com/css/" target="_blank">Bootstrap component library</a> and see what else you can add. This component library contains many other elements that you can easily tie together to create your web app. We've included some example exercises below with answers in the file advanced.txt that comes with the app.


###Change the button text
You'll just need to change the text in the parameter for the "setTitle" member function of the button that you have created.
[This stackoverflow post](http://stackoverflow.com/questions/26326296/changing-text-of-uibutton-programatically-swift) can help you if you are stuck.  
![](http://i.imgur.com/fJbdWwZ.png)  
Once you have changed the text, you can verify your code with our sample solution:  


###Change the button color
For this you'll need to look through the button class member variables and find the "backgroundColor" member variable. You will then need to use the appropriate UIColor class member function for the specific color you use and call it, which will then return a color that you will set backgroundColor equal to. [This stackoverflow post](http://stackoverflow.com/questions/24427284/change-button-background-color-using-swift-language) can help you if you are stuck.

![](http://i.imgur.com/FYqCeHs.png)


###A selector that changes the styling
This requires two pieces: radio buttons and the style changing. The radio buttons are a [basic HTML input element](http://www.w3schools.com/html/html_form_input_types.asp). We will use angular bindings to code the logic behind changing the style. The [ng-class directive](https://docs.angularjs.org/api/ng/directive/ngClass) will be useful for the second part. The styles used here are classes built into bootstrap. To get toggling working properly, [this stackoverflow answer](http://stackoverflow.com/questions/21945317/how-to-add-checked-class-to-a-radio-button-in-angularjs) should help you get  started.

**Normal**
![](http://i.imgur.com/9rxspV0.png)

**Error**
![](http://i.imgur.com/O1YQGRb.png)

Go to step 6 in the [setup guide](https://github.com/umich-software-prototyping-clinic/ios-app/wiki)