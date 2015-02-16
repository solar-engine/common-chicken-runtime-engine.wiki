# Your first Igneous project

[Back to the previous tutorial]([Tutorial 1.1] Setting up the CCRE)

## Creating your new project

Right-click on "TemplateIgneousRobot" project and select "Copy" and then right-click on the background of project pane and select "Paste".

Enter "My First Robot" under "Project Name" and select "OK".

Go to the Project menu and press Build All.

## Creating your main robot class

Right-click on `teamNNNN` under `src` in "My First Robot" and select Refactor->Rename...

Replace the `NNNN` with your team number, so for example `team1540`.

Now right-click on `RobotTemplate.java` within the `team????` package and select Refactor->Rename...

Replace `RobotTemplate` with `MyFirstRobot` in the New name field.

Press "Finish".

The file should look like this:

    package teamNNNN;
    
    import ccre.igneous.Igneous;
    import ccre.igneous.IgneousApplication;
    
    public class MyFirstRobot implements IgneousApplication {
    
        public void setupRobot() {
            // Robot setup code goes here.
        }
    }

This code is the basic outline of Igneous robot code.

Add the following test line to the `setupRobot()` method:

            Igneous.sendDSUpdate("Hello, World!", 1);

You now have a simple program that will display "Hello, World!" on the Driver Station LCD screen.

(If you are using a roboRIO instead of a cRIO, this won't work, as roboRIOs no longer support the DSLCD. Until this is properly addressed, use the cRIO emulator when testing this piece of code.)

## Configuring your new program

Double-click on "main.properties".
Replace the first two lines with:

    igneous.main=teamNNNN.MyFirstRobot
    remoteaddress-2014=10.NN.NN.2

(Where NNNN is your team number.)

You will only need to change those lines again if you change your main robot class or your team number.

## Running your new program in the emulator

The CCRE's emulator is one of its most important features: you can easily test your code without a real robot.

To launch your program in the cRIO emulator, simply go to Run -> External Tools -> My First Robot Emulate for cRIO. (This may show up as "Emulate2014" in pre-v2.2.0 versions of the CCRE.)

The External Tools menu can also be found in the toolbar for faster access.

Once you launch your program, it should build (this may take a while) and then the emulator's window will open. In the "DSLCD" section, you should see the text "Hello, World!" - meaning that your program worked!

## Running your new program on the robot

Follow the same instructions as for emulating, except instead of "My First Robot Emulate for cRIO", select "My First Robot Deploy for cRIO." (For the RoboRIO, choose "My First Robot Deploy for roboRIO" instead.)

(If you have a pre-v2.2.0 version of the CCRE, this may show up as "Emulate2014"/"Deploy2014" instead of "Emulate for cRIO"/"Deploy for cRIO" and "Deploy" instead of "Deploy for roboRIO".)

The download process will start - the code will be compiled and deployed to the robot, and then the robot will reboot. (You will have to be connected to the robot for this to work.) Once the robot comes back online, your driver station should say "Hello, World!" in the grey box on the main tab. If so, your first program worked!

If you're using the RoboRIO or the newer Driver Station, note that there is no DSLCD, so this specific example program will not work.

(Note: This tutorial does not include information on how to image your robot and set up the driver station.)

Next: [Making your robot drive]([Tutorial 1.3] Making your robot drive)
