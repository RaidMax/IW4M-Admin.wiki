# IMatchResult `Public interface`

## Description
represents a pattern match result

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IMatchResult[[IMatchResult]]
  class SharedLibraryCore.Interfaces.IMatchResult interfaceStyle;
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `bool` | [`Success`](#success)<br>indicates if the match succeeded | `get, set` |
| `string``[]` | [`Values`](#values)<br>array of matched pattern groups | `get, set` |

## Details
### Summary
represents a pattern match result

### Properties
#### Values
```csharp
public string Values { get; set; }
```
##### Summary
array of matched pattern groups

#### Success
```csharp
public bool Success { get; set; }
```
##### Summary
indicates if the match succeeded

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
