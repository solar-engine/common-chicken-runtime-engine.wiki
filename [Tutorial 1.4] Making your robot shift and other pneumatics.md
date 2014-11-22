# Making your robot shift and other pneumatics

[Back to the previous tutorial]([Tutorial 1.3] Making your robot drive)

## Solenoids and Boolean channels

On FRC robot, pneumatics are usually controlled by solenoids connected to the solenoid breakout module on the cRIO. Each solenoid can either be activated or deactivated, but nothing besides those. While the robot is disabled or disconnected, all solenoids are in the deactivated position, also known as the default position.

In the CCRE, solenoids are controlled with `BooleanOutput`s. `BooleanOutput`s are similar to `FloatOutput`s: the only difference is that their `set()` method takes a boolean instead of a float. All kinds of float channels - Outputs, Inputs, InputPolls, and others that we have yet to cover - are also available for booleans.

Let's start by adding a solenoid to our program to control a pneumatic shifter:

    BooleanOutput shifter = Igneous.makeSolenoid(1);

Shifters are used if you have a shifting transmission on your robot to switch between low gear and high gear. If you don't have a shifting transmission on your robot, feel free to control an actuator instead for the purposes of this tutorial.

Now, let's try actuating it:

    shifter.set(true);

Run the program in the emulator and notice how Solenoid 1 is green. Try it again with `false` instead of `true` and notice how Solenoid 1 is now red. Once you are done, remove this line of code.

This is, however, not particularly interesting. We want to shift using a Joystick, right?

## Events and Buttons

Besides axes, Joysticks attached to the Driver Station tend to have buttons as well. The Driver Station supports up to 12 buttons, correspondingly numbered 1 through 12.

There are two ways that we can look at these buttons - as a BooleanInputPoll representing whether or not the button is pressed, or as an EventInput that tells us when the button is pressed.

Besides Floats and Booleans, we also have EventOutputs and EventInputs. These are, however, slightly different. Instead of having a value, an EventOutput can be "fired" or "produced". (or "triggered", or a number of other verbs.) So, you can have an EventOutput, that, when you call its `event()` method, would actuate a solenoid on your robot.

You can also have EventInputs. Unlike other Inputs, this has no `get()` method, but can still be listened to using `send()`, just like the other two kinds of Inputs. For example:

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

This code should make sense to you at this point - pressing the trigger on Joystick 1 (the left drive joystick) should shift the robot to one gear, and pressing the trigger on the other Joystick should shift it to the other gear.

Run this code in the emulator, and try shifting by pressing the buttons labelled `1` under the first two Joysticks!

## Compressors

If you tried to download the last snippet of code to your robot, you'd notice that nothing actually happened when you pressed the buttons. Why? Because the pneumatics system on your robot has no pressure! We need to run the robot's compressor to give it more pressure.

Luckily, the CCRE makes this very easy. Simply add the following line to the end of your program:

    Igneous.useCompressor(1, 1);

The first argument is the pressure switch channel. This is the port in the Digital I/O section of the Digital Sidecar that you have attached the pressure switch to. This is important to get right! If you don't get it right, your robot may overpressurize and either trigger the release valve or possibly explode! The first time you use your compressor, you will want to watch the pressure gauge to make sure that the high-pressure side doesn't exceed 120 PSI.

The second argument is the compressor relay channel. This is the port in the Relay section of the Digital Sidecar that the compressor's Spike is connected to.

Go ahead and try it in the emulator! Notice how the compressor box now says "DISABLED" instead of "NOT CONTROLLED". Enable the robot, and you'll see the compressor saying "ENABLED"! Click on the button for Digital I/O port 1 a few times and see the compressor turn off when the pressure switch tells it to.

If you're using a roboRIO, you'll instead want:

    Igneous.usePCMCompressor();

Note that this will not work on the cRIO or in the Emulator (because it emulates the cRIO), and will throw an error that is likely to prevent your code from working. If you want to create it safely, simply use:

    if (Igneous.isRoboRIO()) {
        Igneous.usePCMCompressor();
    }

## Mixing up your channels

Remember our code for running the actuators? It's a bit long, isn't it. Wouldn't it be much nicer if the code could be shorter? Let's do that.

Some of the important subsystems of the CCRE are the Mixing modules: Mixing, BooleanMixing, EventMixing, FloatMixing. Each of these contains common methods for remixing associated kinds of channels.

For example, if you wanted to invert your solenoid, you could say:

    // Don't actually put in this code.
    final BooleanOutput shifterInverted = BooleanMixing.invert(Igneous.makeSolenoid(1));

Instead of:

    // Don't actually put in this code either.
    final BooleanOutput shifter = Igneous.makeSolenoid(1);

With this, writing `true` to the inverted shifter would be the same as writing `false` to the normal shifter. Not only does this work on solenoids, but in fact ANY `BooleanInput`, `BooleanOutput`, or `BooleanInputPoll`! That's the power of polymorphism.

In our case, we'll be using `BooleanMixing.getSetEvent()`. Try replacing your shifting code with the following:

    Igneous.joystick1.getButtonSource(1).send(BooleanMixing.getSetEvent(shifter, true));
    Igneous.joystick2.getButtonSource(1).send(BooleanMixing.getSetEvent(shifter, false));

Try the code again in the emulator and notice how it functions identically. Much shorter, yes? But that's not where we stop. Let's try `BooleanMixing.setWhen()` instead:

    BooleanMixing.setWhen(Igneous.joystick1.getButtonSource(1), shifter, true);
    BooleanMixing.setWhen(Igneous.joystick2.getButtonSource(1), shifter, false);

This is shorter, isn't it? Much nicer.

This is the general idea of the Mixing modules - they implement common behavior so that you don't have to. All Mixing methods are also independent from what, exactly, the controlled actuators are, because they just accept and provide abstract channels.

## Keeping Status

Let's imagine that we now want to have a button that toggles the shifting.

Think about this for a moment. Is there any way with what we've learned so far that we could do this?

We could add a boolean variable to the outer class, and have an if-statement in a custom EventOutput... but that's not very clean.

Turns out - we have a solution! Meet the `BooleanStatus`! Let's replace our previous definition of shifter with the following:

    BooleanStatus shifter = new BooleanStatus();
    shifter.send(Igneous.makeSolenoid(1));

A Status object (`BooleanStatus`, `FloatStatus`, `EventStatus`) should be understood as an object that is both an Output and an Input.

So here, shifter in fact stores a current value, and attaches it to the solenoid such that the solenoid is always set to the current value of the shifter `BooleanStatus`.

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

    public class MyFirstRobot implements IgneousApplication {

        public void setupRobot() {
            // Robot setup code goes here.
            Igneous.sendDSUpdate("Hello, World!", 1);
            final FloatOutput leftDriveMotor = Igneous.makeTalonMotor(1, Igneous.MOTOR_FORWARD, 0.1f);
            final FloatOutput rightDriveMotor = Igneous.makeTalonMotor(2, Igneous.MOTOR_REVERSE, 0.1f);
            final FloatInputPoll leftDriveStick = Igneous.joystick1.getYChannel();
            final FloatInputPoll rightDriveStick = Igneous.joystick2.getYChannel();
            Igneous.makeDSFloatReadout("Left Joystick: ", 2, leftDriveStick, Igneous.duringTele);
            Igneous.makeDSFloatReadout("Right Joystick: ", 3, rightDriveStick, Igneous.duringTele);
            DriverImpls.createSynchTankDriver(Igneous.duringTele, leftDriveStick, rightDriveStick, leftDriveMotor, rightDriveMotor);

            BooleanStatus shifter = new BooleanStatus(Igneous.makeSolenoid(1));
            shifter.setTrueWhen(Igneous.joystick1.getButtonSource(1));
            shifter.setFalseWhen(Igneous.joystick2.getButtonSource(1));
            shifter.toggleWhen(Igneous.joystick1.getButtonSource(2));

            Igneous.useCompressor(1, 1);
        }
    }

Next: [Organizing your code]([Tutorial 1.5] Organizing your code)