# EnumsToStringConverter `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Plugin.Script.ScriptPluginV2
  IW4MAdmin.Application.Plugin.Script.ScriptPluginV2.EnumsToStringConverter[[EnumsToStringConverter]]
  end
  subgraph Jint.Runtime.Interop
Jint.Runtime.Interop.IObjectConverter[[IObjectConverter]]
  end
Jint.Runtime.Interop.IObjectConverter --> IW4MAdmin.Application.Plugin.Script.ScriptPluginV2.EnumsToStringConverter
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `bool` | [`TryConvert`](#tryconvert)(`Engine` engine, `object` value, out `JsValue` result) |

## Details
### Inheritance
 - `IObjectConverter`

### Constructors
#### EnumsToStringConverter
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Dtos/ClientInfo.cs#L12)
```csharp
public EnumsToStringConverter()
```

### Methods
#### TryConvert
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Dtos/ClientInfo.cs#L12)
```csharp
public virtual bool TryConvert(Engine engine, object value, out JsValue result)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Engine` | engine |   |
| `object` | value |   |
| `out` `JsValue` | result |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
