# FIRST Team 2539 Code Cheatsheet

## Compiling Code
1. Enter the code directory  
`$ cd ~/code/build`
2. Generate the Makefile  
`$ frcmake ../command-based`
3. Compile the program  
`$ make`
4. Send the program to the robot  
Connect to the robot's network  
`$ make deploy`

## Parts of a Command
**Constructor** - Runs when the program is first started, and never again. This is where you can set features of the command, such a storing a speed or setting, or declaring which subsystems this command controls.  
**Initialize** - Runs when the command is first triggered.  
**Execute** - Run repeatedly while the command is active.  
**IsFinished** - Run repeatedly while the command is active. When this function returns `true`, the command is over.  
**Interrupted** - Called only if the function is stopped for a reason other than IsFinished returning `true`. If you override this method, make sure you call the parent's Interrupted method to ensure the command ends cleanly.  
**End** - Called right before the command stops running.

## Types of Commands
We have created a few base Commands that can be overridden if certain functionality is desired. If you don't need any special functionality, your Command should override `DefaultCommand`.

**CommandGroup** - Instead of the normal methods, Commands are added using AddSequential or AddParallel. They are executed in order, and the CommandGroup ends when the last Command stops.  
**TimedCommand** - Instead of ending on a condition, this command runs for a set span of time. Times should be passed to the constructor using the chrono literals style (5s, 1500ms), and the `IsFinished` method will return `true` at the end of that time.  
**InstantCommand** - This command only runs the Initialize method when activated, and immediately ends. Override that method and the action in it will happen.  
**ConditionalCommand** - This command triggers another command. Instead of running the normal methods, you must implement the `shouldRun` method. If it returns `true`, the Command stored in m_command (which you should set in the constructor) will run. If not, nothing happens. Note that these commands cannot be used in CommandGroups.  
**SensorCommand** - Implements a PID loop. You must implement `ReturnPIDInput` that returns a sensor value and `UsePIDOutput` that sends an output value to a motor.  
**StepCommand** - Given a list of Commands, this command will run them in order, stopping after each Command. It is designed to be assigned to a button, and does not work inside CommandGroups.

## Controller Buttons
When a command is assigned to a controller button using ADD_BUTTON, it can trigger a command in different ways:

1. **WhenPressed** - The command starts when the button is pushed down. When the button is released does not matter, and the command only ends if it reaches its natural end or is interrupted by another Command.
2. **WhileHeld** - The command starts when the button is pushed down and is cancelled when the button is released.
3. **WhenReleased** - Like WhenPressed, but in reverse.
4. **CancelWhenPressed** - This action can be used to stop the previously assigned Command, if passed `lastCommand` as the Command
5. **ToggleWhenPressed** - The first time this button is pushed down, the Command is started. The next time the button is pushed down, the Command is stopped. ADD_TOGGLE_BUTTON uses this action.
