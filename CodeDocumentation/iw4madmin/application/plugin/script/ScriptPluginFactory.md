# ScriptPluginFactory `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Plugin.Script
  IW4MAdmin.Application.Plugin.Script.ScriptPluginFactory[[ScriptPluginFactory]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IScriptPluginFactory[[IScriptPluginFactory]]
  class SharedLibraryCore.Interfaces.IScriptPluginFactory interfaceStyle;
  end
SharedLibraryCore.Interfaces.IScriptPluginFactory --> IW4MAdmin.Application.Plugin.Script.ScriptPluginFactory
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `object` | [`CreateScriptPlugin`](#createscriptplugin)(`Type` type, `string` fileName) |

## Details
### Inheritance
 - [
`IScriptPluginFactory`
](../../../../sharedlibrarycore/interfaces/IScriptPluginFactory.md)

### Constructors
#### ScriptPluginFactory
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginFactory.cs#L13)
```csharp
public ScriptPluginFactory(IServiceProvider serviceProvider)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IServiceProvider` | serviceProvider |   |

### Methods
#### CreateScriptPlugin
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginFactory.cs#L19)
```csharp
public virtual object CreateScriptPlugin(Type type, string fileName)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Type` | type |   |
| `string` | fileName |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
