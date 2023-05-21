# ReceivedPenaltyResourceQueryHelper `Public class`

## Description
implementation of IResourceQueryHelper
            used to pull in penalties applied to a given client id

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Meta
  IW4MAdmin.Application.Meta.ReceivedPenaltyResourceQueryHelper[[ReceivedPenaltyResourceQueryHelper]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IResourceQueryHelper_2[[IResourceQueryHelper< QueryType,ResultType >]]
  class SharedLibraryCore.Interfaces.IResourceQueryHelper_2 interfaceStyle;

  end
SharedLibraryCore.Interfaces.IResourceQueryHelper_2 --> IW4MAdmin.Application.Meta.ReceivedPenaltyResourceQueryHelper
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task`&lt;[`ResourceQueryHelperResult`](../../../sharedlibrarycore/helpers/ResourceQueryHelperResultT.md)&lt;[`ReceivedPenaltyResponse`](../../../sharedlibrarycore/dtos/meta/responses/ReceivedPenaltyResponse.md)&gt;&gt; | [`QueryResource`](#queryresource)([`ClientPaginationRequest`](../../../sharedlibrarycore/queryhelper/ClientPaginationRequest.md) query) |

## Details
### Summary
implementation of IResourceQueryHelper
            used to pull in penalties applied to a given client id

### Inheritance
 - [`IResourceQueryHelper`](../../../sharedlibrarycore/interfaces/IResourceQueryHelperTT.md)&lt;[`ClientPaginationRequest`](../../../sharedlibrarycore/queryhelper/ClientPaginationRequest.md), [`ReceivedPenaltyResponse`](../../../sharedlibrarycore/dtos/meta/responses/ReceivedPenaltyResponse.md)&gt;

### Constructors
#### ReceivedPenaltyResourceQueryHelper
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Meta/ReceivedPenaltyResourceQueryHelper.cs#L30)
```csharp
public ReceivedPenaltyResourceQueryHelper(ILogger<ReceivedPenaltyResourceQueryHelper> logger, IDatabaseContextFactory contextFactory, ApplicationConfiguration appConfig)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ILogger`&lt;[`ReceivedPenaltyResourceQueryHelper`](iw4madmin/application/meta/ReceivedPenaltyResourceQueryHelper.md)&gt; | logger |   |
| [`IDatabaseContextFactory`](../../../data/abstractions/IDatabaseContextFactory.md) | contextFactory |   |
| [`ApplicationConfiguration`](../../../sharedlibrarycore/configuration/ApplicationConfiguration.md) | appConfig |   |

### Methods
#### QueryResource
```csharp
public virtual async Task<ResourceQueryHelperResult<ReceivedPenaltyResponse>> QueryResource(ClientPaginationRequest query)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ClientPaginationRequest`](../../../sharedlibrarycore/queryhelper/ClientPaginationRequest.md) | query |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
