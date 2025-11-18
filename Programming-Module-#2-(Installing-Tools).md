1. If you don’t have VS Code installed, install it. https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/wpilib-setup.html 
2. Start to set it up – Do CTRL+SHIFT+P and select “Create a New Project” in the menu.
     a. Select a project type ;; TemplateSelect language ;; Java
     b. Robot type ;; XRP - Timed Robot
     c. For the folder, select Desktop
     d. Name the project whatever you want !!
     e. Input “8051” for the Team Number5
3. If it asks, click “Yes, I trust the authors
4. Find the code !!
     a. Go to “src” 
     b. Click “java”
     c. Click “robot.java”
5. Find “ private final SendableChooser<String> m_chooser = new SendableChooser<>(); ” around line 20-24
     a. Make a new line directly after it to be able to use a controller , “ XboxController variable = new XboxController(0); “ ‘variable’ being anything you want to name the XboxController to be able to use it within your code! We recommend making it specific like “Controller”

