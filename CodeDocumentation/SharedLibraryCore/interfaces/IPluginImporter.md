# IPluginImporter `Public interface`

## Description
defines the capabilities of the plugin importer

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IPluginImporter[[IPluginImporter]]
  class SharedLibraryCore.Interfaces.IPluginImporter interfaceStyle;
  end
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| (`IEnumerable`&lt;`Type`&gt; Item1, `IEnumerable`&lt;`Type`&gt; Item2, `IEnumerable`&lt;`Type`&gt; Item3) | [`DiscoverAssemblyPluginImplementations`](#discoverassemblypluginimplementations)()<br>discovers C# assembly plugin and command types |
| `IEnumerable`&lt;(`Type` Item1, `string` Item2)&gt; | [`DiscoverScriptPlugins`](#discoverscriptplugins)()<br>discovers the script plugins |

## Details
### Summary
defines the capabilities of the plugin importer

### Methods
#### DiscoverAssemblyPluginImplementations
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Commands/SayAllCommand.cs#L15)
```csharp
public (IEnumerable<Type> Item1, IEnumerable<Type> Item2, IEnumerable<Type> Item3) DiscoverAssemblyPluginImplementations()
```
##### Summary
discovers C# assembly plugin and command types

##### Returns
tuple of IPlugin implementation type definitions, and IManagerCommand type definitions

#### DiscoverScriptPlugins
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Commands/SayAllCommand.cs#L34)
```csharp
public IEnumerable<(Type Item1, string Item2)> DiscoverScriptPlugins()
```
##### Summary
discovers the script plugins

##### Returns
initialized script plugin collection

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
