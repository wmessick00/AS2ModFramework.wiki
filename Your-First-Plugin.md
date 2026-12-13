# Your First Plugin

A mod is a BepInEx `BaseUnityPlugin` that depends on AS2.ModApi and subscribes to the events it
needs. You need the framework installed in your own copy of the game first, see
[Installing](Installing).

## The plugin

```csharp
[BepInPlugin("your.mod.id", "Your Mod", "1.0.0")]
[BepInDependency(ModApiPlugin.Id)]
public sealed class YourMod : BaseUnityPlugin
{
    private void Awake()
    {
        AS2Events.SelectorOpened   += kind => Logger.LogInfo(kind + " selector opened");
        AS2Events.SelectionChanged += (kind, key) => Logger.LogInfo("now on " + key);

        AS2GameEvents.RideScored += result =>
            Logger.LogInfo(result.Song.Display + " scored " + result.Score);
    }
}
```

`[BepInDependency(ModApiPlugin.Id)]` makes BepInEx load AS2.ModApi before your plugin. Without it
the load order is not defined, and the framework may not be ready when your `Awake` runs.

Subscribe from `Awake`, on the main thread.

## The csproj

Every reference comes out of the game folder. You do not need any NuGet packages, and you build
against exactly the DLLs the game loads.

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <AssemblyName>YourMod</AssemblyName>
    <TargetFramework>net35</TargetFramework>
    <LangVersion>7.3</LangVersion>
    <AudiosurfDir Condition="'$(AudiosurfDir)' == ''">C:\Program Files (x86)\Steam\steamapps\common\Audiosurf 2</AudiosurfDir>
    <ManagedDir>$(AudiosurfDir)\Audiosurf2_Data\Managed\</ManagedDir>
    <BepInExCoreDir>$(AudiosurfDir)\BepInEx\core\</BepInExCoreDir>
  </PropertyGroup>

  <ItemGroup>
    <Reference Include="BepInEx">
      <HintPath>$(BepInExCoreDir)BepInEx.dll</HintPath>
      <Private>false</Private>
    </Reference>
    <Reference Include="AS2.ModApi">
      <HintPath>$(AudiosurfDir)\BepInEx\plugins\AS2.ModApi.dll</HintPath>
      <Private>false</Private>
    </Reference>
    <Reference Include="UnityEngine">
      <HintPath>$(ManagedDir)UnityEngine.dll</HintPath>
      <Private>false</Private>
    </Reference>
    <Reference Include="UnityEngine.CoreModule">
      <HintPath>$(ManagedDir)UnityEngine.CoreModule.dll</HintPath>
      <Private>false</Private>
    </Reference>
  </ItemGroup>

</Project>
```

Make sure every reference has `<Private>false</Private>`. It stops the build from copying those DLLs
next to yours. The game already has them loaded, and a second copy in `BepInEx\plugins\` gives you
two versions of the same types.

If your Steam library is somewhere else, pass the folder on the command line:

```bash
dotnet build -c Release -p:AudiosurfDir="D:\Steam\steamapps\common\Audiosurf 2"
```

## Other references

Add each one the same way, with a `HintPath` under `$(ManagedDir)` and `<Private>false</Private>`.

| Assembly | When you need it |
| --- | --- |
| `UnityEngine.IMGUIModule` | `GUIStyle`, for anything on [AS2Ui Controls](AS2Ui-Controls) |
| `UnityEngine.TextRenderingModule` | `Font`, together with the one above |
| `Assembly-CSharp` | The game's own types |
| `LuaInterface` | The `Lua` parameter on `AS2Events.LuaStateCreated` |
| `0Harmony` | Only if you write your own patches. It is `$(BepInExCoreDir)0Harmony.dll` |

## net35 only

The game runs Unity 2017.4.40f1 on the legacy Mono backend: .NET 3.5 API level, CLR 2.0, x64.
Nothing added in .NET 4 or later is available.

| Not available | Use instead |
| --- | --- |
| `string.IsNullOrWhiteSpace` | `string.IsNullOrEmpty` plus your own whitespace check |
| `Task`, `async`/`await` | A Unity coroutine |
| `ValueTuple`, `(a, b)` syntax | A small struct or `KeyValuePair<K,V>` |

`Action` with no arguments, `Action<T1,T2>`, `Func<>` and `HashSet<T>` are in System.Core, not
mscorlib. If you get `CS0305: Action<T> requires 1 type arguments`, that is the reference you are
missing.

## Next

- [Deploying and Logs](Deploying-and-Logs) — where the DLL goes, and how to tell it loaded
- [Features](Features) — everything you can subscribe to or call
