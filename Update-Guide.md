# WARNING: THIS DOCUMENTATION IS FOR CCRE v2, NOT CCRE v3!

See the readme on the [main page](https://github.com/flamingchickens1540/Common-Chicken-Runtime-Engine/) for the correct documentation.

# Update Guide

## If you are currently on the NetBeans edition (`v0.*.*`, `v1.0.*`, or `v1.1.*`)

To update to the latest version, you will need to reinstall the CCRE completely. You will not be able to transfer your projects, but you will be able to move your source code by coping it to the new `src` folder.

Go to [Tutorial 1.1]([Tutorial-1.1] Setting up the CCRE) for help installing the CCRE.

## If you are currently on the Eclipse edition (`v2.0.*`)

1. Check this page to make sure that there aren't any breaking changes. (These are rare, but you should check anyway just in case.)
2. Right-click on the CommonChickenRuntimeEngine project and select Team->Pull. This will update all CCRE projects, not just the CommonChickenRuntimeEngine project.
3. Press Okay.
4. Press Project -> Clean...; press OK with "Clean all projects" selected.
5. Press Project -> Build All; wait for everything to complete successfully.
6. Look below to see if your version has special notes.

### If you are upgrading from `v2.1.2` or earlier to any later version

The ApolloGemini2014 source code has been moved to the SampleIgneousRobot project.
This means that the ApolloGemini2014 project must be deleted.
If you have an older version of the CCRE, you'll see it appear as a closed project and you will be unable to open it.
Simply right-click on the project, select Delete, and press OK.

### If you are upgrading to a recent version and don't have Java JDK 8 installed

Install JDK 8. It'll make everything easier. Just do it.
