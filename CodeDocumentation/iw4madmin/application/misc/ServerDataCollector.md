# ServerDataCollector `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Misc
  IW4MAdmin.Application.Misc.ServerDataCollector[[ServerDataCollector]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IServerDataCollector[[IServerDataCollector]]
  class SharedLibraryCore.Interfaces.IServerDataCollector interfaceStyle;
  end
SharedLibraryCore.Interfaces.IServerDataCollector --> IW4MAdmin.Application.Misc.ServerDataCollector
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task` | [`BeginCollectionAsync`](#begincollectionasync)(`Nullable`&lt;`TimeSpan`&gt; period, `CancellationToken` cancellationToken) |

## Details
### Inheritance
 - [
`IServerDataCollector`
](../../../sharedlibrarycore/interfaces/IServerDataCollector.md)

### Constructors
#### ServerDataCollector
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/ServerDataCollector.cs#L33)
```csharp
public ServerDataCollector(ILogger<ServerDataCollector> logger, ApplicationConfiguration appConfig, IManager manager, IDatabaseContextFactory contextFactory)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ILogger`&lt;[`ServerDataCollector`](iw4madmin/application/misc/ServerDataCollector.md)&gt; | logger |   |
| [`ApplicationConfiguration`](../../../sharedlibrarycore/configuration/ApplicationConfiguration.md) | appConfig |   |
| [`IManager`](../../../sharedlibrarycore/interfaces/IManager.md) | manager |   |
| [`IDatabaseContextFactory`](../../../data/abstractions/IDatabaseContextFactory.md) | contextFactory |   |

### Methods
#### BeginCollectionAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFMeta.cs#L19)
```csharp
public virtual async Task BeginCollectionAsync(Nullable<TimeSpan> period, CancellationToken cancellationToken)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Nullable`&lt;`TimeSpan`&gt; | period |   |
| `CancellationToken` | cancellationToken |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
