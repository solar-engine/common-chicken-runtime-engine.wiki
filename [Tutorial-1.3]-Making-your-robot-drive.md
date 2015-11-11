# WARNING: THIS DOCUMENTATION IS FOR CCRE v2, NOT CCRE v3!

See the readme on the [main page](https://github.com/flamingchickens1540/Common-Chicken-Runtime-Engine/) for the correct documentation.

# Making your robot drive

[Back to the previous tutorial]([Tutorial 1.2] Your first Igneous project)

## Motors and FloatOutputs

On FRC robots, the wide variety of possible motors are usually controlled by a Speed Controller - a Victor, Jaguar, Talon, or Talon SRX. Victors and Talons can only be used with a PWM (power-width modulation) connection, and Talon SRXes and Jaguars can be used with PWM or CAN (control area network.)

The CCRE provides access to devices such as motors and servos that can be set to one of a range of values: a motor can be set anywhere between full forward and full reverse, and a servo can be set to any supported angle. Everything that can be set to a numerical value is called a `FloatOutput`.

Let's start by adding two drive motors to our MyFirstRobot project. Add the following lines to the `setupRobot()` method:

    FloatOutput leftDriveMotor = Igneous.makeTalonMotor(0, Igneous.MOTOR_FORWARD, 0.1f);
    FloatOutput rightDriveMotor = Igneous.makeTalonMotor(1, Igneous.MOTOR_FORWARD, 0.1f);

You will notice that `FloatOutput` is underlined in red, meaning that your program can't find the FloatOutput class. You will need to import it - click on the lightbulb at the left of the line, and select `Import 'FloatOutput' (ccre.channel)`. This will add the following line to the imports section:

    import ccre.channel.FloatOutput;

In the future when this happens, these tutorials will assume that you will import necessary classes without it being specifically noted.

At this point, you have access to two speed controllers: one Talon on PWM port 0, and another Talon on PWM port 1. If you are trying to use the CCRE on a real robot, replace 1 and 2 with the port numbers for these motors on your real robot, and replace Talon with the kind of speed controller that you are using if you aren't using Talons.

If you want to use CAN, hold off on that until later. CAN devices are more complicated to use.

## Running the motors

Add the following lines to your `setupRobot()` method, and run it in the **emulator**. Do not run this code on a real robot!

    leftDriveMotor.set(1.0f);
    rightDriveMotor.set(1.0f);

Enable the robot by clicking where the emulator says `DISABLED`. You will notice that the first two motors in the Motors section of the emulator are all the way to the right! If you were on a real robot, it would be driving its motors at full speed right now - very dangerous!

All motors can be set to a number between -1 and 1 (inclusive), where 0 means no motion and -1 and 1 are the highest speeds in opposite directions. Any number above 1 is interpreted the same as 1, and any number below -1 is interpreted the same as -1.

You may be asking why this snippet says `1.0f` instead of `1.0`. In Java, there are two primary types of real numbers: floats and doubles. The CCRE uses floats for everything, and Java mandates that you cannot specify a float in an expression containing a decimal without appending an `f` to distinguish it from a double.

**Remove these two lines before you continue.**

## IJoysticks and FloatInputs

Now we need to look at Joysticks attached to the Driver Station in order to make the robot move.

By default, there are four ports to attach Joysticks on the Driver Station, and you can change the virtual port of an attached Joystick with the Driver Station's **setup** tab.

Just like FloatOutputs, the CCRE has an name for anything that you can read a numerical value from: the `FloatInput`.

There are two kinds of FloatInputs: `FloatInput` and `FloatInputPoll`. With either kind, you can ask the input what the current value is. If you want to know when an `FloatInputPoll` changes, you have to ask it repeatedly and check if the value has changed, whereas a `FloatInput` will tell you whenever it changes.

Imagine that you are waiting for a mentor to finish talking with someone. You could, every thirty seconds or so, run into the other room and check if they're done. That would be a bad use of your time. Or, you could ask them to tell you when they finish talking. That would be much more efficient. However, the mentor would have to keep track of the fact that you want to know when they're done, and they might not want to have to remember this, so it might be more prudent to just check occasionally if you're not in a hurry. This is the same as the difference between a `FloatInputPoll` and a `FloatInput`: a `FloatInput` can tell you when it changes, but it's not always possible to have a `FloatInput` instead of a `FloatInputPoll`.

Let's obtain `FloatInputPoll`s for the Y-axes of two Joysticks (yes, this still goes in `setupRobot()`):

    FloatInputPoll leftDriveStick = Igneous.joystick1.getYChannel();
    FloatInputPoll rightDriveStick = Igneous.joystick2.getYChannel();

`Igneous.joystick1` through `Igneous.joystick4` are the joysticks attached to the Driver Station. You can access X and Y axes, various buttons, and arbitrarily-numbered axes using any of these.

At this point, we Joysticks and motors that we want to use together, but we haven't attached them together yet.

## Running your motors.

If you've written robot code before, you might be tempted to think the following code would work:

    leftDriveMotor.set(leftDriveStick.get());
    rightDriveMotor.set(rightDriveStick.get());

However, it won't. In the CCRE, the `setupRobot()` method is called precisely once every time the robot boots up. This means that your Joystick values will be written to the motors exactly once.

So, let's make this section of code run once per cycle. Instead of those two lines, write the following:

    Igneous.duringTele.send(new EventOutput() { // Driving code
        public void event() {
            leftDriveMotor.set(leftDriveStick.get());
            rightDriveMotor.set(rightDriveStick.get());
        }
    });

This means that each cycle during Teleoperated mode, our two lines of code will now run. (If you don't understand what I'm doing with creating a new EventOutput with `event()` implemented, [learn about anonymous classes now](http://docs.oracle.com/javase/tutorial/java/javaOO/anonymousclasses.html).)

Now run the program in the emulator, enable the virtual robot, and try changing the virtual Joystick axes - click and drag in the boxes next to where the emulator says `Axis 2`. Notice how they now control the motors. Congratulations! If you were to download this to a real robot, you would (almost) be able to drive it around!

You can also attach two physical Joysticks if you want to use real Joysticks instead of virtual  ones. Hold down any button on the Joystick that you want and click on where the emulator says `[UNATTACHED]` while continuing to hold it down.

## Your code at this point

Your code should look something like the following at this point:

    package team1540;
    
    import ccre.channel.EventOutput;
    import ccre.channel.FloatInputPoll;
    import ccre.channel.FloatOutput;
    import ccre.igneous.Igneous;
    import ccre.igneous.IgneousApplication;
    import ccre.log.Logger;
    
    /**
     * This is the core class of a CCRE project. The CCRE launching system will make
     * sure that this class is loaded, and will have set up everything else before
     * loading it. Make sure that main.properties is updated with the correct class
     * name for this to work properly.
     */
    public class MyFirstRobot implements IgneousApplication {
    
        public void setupRobot() {
            // Robot setup code goes here.
        	Logger.info("Hello, World!");
            FloatOutput leftDriveMotor = Igneous.makeTalonMotor(0, Igneous.MOTOR_FORWARD, 0.1f);
            FloatOutput rightDriveMotor = Igneous.makeTalonMotor(1, Igneous.MOTOR_FORWARD, 0.1f);
            FloatInputPoll leftDriveStick = Igneous.joystick1.getYChannel();
            FloatInputPoll rightDriveStick = Igneous.joystick2.getYChannel();
            Igneous.duringTele.send(new EventOutput() { // Driving code
                public void event() {
                    leftDriveMotor.set(leftDriveStick.get());
                    rightDriveMotor.set(rightDriveStick.get());
                }
            });
        }
    }

## DriverImpls is your friend

You might be thinking

> That's a lot to just make the robot drive! Can't the CCRE make it easier for me?

Well, it can! It turns out that Tank Drive (the kind of driving we just wrote, where one Joystick controls each motor) is very common, and is correspondingly done more easily!

Replace your six lines of the driving code with the following:

    DriverImpls.createSynchTankDriver(Igneous.duringTele, leftDriveStick, rightDriveStick, leftDriveMotor, rightDriveMotor);

This code does exactly the same thing, but is already written for you.

Try this code out on the emulator. Specifically, try moving the axes back and forth very quickly. Notice how the motor takes some time to change speeds. (This also happened in the version that didn't use `DriverImpls`, but you might not have noticed it.)

This is an option that we set when we said `Igneous.makeTalonMotor(1, Igneous.MOTOR_FORWARD, 0.1f)`. The 0.1f at the end means "only accelerate by up to a change of 0.1 in every 10 milliseconds." This functionality, known as ramping code, is important because if you jerk the robot around too hard, it can damage the drive train and other parts of the robot - even if you don't run into the wall.

However, you might not like the rate of this ramping. If you need it to accelerate faster, increase the 0.1 to a larger number. If you need it to accelerate slower, decrease it. (But don't make it negative.) If you want no ramping at all - perhaps this is an actuator motor and it needs to be more responsive - simply change it to `Igneous.NO_RAMPING`.

You may want to try out different ramping rates with your real robot to get a feel for what values work best for that robot.

## Reversed motors

If you tried to run this on a real robot - you might notice something strange. When you push both Joysticks forward, the robot might spin in circles! (If this doesn't happen, then lucky you. Probably someone building the robot or wiring it knew about this issue and fixed it for you.)

This is not because of the CCRE - it's due to something physically on the robot. Both of the drive motors will go in the same direction, yes, but since they are pointing in opposite directions, one motor going forward will push the robot in the opposite direction than if the other motor goes forward!

Luckily, this can be solved very easily! When we created the motors, we set them to `Igneous.MOTOR_FORWARD`. If you set *one* of the motors to `Igneous.MOTOR_REVERSE`, the direction of that motor will be flipped...

and the robot will drive properly forward and backward!

Next: [Making your robot shift and use other pneumatics]([Tutorial 1.4] Making your robot shift and use other pneumatics)