# ChangeHistoryService `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Services
  SharedLibraryCore.Services.ChangeHistoryService[[ChangeHistoryService]]
  end
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task` | [`Add`](#add)([`GameEvent`](../GameEvent.md) e) |

## Details
### Constructors
#### ChangeHistoryService
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Services/ChangeHistoryService.cs#L16)
```csharp
public ChangeHistoryService(ILogger<ChangeHistoryService> logger, IDatabaseContextFactory contextFactory)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ILogger`&lt;[`ChangeHistoryService`](sharedlibrarycore/services/ChangeHistoryService.md)&gt; | logger |   |
| `IDatabaseContextFactory` | contextFactory |   |

### Methods
#### Add
```csharp
public async Task Add(GameEvent e)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`GameEvent`](../GameEvent.md) | e |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
