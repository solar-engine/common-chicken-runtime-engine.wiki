# Making your robot drive

[Back to the previous tutorial]([Tutorial 1.2] Your first Igneous project)

## Motors and FloatOutputs

On FRC robots, the wide variety of possible motors are usually controlled by a Speed Controller - a Victor, Jaguar, or Talon, generally over a PWM cable. (Controlling Jaguars using CAN is also possible, but is not yet supported by the CCRE.)

In the CCRE, there are a wide variety of peripherals that you may want to control, including motors, servos, and other devices, where you will want to be able to set the actuator to any numerical value. These are abstracted as `FloatOutput`s.

Let's start by adding two drive motors to our MyFirstRobot project. Add the following lines to the `setupRobot()` method:

    FloatOutput leftDriveMotor = Igneous.makeTalonMotor(1, Igneous.MOTOR_FORWARD, 0.1f);
    FloatOutput rightDriveMotor = Igneous.makeTalonMotor(2, Igneous.MOTOR_FORWARD, 0.1f);

You will notice that `FloatOutput` is underlined in red, meaning that Java can't find the FloatOutput class. You will need to import it - click on the lightbulb at the left of the line, and select "Add import for ccre.channels.FloatOutput". This will add the following line to the imports section:

    import ccre.channel.FloatOutput;

In the future when this happens, these tutorials will assume that you will do this without prompting.

At this point, you have access to two speed controllers: a Talon on PWM port 1, and another Talon on PWM port 2. If you are trying to use the CCRE on a real robot, replace 1 and 2 with the port numbers for these motors on your real robot, and replace Talon with the kind of speed controller that you are using if you aren't using Talons.

## Running the motors

Add the following lines to your `setupRobot()` method, and run it in the EMULATOR. Do not run this code on a real robot!

    leftDriveMotor.set(1);
    rightDriveMotor.set(1);

You will notice that the first two motors in the Motors section of the emulator are all the way to the right! If you were on a real robot, it would be driving its motors at full speed right now if you enabled it.

All motors take a number from -1 to 1, where 0 means no motion and -1 and 1 are the extremes. Any number above 1 is interpreted the same as 1, and any number below -1 is interpreted the same as -1.

Remove these two lines before you continue.

## IJoysticks and FloatInputs

Now we need to look at Joysticks attached to the Driver Station in order to make the robot move.

By default, there are four ports to attach Joysticks on the Driver Station, and you can change the port of an attached Joystick with the Driver Station's SETUP tab.

Just like FloatOutputs, the CCRE has an abstraction for anything that you can read a numerical (float, hence the name) value from: the `FloatInput`.

There are two kinds of FloatInputs: `FloatInput` and `FloatInputPoll`. With either kind, you can ask the input what the current value is. If you want to know when an `FloatInputPoll` changes, you have to ask it repeatedly and check if the value has changed, whereas a `FloatInput` will tell other parts of the program when it changes.

Imagine that you are waiting for a mentor to finish talking with someone. You could, every thirty seconds or so, run into the other room and check if they're done. That would be very inefficient, as you can tell. Or, you could ask them to tell you when they finish talking. That would be much more efficient. However, then the mentor would have to keep track of this, and they might not want to, so it might be more prudent to just check occasionally. This is the difference between a `FloatInputPoll` and a `FloatInput`: a `FloatInput` can tell you when it changes, but it's not always possible to have a `FloatInput` instead of a `FloatInputPoll`.

Let's get `FloatInputPoll`s for the Y-axis of two Joysticks (yes, this still goes in `setupRobot()`):

    FloatInputPoll leftDriveStick = Igneous.joystick1.getYChannel();
    FloatInputPoll rightDriveStick = Igneous.joystick2.getYChannel();

Igneous.joystick1 through Igneous.joystick4 are the joysticks attached to the Driver Station. You can access X and Y axes, various buttons, and arbitrarily-numbered axes using any of these.

At this point, we have motors and Joysticks to control the motors with, but we haven't put them together yet.

## Examining your Joystick values

Before we actually run the motors, we should make sure we understand what kinds of numbers your joysticks give you. Add the following lines:

    Igneous.makeDSFloatReadout("Left Joystick: ", 2, leftDriveStick, Igneous.duringTele);
    Igneous.makeDSFloatReadout("Right Joystick: ", 3, rightDriveStick, Igneous.duringTele);

These lines will display the current numbers from the Joystick axes on the Driver Station LCD. (The same place that we printed "Hello, World!" to.)

Here, `"Left Joystick: "` is what to put on the line before the value from the Joystick. 2 and 3 are the lines on which to put these pieces of text. Putting `Igneous.duringTele` makes these be displayed while the robot is enabled in Teleoperated mode.

Run the program in the emulator. Notice that nothing shows up besides the "Hello, World!" message yet - this is because we set it to only be displayed during Teleoperated mode, and the robot is currently Disabled.

Press Enable, and notice that the lines now show up, and say 0.0 for both axes.

Drag the second axis under Joystick 1 around, and notice how it affects the value displayed next to "Left Joystick: ". Try the same for the second axis under Joystick 2. You should notice that the numbers vary from -1.0 to 1.0. This is how it will also work on the real robot, although it will move in smaller steps than 0.1.

## Putting them together.

Let's write the values from the Joysticks through to the motors:

    leftDriveMotor.set(leftDriveStick.get());
    rightDriveMotor.set(rightDriveStick.get());

Try running this in the emulator. Enable the robot, and try dragging the same axes as last time back and forth. Notice how *nothing happens*.

If you have used IterativeRobot before, this won't make sense. It's writing the values through, right?

Well, it is, but *only once*. In the CCRE, your main robot code runs once and sets up everything, instead of being run each cycle.

So, let's make this section of code run once per cycle. Replace these two lines with the following:

    Igneous.duringTele.send(new EventOutput() { // Driving code
        public void event() {
            leftDriveMotor.set(leftDriveStick.get());
            rightDriveMotor.set(rightDriveStick.get());
        }
    });

This means that each cycle during Teleoperated mode, our two lines of code will now run. (See [here](http://docs.oracle.com/javase/tutorial/java/javaOO/anonymousclasses.html) for more information on anonymous classes if you can't understand this section of code.)

You will also notice here that `leftDriveStick`, `leftDriveMotor`, `rightDriveStick`, and `rightDriveMotor` are underlined in red. The reason here is that these variables need to be marked as `final` (unmodifiable) to be accessible within our cycle code. Add `final` markers to these variables:

    final FloatOutput leftDriveMotor = Igneous.makeTalonMotor(1, Igneous.MOTOR_FORWARD, 0.1f);
    final FloatOutput rightDriveMotor = Igneous.makeTalonMotor(2, Igneous.MOTOR_FORWARD, 0.1f);
    final FloatInputPoll leftDriveStick = Igneous.joystick1.getYChannel();
    final FloatInputPoll rightDriveStick = Igneous.joystick2.getYChannel();

Now run the program in the emulator, enable the virtual robot, and try dragging the axes again! Notice how they now control the motors. Congratulations! If you were to download this to a real robot, you would be able to drive it around! (See the last section below before actually doing this, though.)

## Your code at this point

Your code should look something like the following at this point:

    package team1540;
    
    import ccre.channel.EventOutput;
    import ccre.channel.FloatInputPoll;
    import ccre.channel.FloatOutput;
    import ccre.igneous.Igneous;
    import ccre.igneous.IgneousApplication;
    
    public class MyFirstRobot implements IgneousApplication {
    
        public void setupRobot() {
            // Robot setup code goes here.
            Igneous.sendDSUpdate("Hello, World!", 1);
            final FloatOutput leftDriveMotor = Igneous.makeTalonMotor(1, Igneous.MOTOR_FORWARD, 0.1f);
            final FloatOutput rightDriveMotor = Igneous.makeTalonMotor(2, Igneous.MOTOR_FORWARD, 0.1f);
            final FloatInputPoll leftDriveStick = Igneous.joystick1.getYChannel();
            final FloatInputPoll rightDriveStick = Igneous.joystick2.getYChannel();
            Igneous.makeDSFloatReadout("Left Joystick: ", 2, leftDriveStick, Igneous.duringTele);
            Igneous.makeDSFloatReadout("Right Joystick: ", 3, rightDriveStick, Igneous.duringTele);
            Igneous.duringTele.send(new EventOutput() { // Driving code
                public void event() {
                    leftDriveMotor.set(leftDriveStick.get());
                    rightDriveMotor.set(rightDriveStick.get());
                }
            });
        }
    }

## DriverImpls is your friend

You might be thinking "That's a lot to just make the robot drive! Can't the CCRE make it easier for me?"

Well, it can! It turns out that Tank Drive (the kind of driving we just wrote, where one Joystick controls each motor) is very common, and is correspondingly done more easily!

Replace your six lines of the driving code with the following:

    DriverImpls.createSynchTankDriver(Igneous.duringTele, leftDriveStick, rightDriveStick, leftDriveMotor, rightDriveMotor);

This code does exactly the same thing, but is already written for you.

Try this code out on the emulator. Specifically, try moving the axes back and forth very quickly. Notice how the motor takes some time to change speeds.

This isn't part of DriverImpls, but rather an option that we set when we said `Igneous.makeTalonMotor(1, Igneous.MOTOR_FORWARD, 0.1f)`. The 0.1f at the end means "only accelerate by up to a speed of 0.1 in every 10 milliseconds." This functionality, known as ramping code, is important because if you jerk the robot around too hard, it can damage the drive train and other parts of the robot.

However, you might not like the rate of this ramping. If you need it to accelerate faster, increase the 0.1 to a larger number. If you need it to accelerate slower, decrease it. (Although, don't make it negative.) If you want no ramping at all - perhaps this is an actuator motor and it needs to be more responsive - simply change it to a very large positive number.

You may want to try out different ramping rates to get a feel for what values work best.

## Reversed motors

If you tried to run this on a real robot - you might notice something strange. When you push both Joysticks forward, the robot spins in circles! (If this doesn't happen, then lucky you. Probably someone building the robot or wiring it knew about this issue and fixed it for you.)

This is not because of the CCRE - it's due to something physically on the robot. Both of the drive motors will go in the same direction, yes, but since they are pointing in opposite directions, one motor going forward will push the robot in the opposite direction than if the other motor goes forward!

Luckily, this can be solved very easily! When we created the motors, we set them to `Igneous.MOTOR_FORWARD`. If you set *one* of the motors to `Igneous.MOTOR_REVERSE`, the direction will be flipped and the robot will drive properly forward and backward.

Next: [Making your robot shift and other pneumatics]([Tutorial 1.4] Making your robot shift and other pneumatics)