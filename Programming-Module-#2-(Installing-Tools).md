If you don’t have VS Code installed, install it. https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/wpilib-setup.html 

1. Start to set it up – Do CTRL+SHIFT+P and select “Create a New Project” in the menu.
2. Select a project type ;; TemplateSelect language ;; Java
3. Robot type ;; XRP - Timed Robot
4. For the folder, select Desktop
5. Name the project whatever you want !!
6. Input “8051” for the Team Number5
7. If it asks, click “Yes, I trust the authors
8. Find the code !!
9. Go to “src” 
10. Click “java”
11. Click “robot.java”
12. Find “ private final SendableChooser<String> m_chooser = new SendableChooser<>(); ” around line 20-24
Make a new line directly after it to be able to use a controller , “ XboxController variable = new XboxController(0); “
‘variable’ being anything you want to name the XboxController to be able to use it within your code! We recommend making it specific like “Controller”
Try to use the autofill as often as you can :D
