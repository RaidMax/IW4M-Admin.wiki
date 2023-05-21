# DatabaseException `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Exceptions
  SharedLibraryCore.Exceptions.DatabaseException[[DatabaseException]]
  end
  subgraph System
System.Exception[[Exception]]
  end
System.Exception --> SharedLibraryCore.Exceptions.DatabaseException
```

## Details
### Inheritance
 - `Exception`

### Constructors
#### DatabaseException
```csharp
public DatabaseException(string msg)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | msg |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
