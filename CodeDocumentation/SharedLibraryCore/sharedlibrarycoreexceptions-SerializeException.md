# SerializeException `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Exceptions
  SharedLibraryCore.Exceptions.SerializeException[[SerializeException]]
  end
  subgraph System
System.Exception[[Exception]]
  end
System.Exception --> SharedLibraryCore.Exceptions.SerializeException
```

## Details
### Inheritance
 - `Exception`

### Constructors
#### SerializeException
```csharp
public SerializeException(string msg)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | msg |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
