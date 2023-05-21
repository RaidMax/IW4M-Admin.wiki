# ScriptPluginExtensions `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Extensions
  IW4MAdmin.Application.Extensions.ScriptPluginExtensions[[ScriptPluginExtensions]]
  end
```

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `IEnumerable`&lt;`object`&gt; | [`GetClientsBasicData`](#getclientsbasicdata)(`DbSet`&lt;[`EFClient`](../../../data/models/client/EFClient.md)&gt; set, `int``[]` clientIds) |
| `IEnumerable`&lt;`object`&gt; | [`GetClientsStatData`](#getclientsstatdata)(`DbSet`&lt;[`EFClientStatistics`](../../../data/models/client/stats/EFClientStatistics.md)&gt; set, `int``[]` clientIds, `double` serverId) |

## Details
### Methods
#### GetClientsBasicData
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Extensions/ScriptPluginExtensions.cs#L16707566)
```csharp
public static IEnumerable<object> GetClientsBasicData(DbSet<EFClient> set, int[] clientIds)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `DbSet`&lt;[`EFClient`](../../../data/models/client/EFClient.md)&gt; | set |   |
| `int``[]` | clientIds |   |

#### GetClientsStatData
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Extensions/ScriptPluginExtensions.cs#L16707566)
```csharp
public static IEnumerable<object> GetClientsStatData(DbSet<EFClientStatistics> set, int[] clientIds, double serverId)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `DbSet`&lt;[`EFClientStatistics`](../../../data/models/client/stats/EFClientStatistics.md)&gt; | set |   |
| `int``[]` | clientIds |   |
| `double` | serverId |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
