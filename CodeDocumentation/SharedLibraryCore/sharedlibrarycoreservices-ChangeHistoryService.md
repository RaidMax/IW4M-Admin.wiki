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
| `Task` | [`Add`](#add)([`GameEvent`](./sharedlibrarycore-GameEvent) e) |

## Details
### Constructors
#### ChangeHistoryService
```csharp
public ChangeHistoryService(ILogger<ChangeHistoryService> logger, IDatabaseContextFactory contextFactory)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ILogger`&lt;[`ChangeHistoryService`](sharedlibrarycoreservices-ChangeHistoryService)&gt; | logger |   |
| `IDatabaseContextFactory` | contextFactory |   |

### Methods
#### Add
```csharp
public async Task Add(GameEvent e)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`GameEvent`](./sharedlibrarycore-GameEvent) | e |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
