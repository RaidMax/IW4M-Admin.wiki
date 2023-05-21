# ConnectionsResourceQueryHelper `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Meta
  IW4MAdmin.Application.Meta.ConnectionsResourceQueryHelper[[ConnectionsResourceQueryHelper]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IResourceQueryHelper_2[[IResourceQueryHelper< QueryType,ResultType >]]
  class SharedLibraryCore.Interfaces.IResourceQueryHelper_2 interfaceStyle;

  end
SharedLibraryCore.Interfaces.IResourceQueryHelper_2 --> IW4MAdmin.Application.Meta.ConnectionsResourceQueryHelper
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task`&lt;[`ResourceQueryHelperResult`](./sharedlibrarycorehelpers-ResourceQueryHelperResultT)&lt;[`ConnectionHistoryResponse`](./sharedlibrarycoredtosmetaresponses-ConnectionHistoryResponse)&gt;&gt; | [`QueryResource`](#queryresource)([`ClientPaginationRequest`](./sharedlibrarycorequeryhelper-ClientPaginationRequest) query) |

## Details
### Inheritance
 - [`IResourceQueryHelper`](./sharedlibrarycoreinterfaces-IResourceQueryHelperTT)&lt;[`ClientPaginationRequest`](./sharedlibrarycorequeryhelper-ClientPaginationRequest), [`ConnectionHistoryResponse`](./sharedlibrarycoredtosmetaresponses-ConnectionHistoryResponse)&gt;

### Constructors
#### ConnectionsResourceQueryHelper
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Meta/ConnectionsResourceQueryHelper.cs#L20)
```csharp
public ConnectionsResourceQueryHelper(ILogger<ConnectionsResourceQueryHelper> logger, IDatabaseContextFactory contextFactory)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ILogger`&lt;[`ConnectionsResourceQueryHelper`](iw4madminapplicationmeta-ConnectionsResourceQueryHelper)&gt; | logger |   |
| [`IDatabaseContextFactory`](./dataabstractions-IDatabaseContextFactory) | contextFactory |   |

### Methods
#### QueryResource
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFPenalty.cs#L49)
```csharp
public virtual async Task<ResourceQueryHelperResult<ConnectionHistoryResponse>> QueryResource(ClientPaginationRequest query)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ClientPaginationRequest`](./sharedlibrarycorequeryhelper-ClientPaginationRequest) | query |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
