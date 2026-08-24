# Your First Plugin

A mod is a BepInEx `BaseUnityPlugin` that declares a dependency on AS2.ModApi and subscribes to
what it needs.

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

`[BepInDependency(ModApiPlugin.Id)]` is what makes BepInEx load AS2.ModApi first. Without it the
load order is not defined, and the events may not exist yet when `Awake` runs.

Subscribe from `Awake`, on the main thread. For [AS2GameEvents](AS2GameEvents) the first `+=` is
what attaches the framework to the game's underlying broadcast.

## The csproj

There is no NuGet here by design. Every reference resolves out of the game's own
`Audiosurf2_Data\Managed` folder, which keeps the build offline and matches exactly what the game
will load.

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

`<Private>false</Private>` on every reference stops the build copying those DLLs next to yours.
The game already has them loaded, and a second copy in `BepInEx\plugins\` causes type identity
problems.

Non-default Steam library:

```bash
dotnet build -c Release -p:AudiosurfDir="D:\Steam\steamapps\common\Audiosurf 2"
```

## More references, when you need them

Add a `Reference` with a `HintPath` under `$(ManagedDir)` and `<Private>false</Private>`.

| Assembly | For |
| --- | --- |
| `UnityEngine.IMGUIModule` | `GUIStyle`, needed by anything in [AS2Ui Controls](AS2Ui-Controls) |
| `UnityEngine.TextRenderingModule` | `Font`, needed with the above |
| `Assembly-CSharp` | The game's own types |
| `LuaInterface` | The `Lua` parameter on `AS2Events.LuaStateCreated` |
| `0Harmony` | Only if you write your own patches. `$(BepInExCoreDir)0Harmony.dll` |

## net35 only

The game runs Unity 2017.4.40f1 on the legacy Mono backend, .NET 3.5 API level, CLR 2.0, x64.
Anything added in .NET 4 is unavailable.

| Not available | Use |
| --- | --- |
| `string.IsNullOrWhiteSpace` | `string.IsNullOrEmpty` plus your own whitespace check |
| `Task`, `async`/`await` | A Unity coroutine |
| `ValueTuple`, `(a, b)` syntax | A small struct or `KeyValuePair<K,V>` |

`Action` with 0 arguments, `Action<T1,T2>`, `Func<>` and `HashSet<T>` live in **System.Core**, not
mscorlib. Missing that reference is what `CS0305: Action<T> requires 1 type arguments` means.

## Next

- [Deploying and Logs](Deploying-and-Logs) — where the DLL goes, and how to tell it loaded
- [Features](Features) — the whole API surface
