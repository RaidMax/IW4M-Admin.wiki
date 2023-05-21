# ResourceQueryHelperResult&lt;QueryResultType&gt; `Public class`

## Description
generic class for passing information about a resource query

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Helpers
  SharedLibraryCore.Helpers.ResourceQueryHelperResult_1[[ResourceQueryHelperResult< QueryResultType >]]

  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `IEnumerable`&lt;`QueryResultType`&gt; | [`Results`](#results)<br>collection of results | `get, set` |
| `int` | [`RetrievedResultCount`](#retrievedresultcount)<br>indicates the total number of results retrieved | `get, set` |
| `long` | [`TotalResultCount`](#totalresultcount)<br>indicates the total number of results found | `get, set` |

## Details
### Summary
generic class for passing information about a resource query

### Generic types
| Type | Description | Constraints |
| --- | --- | --- |
| `QueryResultType` | Type of query result |  |

### Constructors
#### ResourceQueryHelperResult
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/ApplicationManager.cs#L245)
```csharp
public ResourceQueryHelperResult()
```

### Properties
#### TotalResultCount
```csharp
public long TotalResultCount { get; set; }
```
##### Summary
indicates the total number of results found

#### RetrievedResultCount
```csharp
public int RetrievedResultCount { get; set; }
```
##### Summary
indicates the total number of results retrieved

#### Results
```csharp
public IEnumerable<QueryResultType> Results { get; set; }
```
##### Summary
collection of results

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
