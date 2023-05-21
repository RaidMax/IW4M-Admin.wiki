# IResourceQueryHelper&lt; QueryType,  ResultType&gt; `Public interface`

## Description
defines the capabilities of a resource queryier

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IResourceQueryHelper_2[[IResourceQueryHelper< QueryType,ResultType >]]
  class SharedLibraryCore.Interfaces.IResourceQueryHelper_2 interfaceStyle;

  end
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task`&lt;[`ResourceQueryHelperResult`](./sharedlibrarycorehelpers-ResourceQueryHelperResultT)&lt;`ResultType`&gt;&gt; | [`QueryResource`](#queryresource)(`QueryType` query) |

## Details
### Summary
defines the capabilities of a resource queryier

### Generic types
| Type | Description | Constraints |
| --- | --- | --- |
| `QueryType` | Type of query |  |
| `ResultType` | Type of result |  |

### Methods
#### QueryResource
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/API/Master/ApiServer.cs#L25)
```csharp
public Task<ResourceQueryHelperResult<ResultType>> QueryResource(QueryType query)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `QueryType` | query |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
