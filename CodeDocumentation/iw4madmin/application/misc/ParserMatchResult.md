# ParserMatchResult `Public class`

## Description
implementation of the IMatchResult
            used to hold matching results

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Misc
  IW4MAdmin.Application.Misc.ParserMatchResult[[ParserMatchResult]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IMatchResult[[IMatchResult]]
  class SharedLibraryCore.Interfaces.IMatchResult interfaceStyle;
  end
SharedLibraryCore.Interfaces.IMatchResult --> IW4MAdmin.Application.Misc.ParserMatchResult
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
implementation of the IMatchResult
            used to hold matching results

### Inheritance
 - [
`IMatchResult`
](../../../sharedlibrarycore/interfaces/IMatchResult.md)

### Constructors
#### ParserMatchResult
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFChangeHistory.cs#L26)
```csharp
public ParserMatchResult()
```

### Properties
#### Values
```csharp
public virtual string Values { get; set; }
```
##### Summary
array of matched pattern groups

#### Success
```csharp
public virtual bool Success { get; set; }
```
##### Summary
indicates if the match succeeded

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
