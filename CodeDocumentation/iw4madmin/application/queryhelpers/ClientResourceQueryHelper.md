# ClientResourceQueryHelper `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.QueryHelpers
  IW4MAdmin.Application.QueryHelpers.ClientResourceQueryHelper[[ClientResourceQueryHelper]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IResourceQueryHelper_2[[IResourceQueryHelper< QueryType,ResultType >]]
  class SharedLibraryCore.Interfaces.IResourceQueryHelper_2 interfaceStyle;

  end
SharedLibraryCore.Interfaces.IResourceQueryHelper_2 --> IW4MAdmin.Application.QueryHelpers.ClientResourceQueryHelper
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task`&lt;[`ResourceQueryHelperResult`](../../../sharedlibrarycore/helpers/ResourceQueryHelperResultT.md)&lt;`ClientResourceResponse`&gt;&gt; | [`QueryResource`](#queryresource)(`ClientResourceRequest` query) |

## Details
### Inheritance
 - [`IResourceQueryHelper`](../../../sharedlibrarycore/interfaces/IResourceQueryHelperTT.md)&lt;`ClientResourceRequest`, `ClientResourceResponse`&gt;

### Constructors
#### ClientResourceQueryHelper
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/QueryHelpers/ClientResourceQueryHelper.cs#L30)
```csharp
public ClientResourceQueryHelper(IDatabaseContextFactory contextFactory, IGeoLocationService geoLocationService)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IDatabaseContextFactory`](../../../data/abstractions/IDatabaseContextFactory.md) | contextFactory |   |
| [`IGeoLocationService`](../../../sharedlibrarycore/interfaces/IGeoLocationService.md) | geoLocationService |   |

### Methods
#### QueryResource
```csharp
public virtual async Task<ResourceQueryHelperResult<ClientResourceResponse>> QueryResource(ClientResourceRequest query)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ClientResourceRequest` | query |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
