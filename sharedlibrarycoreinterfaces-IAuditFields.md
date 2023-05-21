# IAuditFields `Public interface`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IAuditFields[[IAuditFields]]
  class SharedLibraryCore.Interfaces.IAuditFields interfaceStyle;
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `DateTime` | [`CreatedDateTime`](#createddatetime) | `get, set` |

## Details
### Properties
#### CreatedDateTime
```csharp
public DateTime CreatedDateTime { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
