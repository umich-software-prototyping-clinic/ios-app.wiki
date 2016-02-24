**Here is an example of how to add a button to the screen:**  

1. Find the "project navigator" in Xcode. We have attached a screenshot of what it looks like here:  

![] (http://www.weston-fl.com/blog/images/xcode4-select-sourcefile.jpg)  
2. Click on viewController.swift in the Project Navigator. This will bring up the file. In order to add a button, we will be adding code to this file.  
3. In the "ViewController" class, create a new function called "createButton()"  
4. This function will be defined as follows:  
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
4. Then add an action to the button by typing in the next line: button.addTarget(self,action: "printAction",forControlEvents: .TouchUpInside)  
5. Create a new function named "printAction" underneath this code and make it print some text to the screen  
6. Click the "play" button on the top left of Xcode and you should see this button in your application  
7. Every time you click this button, some text should print to the screen  
