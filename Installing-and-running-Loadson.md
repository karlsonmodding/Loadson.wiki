## Installing Loadson

To install Loadson, simply download the ZIP corresponding to the architecture of the installed Karlson version from the [Release page](https://github.com/karlsonmodding/Loadson/releases/tag/release-v3).

Then, extract the contents of the ZIP to the folder where you installed Karlson.
<br>**Make sure you have a clean Karlson version. Running any modloaders (MelonLoader, BepInEx, Unity Doorstep) will cause Loadson to crash.**

For the Windows release, just run Karlson as you normally would. For Linux/MacOS run the `.sh` script (you may need to `chmod +x` it).
<br>If you don't see the Loadson interface after starting the game, simply restart it (there are some issues where the launcher doesn't show up).

## Other features of Loadson

### Managing Installed Mods
You can manage which mods you wish to load. To do that, simply check the mods that you want to use before starting Loadson.

### Running vanilla/bypassing updater
If you want to run Karlson vanilla and skip the interface alltogether you need to add the `-vanilla` flag when launching Karlson (only applicable to the Windows release, for Linux/MacOS just run Karlson without the `.sh` script).

If you want to skip the updater checking for updates (if you are experiencing internet issues that make the game crash) you need to add the `-debug` flag when launching Karlson.