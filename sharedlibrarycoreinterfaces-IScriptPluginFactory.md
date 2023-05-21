# IScriptPluginFactory `Public interface`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IScriptPluginFactory[[IScriptPluginFactory]]
  class SharedLibraryCore.Interfaces.IScriptPluginFactory interfaceStyle;
  end
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `object` | [`CreateScriptPlugin`](#createscriptplugin)(`Type` type, `string` fileName) |

## Details
### Methods
#### CreateScriptPlugin
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/API/Master/ApiServer.cs#L27)
```csharp
public object CreateScriptPlugin(Type type, string fileName)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Type` | type |   |
| `string` | fileName |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
