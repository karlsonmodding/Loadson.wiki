As mentioned in the v2 changes list, Loadson now supports natively running UnityExplorer.

I've re-compiled UnityExplorer to run with Lib.Harmony (used by Loadson) instead of HarmonyX (used by UnityExplorer)

You can find the assemblies [here](https://github.com/karlsonmodding/Loadson/raw/deployment/obe.zip), on the deployment branch

Once you download that zip, copy all the files inside it (`ctrl+a` `ctrl+c`) and paste them in `%appdata%\Loadson` directly

(simply navigate to `%appdata%\Loadson` and press `ctrl+v`)

After that run Loadson as you normaly would, and UnityExplorer gets loaded up.

There is a small bug with the UI, which I won't try to fix, but you need to have the UnityExplorer screen active to interact with the Karlson UI.

To make your life easier you can hide all its windows, and just leave the title bar active.