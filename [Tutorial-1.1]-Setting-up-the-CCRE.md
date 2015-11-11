# WARNING: THIS DOCUMENTATION IS FOR CCRE v2, NOT CCRE v3!

See the readme on the [main page](https://github.com/flamingchickens1540/Common-Chicken-Runtime-Engine/) for the correct documentation.

# Setting up the CCRE

[Back to the main page](Home)

## Human Requirements

We currently assume that you are somewhat familiar with Java and can follow instructions.

Please note that these instructions are designed for people who are mostly beginners - we used these tutorials for our new Software members, who usually have had a year of Python coding and about a month of Java coding. If you are an experienced coder, this may be a bit slow for you, but these should still have lots of useful info.

## Installation guide

Installation of the CCRE:

(If you know what you're doing, you'll want to clone this repository, then import all the projects into an Eclipse workspace, and Build All.)

Step-by-step instructions:

1. Follow [the instructions to install WPILib](http://wpilib.screenstepslive.com/s/4485/m/13503/l/145002-installing-eclipse-c-java).
2. This step is a workaround for a bug in WPILib:
  1. Go to File -> New -> Project...
  2. Select WPILib Robot Java Development -> Robot Java Project.
  3. If you are asked for your team number, enter it and hit Next.
  4. Enter "Temporary Project" under Project Name.
  5. Press Finish. (The rest of the options don't matter.)
  6. Right-click on "Temporary Project" and select Delete.
  7. Check "Delete project contents on disk (cannot be undone)"
  8. Press OK.
3. Go to File -> Import..., then Git -> Projects from Git.
4. Select Clone URI
5. Enter `https://github.com/col6y/Common-Chicken-Runtime-Engine.git` into the URI field.
6. On the next page, "Branch Selection", select only master. Deselect other branches.
7. On the next page, "Local Destination", choose the directory in which to put the CCRE git repository.
8. Next, in "Select a wizard to use for importing projects", use the defaults of "Import existing projects" and "Working Directory"
9. Finally, on the next (and last) page, "Import Projects", leave all of the projects selected.
10. Click Finish.
11. Press Project -> Build All; wait for everything to complete successfully.

At this point, your environment should be set up!

To update your version of the CCRE later, see [the update guide](Update Guide).

## Troubleshooting

* Check that you have JDK 8 installed:
  1. Go to Window -> Preferences -> Java -> Installed JREs
  2. Select the item that has a checked checkbox in it. If none exists, [follow the instructions on the WPILib installation page under **Adding the JDK**.](http://wpilib.screenstepslive.com/s/4485/m/13503/l/145002-installing-eclipse-c-java)
  3. Press Edit...
  4. If you see "JDK" and "8" as parts of the contents of **JRE home** and/or **JRE name**, then you have the correct JDK installed.
  5. Otherwise, press Cancel and look at the list of Installed JREs.
  6. If you have any items without the box checked, try pressing Edit... on them and seeing if they have "JDK" and "8" as parts of the contents of **JRE home** and/or **JRE name**.
    * If any do, then press Cancel and check the box next to that item.
    * If none do, [follow the instructions on the WPILib installation page under **Adding the JDK**.](http://wpilib.screenstepslive.com/s/4485/m/13503/l/145002-installing-eclipse-c-java)

If you still have a problem, [create a new issue](https://github.com/flamingchickens1540/Common-Chicken-Runtime-Engine/issues/new) and explain the problem. Include all the information that you have.

## Viewing the Javadoc

The Javadoc for the CCRE [is available online](http://cgscomwww.catlin.edu/~skeggsc/ccre-javadoc/).

Next: [Your first Igneous project]([Tutorial 1.2] Your first Igneous project)