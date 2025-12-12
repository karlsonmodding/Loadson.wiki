# Asset bundles
Loadson allows you to load external assets.
<br>For this you will need **Unity 2019.2.6f1** [found here](https://unity.com/releases/editor/whats-new/2019.2.6f1) ([Unity Hud Link](unityhub://2019.2.6f1/fe82a0e88406))

Then create a new 3d Unity Project with the newly installed version.

Create a folder called `Editor` in the `Assets` folder

Drag & drop the `exportBundle.cs` file found in the root of the LoadsonMDK in the `Editor` folder.
<br>This will allow you to later generate the bundle from Assets->Build AssetBundles

Next, import/create all your assets directly in the `Assets` folder (or subdirectories but then the name will get weird)

Select all the assets you wish to have in your mod, and in the lower part of the Inspector (bottom-right of the window) change the AssetBundle from None to New and create a name for your asset bundle (it doesn't matter)

Then select Assets->Build AssetBundles and you will be greated with your bundle.

Simply copy it over to your LoadsonMDK root and rename it to `assetbundle`

For more information about loading assets from here, visit the [API Documentation](API-Documentation)