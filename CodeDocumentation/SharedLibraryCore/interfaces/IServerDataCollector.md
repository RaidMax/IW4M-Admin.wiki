# IServerDataCollector `Public interface`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IServerDataCollector[[IServerDataCollector]]
  class SharedLibraryCore.Interfaces.IServerDataCollector interfaceStyle;
  end
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task` | [`BeginCollectionAsync`](#begincollectionasync)(`Nullable`&lt;`TimeSpan`&gt; period, `CancellationToken` cancellationToken) |

## Details
### Methods
#### BeginCollectionAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/API/Master/IMasterApi.cs#L27)
```csharp
public Task BeginCollectionAsync(Nullable<TimeSpan> period, CancellationToken cancellationToken)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Nullable`&lt;`TimeSpan`&gt; | period |   |
| `CancellationToken` | cancellationToken |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
