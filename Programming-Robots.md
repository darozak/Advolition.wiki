Players program their robots by creating JavaScript classes that tell the robots how to respond to their environments.  Every program must have a class definition that extends the Program class, a run function that accepts three variables from the main program (myID, myData, and myAction), and an object declaration that establishes and unnamed instance of the class.

At a minimum, your JavaScript code must have the following elements structure to work in the game:
```
Add code example here.
```

[[myData]] is an object that contains the most current information about your robot and its environment. __myID__ is simply an integer value that can be used to access information about your robot in myData. [[myAction]] is a small object that is used to pass actions back to the game engine.

A robot can only perform one action at a time.  Different actions take different amounts of time to complete.  Whenever an action is complete, the game engine will execute the robot's run function and pass it the most current information about its environment via the myData object.

Therefore, the player must design a run function to analyze the robot's current situation and request a new action from the game engine.