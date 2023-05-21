# CommandException `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Exceptions
  SharedLibraryCore.Exceptions.CommandException[[CommandException]]
  SharedLibraryCore.Exceptions.ServerException[[ServerException]]
  end
SharedLibraryCore.Exceptions.ServerException --> SharedLibraryCore.Exceptions.CommandException
```

## Details
### Inheritance
 - [
`ServerException`
](./sharedlibrarycoreexceptions-ServerException)

### Constructors
#### CommandException
```csharp
public CommandException(string msg)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | msg |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
