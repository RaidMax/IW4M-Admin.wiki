# PluginSubscriptionContent `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.API.Master
  IW4MAdmin.Application.API.Master.PluginSubscriptionContent[[PluginSubscriptionContent]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`Content`](#content) | `get, set` |
| [`PluginType`](./iw4madminapplicationplugin-PluginType) | [`Type`](#type) | `get, set` |

## Details
### Constructors
#### PluginSubscriptionContent
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Client/EFClient.cs#L72)
```csharp
public PluginSubscriptionContent()
```

### Properties
#### Content
```csharp
public string Content { get; set; }
```

#### Type
```csharp
public PluginType Type { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
