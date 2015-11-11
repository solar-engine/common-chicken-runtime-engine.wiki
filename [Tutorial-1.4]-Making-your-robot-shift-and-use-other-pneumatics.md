# WARNING: THIS DOCUMENTATION IS FOR CCRE v2, NOT CCRE v3!

See the readme on the [main page](https://github.com/flamingchickens1540/Common-Chicken-Runtime-Engine/) for the correct documentation.

# Making your robot shift and use other pneumatics

[Back to the previous tutorial]([Tutorial 1.3] Making your robot drive)

## Solenoids and Boolean channels

On FRC robot, pneumatics are usually controlled by solenoids connected to the Pneumatics Control Module (PCM). Each solenoid can either be actuated or deactuated, but nothing besides those. While the robot is disabled or disconnected, all solenoids are in the deactuated position, also known as the default position. You cannot change this default position with software; you must physically swap the solenoid outputs.

In the CCRE, solenoids are controlled with `BooleanOutput`s. `BooleanOutput`s are similar to `FloatOutput`s: the only difference is that their `set()` method takes a boolean instead of a float. All kinds of float channels - Outputs, Inputs, InputPolls, and others that we have yet to cover - are also available for booleans.

Let's start by adding a solenoid to our program to control a pneumatic shifter:

    BooleanOutput shifter = Igneous.makeSolenoid(1);

Shifters are used if you have a shifting transmission on your robot to switch between low gear and high gear. If you don't have a shifting transmission on your robot, feel free to control an actuator instead for the purposes of this tutorial.

Now, let's try actuating it:

    shifter.set(true);

Run the program in the emulator and notice how Solenoid 1 says `ACTUATED` (in green). Try it again with `false` instead of `true` and notice how Solenoid 1 is now red. Once you are done, remove this line of code.

This is, however, not particularly interesting. We want to shift using a Joystick, right?

## Events and Buttons

Besides axes, Joysticks attached to the Driver Station tend to have buttons as well. The Driver Station supports up to 12 buttons, appropriately numbered 1 through 12.

There are two ways that we can look at these buttons - as a BooleanInputPoll representing whether or not the button is currently depressed, or as an EventInput that tells us when the button becomes pressed.

Besides the Float and Boolean versions, we also have `EventOutput`s and `EventInput`s. These are, however, slightly different. Instead of having a value, an EventOutput can be "fired" or "produced". (Or "triggered", or a number of other verbs which also all mean the same thing.) So, you can have an EventOutput, that, when you call its `event()` method, would actuate a solenoid on your robot.

You can also have EventInputs. Unlike other Inputs, these have no `get()` method, but can be listened to using `send()`, just like the other two kinds of Inputs. For example:

    Igneous.joystick1.getButtonSource(1).send(new EventOutput() {
        public void event() {
            // Do something when the button is pressed
        }
    });

When the first button (usually a trigger button) is pressed, the `event()` method in the `EventOutput` will run.

This code may seem familiar - we did something similar to run a piece of code once per cycle:

    // This code is from the last tutorial. Don't add it again.
    Igneous.duringTele.send(new EventOutput() { // Driving code
        public void event() {
            leftDriveMotor.set(leftDriveStick.get());
            rightDriveMotor.set(rightDriveStick.get());
        }
    });

That's because `Igneous.joystick1.getButtonSource(1)` and `Igneous.duringTele` are similar - they are both `EventInput`s! You can write similar code using any `EventInput`.

## Actually shifting

Let's make shifting actually happen. Replace the last block of code with this:

    Igneous.joystick1.getButtonSource(1).send(new EventOutput() {
        public void event() {
            shifter.set(true);
        }
    });
    Igneous.joystick2.getButtonSource(1).send(new EventOutput() {
        public void event() {
            shifter.set(false);
        }
    });

This code should make sense at this point - pressing the trigger on Joystick 1 (the left drive joystick) should shift the robot to one gear, and pressing the trigger on the other Joystick should shift it to the other gear.

Run this code in the emulator, and try shifting by pressing `Button 1` under each of the Joysticks. You should see `Solenoid 1` changing actuation state!

## Compressors

If you are using a newfangled Pneumatics Control Module, your compressor might be wired directly into it - and so it might run when you enable the robot without you having to do anything. However, this is not guaranteed. Add the following snippet to your code:

    Igneous.usePCMCompressor();

This will tell the PCM to run when the robot is enabled.

If you open up the emulator, you'll see that it says that `Closed-loop control` is `ACTUATED`. This means that the PCM will take care of making sure that your pneumatics system doesn't explode, assuming that the pressure switch was plugged in properly. You can't bypass the pressure switch - if the PCM sees that the pressure tank is full, then it will refuse to run. You can, however, force the PCM to not run when you don't want it to:

    BooleanOutput compressor = Igneous.usePCMCompressor();
    // ... later in the code ...
    compressor.set(false); // disable closed-loop control; stop the compressor.
    // ... later in the code ...
    compressor.set(true); // enable closed-loop control; compressor runs as needed

This works because `Igneous.usePCMCompressor()` returns a `BooleanOutput` that controls closed-loop control. (So you can use anything that works with a `BooleanOutput` to control your compressor.)

> If you have your compressor wired to a relay instead of the PCM, you'll want need like this:
> 
>     Igneous.useCompressor(0, 0);
> 
> The first argument is the pressure switch channel. This is the port in the Digital I/O (DIO) section of the roboRIO that you have attached the pressure switch to. This is important to get right! If you don't get it right, your robot may overpressurize and either trigger the release valve or possibly explode! The first time you use your compressor, you will want to watch the pressure gauge to make sure that the high-pressure side doesn't exceed 120 PSI.
> 
> The second argument is the compressor relay channel. This is the port in the Relay section of the roboRIO that the compressor's relay is connected to.
> Go ahead and try it in the emulator! Notice how the compressor box now says "DISABLED" instead of "NOT CONTROLLED". Enable the robot, and you'll see the compressor saying "ENABLED"! Click on the button for Digital I/O port 1 a few times and see the compressor turn off when the pressure switch tells it to.

## Mixing up your channels

Remember our code for running the actuators? It's a bit long, isn't it. Wouldn't it be much nicer if the code could be shorter? Let's do that.

Some of the important subsystems of the CCRE are the Mixing modules: Mixing, BooleanMixing, EventMixing, FloatMixing. Each of these contains common methods for remixing associated kinds of channels.

For example, if you wanted to invert your solenoid, you could say:

    BooleanOutput shifterInverted = BooleanMixing.invert(Igneous.makeSolenoid(1));

Instead of:

    BooleanOutput shifter = Igneous.makeSolenoid(1);

With this, writing `true` to the inverted shifter would be the same as writing `false` to the normal shifter. Not only does this work on solenoids, but in fact ANY `BooleanInput`, `BooleanOutput`, or `BooleanInputPoll`! That's the power of polymorphism as the CCRE employs it.

In our case, we'll be using `BooleanMixing.getSetEvent()`. Try replacing your shifting code with the following:

    Igneous.joystick1.getButtonSource(1).send(BooleanMixing.getSetEvent(shifter, true));
    Igneous.joystick2.getButtonSource(1).send(BooleanMixing.getSetEvent(shifter, false));

Try the code again in the emulator and notice how it functions identically. Much shorter, yes? But that's not where we stop. Let's try `BooleanMixing.setWhen()` instead:

    BooleanMixing.setWhen(Igneous.joystick1.getButtonSource(1), shifter, true);
    BooleanMixing.setWhen(Igneous.joystick2.getButtonSource(1), shifter, false);

This is even shorter, isn't it? Much nicer.

This is the general idea of the Mixing modules - they implement common behavior so that you don't have to. All Mixing methods are also independent from what, exactly, the controlled actuators are, because they just accept and provide abstract channels.

## Keeping Status

Let's imagine that we now want to have a button that toggles the shifting.

Think about this for a moment. Is there any way with what we've learned so far that we could do this?

We could add a boolean variable to the outer class, and have an if-statement in a custom EventOutput... but that's not very clean.

Turns out - we have a solution! Meet the `BooleanStatus`! Let's replace our previous definition of shifter with the following:

    BooleanStatus shifter = new BooleanStatus();
    shifter.send(Igneous.makeSolenoid(1));

A Status object (`BooleanStatus`, `FloatStatus`, `EventStatus`) is an object that is both an Output and an Input. When you `set()` the output side, the input side will then receive that over `get()`, and anyone listening with `send()` will be notified that the value has changed.

So, here, shifter in fact stores a current value, we use `send()` to attach it to the solenoid such that the solenoid is always set to the current value of the shifter `BooleanStatus`.

Now, this lets us make our previous code even simpler:

    shifter.setTrueWhen(Igneous.joystick1.getButtonSource(1));
    shifter.setFalseWhen(Igneous.joystick2.getButtonSource(1));

And, of course, it lets us toggle our shifting:

    shifter.toggleWhen(Igneous.joystick1.getButtonSource(2));

Try it out on the emulator!

Before we finish with `BooleanStatus`es, one more thing. We can replace these two lines:

    // The previous code
    BooleanStatus shifter = new BooleanStatus();
    shifter.send(Igneous.makeSolenoid(1));

With this new code:

    BooleanStatus shifter = new BooleanStatus(Igneous.makeSolenoid(1));

It's exactly the same in terms of functionality, but it's one line shorter.

## Our code so far:

    package team1540;
    
    import ccre.channel.BooleanStatus;
    import ccre.channel.FloatInputPoll;
    import ccre.channel.FloatOutput;
    import ccre.ctrl.DriverImpls;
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
            DriverImpls.createSynchTankDriver(Igneous.duringTele, leftDriveStick, rightDriveStick, leftDriveMotor, rightDriveMotor);
    
            BooleanStatus shifter = new BooleanStatus(Igneous.makeSolenoid(1));
            shifter.setTrueWhen(Igneous.joystick1.getButtonSource(1));
            shifter.setFalseWhen(Igneous.joystick2.getButtonSource(1));
            shifter.toggleWhen(Igneous.joystick1.getButtonSource(2));
            
            Igneous.usePCMCompressor();
        }
    }

Next: [Organizing your code]([Tutorial 1.5] Organizing your code)