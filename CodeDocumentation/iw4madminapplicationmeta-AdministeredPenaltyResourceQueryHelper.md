# AdministeredPenaltyResourceQueryHelper `Public class`

## Description
implementation of IResourceQueryHelper
            query helper that retrieves administered penalties for provided client id

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Meta
  IW4MAdmin.Application.Meta.AdministeredPenaltyResourceQueryHelper[[AdministeredPenaltyResourceQueryHelper]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IResourceQueryHelper_2[[IResourceQueryHelper< QueryType,ResultType >]]
  class SharedLibraryCore.Interfaces.IResourceQueryHelper_2 interfaceStyle;

  end
SharedLibraryCore.Interfaces.IResourceQueryHelper_2 --> IW4MAdmin.Application.Meta.AdministeredPenaltyResourceQueryHelper
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task`&lt;[`ResourceQueryHelperResult`](./sharedlibrarycorehelpers-ResourceQueryHelperResultT)&lt;[`AdministeredPenaltyResponse`](./sharedlibrarycoredtosmetaresponses-AdministeredPenaltyResponse)&gt;&gt; | [`QueryResource`](#queryresource)([`ClientPaginationRequest`](./sharedlibrarycorequeryhelper-ClientPaginationRequest) query) |

## Details
### Summary
implementation of IResourceQueryHelper
            query helper that retrieves administered penalties for provided client id

### Inheritance
 - [`IResourceQueryHelper`](./sharedlibrarycoreinterfaces-IResourceQueryHelperTT)&lt;[`ClientPaginationRequest`](./sharedlibrarycorequeryhelper-ClientPaginationRequest), [`AdministeredPenaltyResponse`](./sharedlibrarycoredtosmetaresponses-AdministeredPenaltyResponse)&gt;

### Constructors
#### AdministeredPenaltyResourceQueryHelper
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Meta/AdministeredPenaltyResourceQueryHelper.cs#L24)
```csharp
public AdministeredPenaltyResourceQueryHelper(ILogger<AdministeredPenaltyResourceQueryHelper> logger, IDatabaseContextFactory contextFactory)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ILogger`&lt;[`AdministeredPenaltyResourceQueryHelper`](iw4madminapplicationmeta-AdministeredPenaltyResourceQueryHelper)&gt; | logger |   |
| [`IDatabaseContextFactory`](./dataabstractions-IDatabaseContextFactory) | contextFactory |   |

### Methods
#### QueryResource
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFPenalty.cs#L48)
```csharp
public virtual async Task<ResourceQueryHelperResult<AdministeredPenaltyResponse>> QueryResource(ClientPaginationRequest query)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ClientPaginationRequest`](./sharedlibrarycorequeryhelper-ClientPaginationRequest) | query |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
