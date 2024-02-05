# Loadson namespace
## Loadson.Mod
### Overrides
There 5 override functions you can add:
<br><br>
```cs
public override void OnEnable() { }
```
Gets called when your mod loads
<br><br>
```cs
public override void OnDisable() { }
```
Equivalent of Unity's `OnApplicationQuit()`
<br><br>
```cs
public override void Update(float deltaTime) { }
```
Unity's `Update()` function, passing the `Time.deltaTime` value
<br><br>
```cs
public override void FixedUpdate(float fixedDeltaTime) { }
```
Unity's `FixedUpdate()` function, passing the `Time.fixedDeltaTime` value
<br><br>
```cs
public override void OnGUI() { }
```
Unity's `OnGUI()` function. You can use this to render Unity ImGUI
<br><br>
### Instance base functions
**(this documentation can also be found in Visual Studio IntelliCode/IntelliSense)**
<br>Additionally, the Loadson.Mod base class gives you three more methods you can call on your instance:
<br><br>
```cs
LoadAsset<T>(name);
```
Loads an asset from your asset bundle. (see [Compiling your mod](Compiling-your-mod), [Asset bundles](Asset-bundles))
<br><br>
```cs
AddAPIFunction(name, execute);
```
Create an API function.
<br>**Be careful to include a prefix in your API functios, and try to respect the `guid.function_name` format**
<br>**Additionally, see [writing a good API]**
<br>`execute` is a lambda taking in an `object[]` array and returning an `object`
<br><br>
```cs
CallAPIFunction(name, args);
```
Call an API function.
<br>`args` is an `object[]` array
<br>returns an `object`
<br><br>
```cs
GetUserFilesFolder()
```
Get User Files directory where you can store any files.
<br>returns a `string`

## Loadson.Console
There is only one available function:
```cs
Loadson.Console.Log(string);
```
Log a string to the internal console and `log` file

## Loadson.Preferences
There is only one available function:
```cs
Loadson.Preferences.GetPreferences()
```
Get your set preferences. All modifications to the dictionary are automatically saved. You can use it to store different key,value pairs for configuration
<br>returns a `Dictionary<string, string>`

# LoadsonAPI namespace
## LoadsonAPI.Coroutines
To save you the hustle of creating a GameObject, component etc. and calling a Coroutine, you can simply use the Coroutines class.
<br><br>
```cs
LoadsonAPI.Coroutines.StartCoroutine(coroutine);
```
Equivalent of Unity's `MonoBehaviour.StartCoroutine()` function
<br>`coroutine` is an IEnumerator
<br>returns `UnityEngine.Coroutine`
<br><br>
```cs
LoadsonAPI.Coroutines.StopCoroutine(coroutine);
```
Equivalent of Unity's `MonoBehaviour.StopCoroutine()` function
<br>`coroutine` is `UnityEngine.Coroutine`

## LoadsonAPI.MenuEntry
**(this documentation can also be found in Visual Studio IntelliCode/IntelliSense)**
<br>Loadson has a custom main menu section, where every mod can register sub-category buttons that call a lambda function on click.
<br><br>
```cs
LoadsonAPI.MenuEntry.AddMenuEntry(list [,name]);
```
Create the category for your mod.
<br>`list` is `List<(string, Action)>` consisting of sub-category buttons `(name, onclick)`
<br>`name` is optional. Display name of category
> `onclick` is `Action` (void lambda with no args)

<br>

```cs
LoadsonAPI.MenuEntry.RemoveMenuEntry();
```
Removes your mod's category
<br><br>
```cs
LoadsonAPI.MenuEntry.UpdateMenuEntry(list [,name]);
```
Equivalent of successive calling of `.RemoveMenuEntry();` and `.AddMenuEntry(list);` functions.
<br>`name` is optional. Display name of category

## LoadsonAPI.TimerText
Utility class for displaying custom text under the timer
```cs
LoadsonAPI.TimerText.AddText(text)
```
Add text below the in-game timer. **You can only use this method in your `OnEnable()` method**
<br>`text` is string lambda (no parameters, returns a string) (eg. `()=>"Hello, world!"` ; This way you can show dynamic text)

## LoadsonAPI.ImGUI_WID
Unity ImGUI windowId dispatcher.
```cs
LoadsonAPI.ImGUI_WID.GetWindowId();
```
Use this in your OnEnable (or other calls from within) to set window id's, so they're unique and don't override accidentally.
Returns the next unique windowId.

## LoadsonAPI.PrefabManager
Instance basic props.
The following functions all have the same effect (creating an instance), just different objects:
- `.NewPistol();`
- `.NewAk47();` (Uzzi)
- `.NewShotgun();`
- `.NewBoomer();`
- `.NewGrappler();` (fixed red dot)
- `.NewDummyGrappler();` (red dot is not fixed, use it to give to enemies / display)
- `.NewTable();` (fixed legs)
- `.NewBarrel();`
- `.NewLocker();`
- `.NewScreen();` (the monitor object)
- `.NewEnemy();` (keep in mind that this is originally instanced from Tutorial)
- `.NewMilk();`
- `.NewCube();`
- `.BounceMaterial();`
- `.NewGlass();`

## LoadsonAPI.DiscordAPI
Loadson's interface with Discord. This documentation is also available in IntelliSense/IntelliCode
- `.Discord` the Discord interface
- `.User` the Discord user
- `.Bearer` the Discord Bearer for authentication
- `.HasDiscord` check if the user has Discord installed