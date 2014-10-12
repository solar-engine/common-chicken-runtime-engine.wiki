# Your first Igneous project

[Back to the previous tutorial](Setting up the CCRE)

## Creating your new project

Right-click on "SampleIgneousRobot" project and select "Copy" and then "Paste".

Enter "My First Robot" under "Project Name" and select "OK".

Go to the Project menu and press Build All.

## Creating your main robot class

Right-click on the "src" under "My First Robot" and select New->Class...

Type in "MyFirstRobot" for the "Name", and "teamNNNN" under the "Package" field, where NNNN is your team number. (For example, we entered "team1540".)

Press "Finish".

Replace the code in the file with the following code:

    package team1540;
    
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

## Running your new program in the emulator

Double-click on "main.properties".
Replace the first two lines with:

    igneous.main=teamNNNN.MyFirstRobot
    remoteaddress-2014=10.NN.NN.2

(Where NNNN is your team number.)

You will only need to change those lines again if you change your main robot class or your team number.

# THIS SECTION HERE IS STILL BEING UPDATED.

Now, right-click on "build.xml" in the "My First Robot" project and press 

At the left of the window that should pop up after a short while, it should say "Hello, World!" using the "DSLCD" section! If it does, it means that your first program worked!

## Running your new program on the robot

Follow the instructions under the previous section to set the `igneous.main` property.

Right-click on "My First Robot" (the project, not the java file) and select "Run".

The standard download process will start - the code will be compiled and deployed to the robot, and then the robot will reboot. Once the robot comes back online, your driver station should say "Hello, World!" in the grey box on the main tab. If so, your first program worked!

(Note: This tutorial does not include information on how to image your robot and set up the driver station.)

Next: [Making your robot drive](Making your robot drive)!
