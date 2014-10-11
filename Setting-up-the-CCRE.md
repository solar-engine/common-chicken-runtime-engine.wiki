# Setting up the CCRE

[Back to the main page](Home)

## Human Requirements

We currently assume that you are somewhat familiar with Java and can follow instructions.

Please note that these instructions are designed for people who are mostly beginners - we used these tutorials for our new Software members, who usually have had a year of Python coding and about a month of Java coding. If you are an experienced coder, this may be a bit slow for you, but these should still have lots of useful contents.

## System Requirements

1. A Java SE 6 or 7 installation including the JDK. (Java 8 may work, but is not tested.)
2. A working [NetBeans](http://netbeans.org/) 7.4 or newer installation. (This guide is written for 8.0.)
3. Installation of the [FRC Plugins](http://wpilib.screenstepslive.com/s/3120/m/7885/l/79405-installing-the-java-development-tools). Start under "Setting the internet plugin location in NetBeans".

## Download guide

Git checkout link:

1. Close all open projects.
2. Click on File->Project Groups...
3. Select "New Group..."
4. Enter "CCRE Workspace" for the name.
5. Select "Free Group"
6. Deselect "Use Currently Open Projects"
7. Click on Team->Git->Clone... in the menu.
8. Paste `https://col6y@bitbucket.org/col6y/common-chicken-runtime-engine.git` into the Repository URL box.
9. Leave the username and password blank for anonymous access.
10. Click on "Browse..." if you wish to save the projects in an alternate location.
11. Hit next.
12. The window should display a list of branches: `master*` and `stable`.
13. Make sure that only `master` is selected.
14. Hit finish.
15. Wait for NetBeans to finish Cloning the repository. (Progress bar in the bottom-right corner.)
16. A window will appear that says "9 projects were cloned. Do you want to open a project?" (It might be a different number than 9. That's fine.)
17. Select "Open Project..."
18. Select "Sample Igneous Robot", "CCRE_PoultryInspector", "CCRE_Igneous", "CommonChickenRuntimeEngine", and "Igneous Emulator". (Hold control to select multiple, unless you're on a Mac, in which case use the command key.)
19. Hit open.
20. A window should pop up that says "Project Problems". Hit Close.
21. Right-click on CommonChickenRuntimeEngine and select "Clean and Build".
22. When the build finishes, do the same for "CCRE_Igneous", "CCRE_PoultryInspector", and "Igneous Emulator".
23. Finally, do it for "Sample Igneous Robot".
24. Select Tools->Options (or NetBeans->Preferences... on Mac OS X)
25. Go to the Miscellaneous tab.
26. Go to the FRC Configuration subtab.
27. Enter your team number in the provided box.
28. Hit OK. (It may take a bit of time to finish.)
29. Congratulations! You should have a working installation of the CCRE!

## Viewing the Javadoc

If you want to see the Javadoc for the CCRE, you have two options:

1. Browse to the directory where you downloaded the CCRE, then enter the Javadoc directory and open `index.html`.
2. Go to [the online Javadoc page](http://cgscomwww.catlin.edu/~skeggsc/ccre-javadoc/)

Next: [Your first Igneous project](Your first Igneous project)!