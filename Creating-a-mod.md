# Creating a mod
This is cool and all, but how do you go about writing a mod? Well, it's quite simple.

Download the Loadson MDK (Mod Dev Kit) found [here](https://github.com/karlsonmodding/Loadson/releases/tag/release) ([direct download](https://github.com/karlsonmodding/Loadson/releases/download/release/LoadsonMDK.zip)).

Run `ModBuilder.exe` to initialize your project.

You will be asked to select your Karlson install. This will copy all the game files you need to compile your mod.
<br>Additionally, `0Harmony.dll` and `LoadsonAPI.dll` will be downloaded from the compiled binaries (see [Releases](https://github.com/karlsonmodding/Loadson/releases/tag/release) for more info)

After that, you will be prompted to enter a mod name.
<br>**This is very important, pick a unique name. You won't be able to change your GUID**

You can now open the `LoadsonMod.sln` solution with Visual Studio and start writing your mod.

Create a `Main.cs` file in your LoadsonMod project.

Delete using directives and replace with LoadsonMod using directives:
```cs
using Loadson;
using LoadsonAPI;
using UnityEngine;
```

Make your class public and inherit Loadson.Mod:
```cs
public class Main : Mod
{

}
```

Now, you can take a look at the [API Documentation](API-Documentation) and [Compiling your mod](Compiling-your-mod)