# PermissionLevelChangedResourceQueryHelper `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Meta
  IW4MAdmin.Application.Meta.PermissionLevelChangedResourceQueryHelper[[PermissionLevelChangedResourceQueryHelper]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IResourceQueryHelper_2[[IResourceQueryHelper< QueryType,ResultType >]]
  class SharedLibraryCore.Interfaces.IResourceQueryHelper_2 interfaceStyle;

  end
SharedLibraryCore.Interfaces.IResourceQueryHelper_2 --> IW4MAdmin.Application.Meta.PermissionLevelChangedResourceQueryHelper
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task`&lt;[`ResourceQueryHelperResult`](./sharedlibrarycorehelpers-ResourceQueryHelperResultT)&lt;[`PermissionLevelChangedResponse`](./sharedlibrarycoredtosmetaresponses-PermissionLevelChangedResponse)&gt;&gt; | [`QueryResource`](#queryresource)([`ClientPaginationRequest`](./sharedlibrarycorequeryhelper-ClientPaginationRequest) query) |

## Details
### Inheritance
 - [`IResourceQueryHelper`](./sharedlibrarycoreinterfaces-IResourceQueryHelperTT)&lt;[`ClientPaginationRequest`](./sharedlibrarycorequeryhelper-ClientPaginationRequest), [`PermissionLevelChangedResponse`](./sharedlibrarycoredtosmetaresponses-PermissionLevelChangedResponse)&gt;

### Constructors
#### PermissionLevelChangedResourceQueryHelper
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Meta/PermissionLevelChangedResourceQueryHelper.cs#L19)
```csharp
public PermissionLevelChangedResourceQueryHelper(IDatabaseContextFactory contextFactory)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IDatabaseContextFactory`](./dataabstractions-IDatabaseContextFactory) | contextFactory |   |

### Methods
#### QueryResource
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFPenaltyIdentifier.cs#L21)
```csharp
public virtual async Task<ResourceQueryHelperResult<PermissionLevelChangedResponse>> QueryResource(ClientPaginationRequest query)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ClientPaginationRequest`](./sharedlibrarycorequeryhelper-ClientPaginationRequest) | query |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
