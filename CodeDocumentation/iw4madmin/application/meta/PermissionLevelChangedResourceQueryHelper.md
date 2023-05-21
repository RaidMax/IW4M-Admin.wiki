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
| `Task`&lt;[`ResourceQueryHelperResult`](../../../sharedlibrarycore/helpers/ResourceQueryHelperResultT.md)&lt;[`PermissionLevelChangedResponse`](../../../sharedlibrarycore/dtos/meta/responses/PermissionLevelChangedResponse.md)&gt;&gt; | [`QueryResource`](#queryresource)([`ClientPaginationRequest`](../../../sharedlibrarycore/queryhelper/ClientPaginationRequest.md) query) |

## Details
### Inheritance
 - [`IResourceQueryHelper`](../../../sharedlibrarycore/interfaces/IResourceQueryHelperTT.md)&lt;[`ClientPaginationRequest`](../../../sharedlibrarycore/queryhelper/ClientPaginationRequest.md), [`PermissionLevelChangedResponse`](../../../sharedlibrarycore/dtos/meta/responses/PermissionLevelChangedResponse.md)&gt;

### Constructors
#### PermissionLevelChangedResourceQueryHelper
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Meta/PermissionLevelChangedResourceQueryHelper.cs#L19)
```csharp
public PermissionLevelChangedResourceQueryHelper(IDatabaseContextFactory contextFactory)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IDatabaseContextFactory`](../../../data/abstractions/IDatabaseContextFactory.md) | contextFactory |   |

### Methods
#### QueryResource
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFPenaltyIdentifier.cs#L21)
```csharp
public virtual async Task<ResourceQueryHelperResult<PermissionLevelChangedResponse>> QueryResource(ClientPaginationRequest query)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ClientPaginationRequest`](../../../sharedlibrarycore/queryhelper/ClientPaginationRequest.md) | query |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
