# Setting up the CCRE

[Back to the main page](Home)

## Human Requirements

We currently assume that you are somewhat familiar with Java and can follow instructions.

Please note that these instructions are designed for people who are mostly beginners - we used these tutorials for our new Software members, who usually have had a year of Python coding and about a month of Java coding. If you are an experienced coder, this may be a bit slow for you, but these should still have lots of useful contents.

## System Requirements

1. A Java SE (with JDK) 6, 7, or 8 installation. Java 8 is recommended, and 6 is not guaranteed to be supported.
2. A working [Eclipse](http://eclipse.org/) Luna installation. (Newer or older versions may work.)

## Download guide

Installation of the CCRE:

1. Launch Eclipse
2. If you wish to make a new Eclipse workspace to hold your CCRE programming, do so now.
3. Go to File -> Import..., then Git -> Projects from Git.
4. Select Clone URI
5. Enter `https://github.com/col6y/Common-Chicken-Runtime-Engine.git` into the URI field.
6. On the next page, "Branch Selection", select only master.
7. On the next page, "Local Destination", choose the directory in which to put the CCRE git repository. This may be the newly created workspace, but can be anywhere.
8. Next, in "Select a wizard to use for importing projects", use the defaults of "Import existing projects" and "Working Directory"
9. Finally, on the next (and last) page, "Import Projects", you have two options. If you have the RoboRIO plugins installed, select all of the projects. If you don't have them installed, select all the projects except CCRE_Igneous_RoboRIO.
10. Click Finish.
11. Press Project -> Build All; wait for everything to complete successfully.

At this point, your environment should be set up!

To update your version of the CCRE later,

1. Check [the GitHub page](https://github.com/col6y/Common-Chicken-Runtime-Engine/wiki) to make sure that there haven't been any breaking changes.
2. Right-click on the CommonChickenRuntimeEngine project and select Team->Pull.
3. Press Okay.
4. Press Project -> Build All; wait for everything to complete successfully.

## Viewing the Javadoc

If you want to see the Javadoc for the CCRE, you have two options:

1. Browse to the directory where you downloaded the CCRE, then enter the Javadoc directory and open `index.html`.
2. Go to [the online Javadoc page](http://cgscomwww.catlin.edu/~skeggsc/ccre-javadoc/)

Next: [Your first Igneous project]([Tutorial 1.2] Your first Igneous project)