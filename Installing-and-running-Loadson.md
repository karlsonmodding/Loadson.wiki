## Installing Loadson

To install Loadson, simply download the Bootstrapper found [here](https://github.com/karlsonmodding/Loadson/releases/tag/release) ([direct download](https://github.com/karlsonmodding/Loadson/releases/download/release/Loadson.exe)).

Then, place it on your Desktop or leave it in your Downloads folder, or place it in your Karlson folder -- it doesn't matter.

Simply run `Loadson.exe`. It will automatically download and auto-update to the latest version of Loadson.

Running for the first time it will ask you to associate .klmi (Karlson Loadson Mod Install) files, click yes for easy mod install.

After that you will be asked to select your Karlson install. Simply browse to where you installed Karlson, and select the `Karlson.exe` file.
<br>**Make sure you have a clean Karlson version. Running any modloaders (MelonLoader, BepInEx, Unity Doorstep) will cause Loadson to crash.**

You will be presented with a simple interface, informing you of the Loadson version you have installed and giving you multiple options.

To launch Loadson, simply click <u>**Start Loadson**</u>.

## Other features of Loadson

### Managing Installed Mods
You can manage which mods you wish to load. To do that, simply click <u>**Manage Installed Mods**</u>.

You will be presented with a list of installed mods. On the left hand side you will find a checkbox.
<br>Check it if you want to activate the mod.
<br>Uncheck it if you don't want to activate the mod.


### Changing Karlson directory
You can change your Karlson directory (maybe you moved it in another folder, or reinstalled).

To do that simply click <u>**Change Karlson Install**</u>, and proceed the same way you did when first installing Loadson.


### Changing Karlson Settings
You may have noticed that there is no "Edit Karlson Configuration" screen when launching Loadson. This is necessary for Loadson to work, because it needs to inject itself as soon as CLR gets initialized in mono, to detour the `Managers.Start` method so loading can happen smoothly.
<br>**TL;DR**: There is no "Edit Karlson Configuration"

If you wish to change these settings, simply click <u>**Change Karlson Settings**</u> and proceed as if you were starting Karlson normally.