If you don’t have VS Code installed, install it. https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/wpilib-setup.html 

* Start to set it up – Do CTRL+SHIFT+P and select “Create a New Project” in the menu.
* Select a project type ;; Template
* Select language ;; Java
* Robot type ;; XRP - Timed Robot
* For the folder, select Desktop
* Name the project whatever you want !!
* Input “8051” for the Team Number5
* If it asks, click “Yes, I trust the authors
* Find the code !!
* Go to “src” 
* Click “java”
* Click “robot.java”
* Find “ private final SendableChooser<String> m_chooser = new SendableChooser<>(); ” around line 20-24
Make a new line directly after it to be able to use a controller , “ XboxController variable = new XboxController(0); “
‘variable’ being anything you want to name the XboxController to be able to use it within your code! We recommend making it specific like “Controller”
Try to use the autofill as often as you can :D
