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
| `Task`&lt;[`ResourceQueryHelperResult`](./sharedlibrarycorehelpers-ResourceQueryHelperResultT)&lt;[`ReceivedPenaltyResponse`](./sharedlibrarycoredtosmetaresponses-ReceivedPenaltyResponse)&gt;&gt; | [`QueryResource`](#queryresource)([`ClientPaginationRequest`](./sharedlibrarycorequeryhelper-ClientPaginationRequest) query) |

## Details
### Summary
implementation of IResourceQueryHelper
            used to pull in penalties applied to a given client id

### Inheritance
 - [`IResourceQueryHelper`](./sharedlibrarycoreinterfaces-IResourceQueryHelperTT)&lt;[`ClientPaginationRequest`](./sharedlibrarycorequeryhelper-ClientPaginationRequest), [`ReceivedPenaltyResponse`](./sharedlibrarycoredtosmetaresponses-ReceivedPenaltyResponse)&gt;

### Constructors
#### ReceivedPenaltyResourceQueryHelper
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Meta/ReceivedPenaltyResourceQueryHelper.cs#L30)
```csharp
public ReceivedPenaltyResourceQueryHelper(ILogger<ReceivedPenaltyResourceQueryHelper> logger, IDatabaseContextFactory contextFactory, ApplicationConfiguration appConfig)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ILogger`&lt;[`ReceivedPenaltyResourceQueryHelper`](iw4madminapplicationmeta-ReceivedPenaltyResourceQueryHelper)&gt; | logger |   |
| [`IDatabaseContextFactory`](./dataabstractions-IDatabaseContextFactory) | contextFactory |   |
| [`ApplicationConfiguration`](./sharedlibrarycoreconfiguration-ApplicationConfiguration) | appConfig |   |

### Methods
#### QueryResource
```csharp
public virtual async Task<ResourceQueryHelperResult<ReceivedPenaltyResponse>> QueryResource(ClientPaginationRequest query)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ClientPaginationRequest`](./sharedlibrarycorequeryhelper-ClientPaginationRequest) | query |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
