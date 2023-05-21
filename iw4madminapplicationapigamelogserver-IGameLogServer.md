# IGameLogServer `Public interface`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.API.GameLogServer
  IW4MAdmin.Application.API.GameLogServer.IGameLogServer[[IGameLogServer]]
  class IW4MAdmin.Application.API.GameLogServer.IGameLogServer interfaceStyle;
  end
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task`&lt;[`LogInfo`](./iw4madminapplicationapigamelogserver-LogInfo)&gt; | [`Log`](#log)(`string` path, `string` key) |

## Details
### Methods
#### Log
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Client/EFClient.cs#L82)
```csharp
public Task<LogInfo> Log(string path, string key)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | path |   |
| `string` | key |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
