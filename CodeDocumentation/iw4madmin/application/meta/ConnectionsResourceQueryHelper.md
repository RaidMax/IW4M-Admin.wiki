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
| `Task`&lt;[`ResourceQueryHelperResult`](../../../sharedlibrarycore/helpers/ResourceQueryHelperResultT.md)&lt;[`ConnectionHistoryResponse`](../../../sharedlibrarycore/dtos/meta/responses/ConnectionHistoryResponse.md)&gt;&gt; | [`QueryResource`](#queryresource)([`ClientPaginationRequest`](../../../sharedlibrarycore/queryhelper/ClientPaginationRequest.md) query) |

## Details
### Inheritance
 - [`IResourceQueryHelper`](../../../sharedlibrarycore/interfaces/IResourceQueryHelperTT.md)&lt;[`ClientPaginationRequest`](../../../sharedlibrarycore/queryhelper/ClientPaginationRequest.md), [`ConnectionHistoryResponse`](../../../sharedlibrarycore/dtos/meta/responses/ConnectionHistoryResponse.md)&gt;

### Constructors
#### ConnectionsResourceQueryHelper
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Meta/ConnectionsResourceQueryHelper.cs#L20)
```csharp
public ConnectionsResourceQueryHelper(ILogger<ConnectionsResourceQueryHelper> logger, IDatabaseContextFactory contextFactory)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ILogger`&lt;[`ConnectionsResourceQueryHelper`](iw4madmin/application/meta/ConnectionsResourceQueryHelper.md)&gt; | logger |   |
| [`IDatabaseContextFactory`](../../../data/abstractions/IDatabaseContextFactory.md) | contextFactory |   |

### Methods
#### QueryResource
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFPenalty.cs#L49)
```csharp
public virtual async Task<ResourceQueryHelperResult<ConnectionHistoryResponse>> QueryResource(ClientPaginationRequest query)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ClientPaginationRequest`](../../../sharedlibrarycore/queryhelper/ClientPaginationRequest.md) | query |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
