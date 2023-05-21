# UpdatedAliasResourceQueryHelper `Public class`

## Description
implementation if IResrouceQueryHerlp
            used to pull alias changes for given client id

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Meta
  IW4MAdmin.Application.Meta.UpdatedAliasResourceQueryHelper[[UpdatedAliasResourceQueryHelper]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IResourceQueryHelper_2[[IResourceQueryHelper< QueryType,ResultType >]]
  class SharedLibraryCore.Interfaces.IResourceQueryHelper_2 interfaceStyle;

  end
SharedLibraryCore.Interfaces.IResourceQueryHelper_2 --> IW4MAdmin.Application.Meta.UpdatedAliasResourceQueryHelper
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task`&lt;[`ResourceQueryHelperResult`](./sharedlibrarycorehelpers-ResourceQueryHelperResultT)&lt;[`UpdatedAliasResponse`](./sharedlibrarycoredtosmetaresponses-UpdatedAliasResponse)&gt;&gt; | [`QueryResource`](#queryresource)([`ClientPaginationRequest`](./sharedlibrarycorequeryhelper-ClientPaginationRequest) query) |

## Details
### Summary
implementation if IResrouceQueryHerlp
            used to pull alias changes for given client id

### Inheritance
 - [`IResourceQueryHelper`](./sharedlibrarycoreinterfaces-IResourceQueryHelperTT)&lt;[`ClientPaginationRequest`](./sharedlibrarycorequeryhelper-ClientPaginationRequest), [`UpdatedAliasResponse`](./sharedlibrarycoredtosmetaresponses-UpdatedAliasResponse)&gt;

### Constructors
#### UpdatedAliasResourceQueryHelper
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Meta/UpdatedAliasResourceQueryHelper.cs#L24)
```csharp
public UpdatedAliasResourceQueryHelper(ILogger<UpdatedAliasResourceQueryHelper> logger, IDatabaseContextFactory contextFactory)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ILogger`&lt;[`UpdatedAliasResourceQueryHelper`](iw4madminapplicationmeta-UpdatedAliasResourceQueryHelper)&gt; | logger |   |
| [`IDatabaseContextFactory`](./dataabstractions-IDatabaseContextFactory) | contextFactory |   |

### Methods
#### QueryResource
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/SharedEntity.cs#L13)
```csharp
public virtual async Task<ResourceQueryHelperResult<UpdatedAliasResponse>> QueryResource(ClientPaginationRequest query)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ClientPaginationRequest`](./sharedlibrarycorequeryhelper-ClientPaginationRequest) | query |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
