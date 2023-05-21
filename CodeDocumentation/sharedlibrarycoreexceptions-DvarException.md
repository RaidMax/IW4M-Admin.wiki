# DvarException `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Exceptions
  SharedLibraryCore.Exceptions.DvarException[[DvarException]]
  SharedLibraryCore.Exceptions.ServerException[[ServerException]]
  end
SharedLibraryCore.Exceptions.ServerException --> SharedLibraryCore.Exceptions.DvarException
```

## Details
### Inheritance
 - [
`ServerException`
](./sharedlibrarycoreexceptions-ServerException)

### Constructors
#### DvarException
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Exceptions/DvarException.cs#L5)
```csharp
public DvarException(string msg)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | msg |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
