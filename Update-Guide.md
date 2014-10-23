# Update Guide

## If you are currently on the NetBeans edition (`v0.*.*`, `v1.0.*`, or `v1.1.*`)

To update to the latest version, you will need to reinstall the CCRE completely. You will not be able to transfer your projects, but you will be able to move your source code by coping it to the new `src` folder.

If you have an especially old version of the CCRE, your code might not compile. Hopefully this won't happen to you. If it does, it'll require manual work to update the code. If you need help with this, contact me at the email address on [the main page](Home).

## If you are currently on the Eclipse edition (`v2.0.*`)

1. Check this page to make sure that there aren't any breaking changes. (These are rare, but you should check anyway just in case.)
2. Right-click on the CommonChickenRuntimeEngine project and select Team->Pull. This will update all CCRE projects, not just the CommonChickenRuntimeEngine project.
3. Press Okay.
4. Press Project -> Clean...; press OK with "Clean all projects" selected.
5. Press Project -> Build All; wait for everything to complete successfully.
