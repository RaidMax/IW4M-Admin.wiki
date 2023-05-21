# PluginImporter `Public class`

## Description
implementation of IPluginImporter
            discovers plugins and script plugins

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Plugin
  IW4MAdmin.Application.Plugin.PluginImporter[[PluginImporter]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IPluginImporter[[IPluginImporter]]
  class SharedLibraryCore.Interfaces.IPluginImporter interfaceStyle;
  end
SharedLibraryCore.Interfaces.IPluginImporter --> IW4MAdmin.Application.Plugin.PluginImporter
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| (`IEnumerable`&lt;`Type`&gt; Item1, `IEnumerable`&lt;`Type`&gt; Item2, `IEnumerable`&lt;`Type`&gt; Item3) | [`DiscoverAssemblyPluginImplementations`](#discoverassemblypluginimplementations)()<br>discovers all the C# assembly plugins and commands |
| `IEnumerable`&lt;(`Type` Item1, `string` Item2)&gt; | [`DiscoverScriptPlugins`](#discoverscriptplugins)()<br>discovers all the script plugins in the plugins dir |

## Details
### Summary
implementation of IPluginImporter
            discovers plugins and script plugins

### Inheritance
 - [
`IPluginImporter`
](../../../sharedlibrarycore/interfaces/IPluginImporter.md)

### Constructors
#### PluginImporter
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/PluginImporter.cs#L30)
```csharp
public PluginImporter(ILogger<PluginImporter> logger, ApplicationConfiguration appConfig, IMasterApi masterApi, IRemoteAssemblyHandler remoteAssemblyHandler)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ILogger`&lt;[`PluginImporter`](iw4madmin/application/plugin/PluginImporter.md)&gt; | logger |   |
| [`ApplicationConfiguration`](../../../sharedlibrarycore/configuration/ApplicationConfiguration.md) | appConfig |   |
| [`IMasterApi`](../api/master/IMasterApi.md) | masterApi |   |
| [`IRemoteAssemblyHandler`](../../../sharedlibrarycore/interfaces/IRemoteAssemblyHandler.md) | remoteAssemblyHandler |   |

### Methods
#### DiscoverScriptPlugins
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/PluginImporter.cs#L44)
```csharp
public virtual IEnumerable<(Type Item1, string Item2)> DiscoverScriptPlugins()
```
##### Summary
discovers all the script plugins in the plugins dir

##### Returns


#### DiscoverAssemblyPluginImplementations
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/PluginImporter.cs#L78)
```csharp
public virtual (IEnumerable<Type> Item1, IEnumerable<Type> Item2, IEnumerable<Type> Item3) DiscoverAssemblyPluginImplementations()
```
##### Summary
discovers all the C# assembly plugins and commands

##### Returns


*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
