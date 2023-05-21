# NetworkException `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Exceptions
  SharedLibraryCore.Exceptions.NetworkException[[NetworkException]]
  SharedLibraryCore.Exceptions.ServerException[[ServerException]]
  end
SharedLibraryCore.Exceptions.ServerException --> SharedLibraryCore.Exceptions.NetworkException
```

## Details
### Inheritance
 - [
`ServerException`
](./sharedlibrarycoreexceptions-ServerException)

### Constructors
#### NetworkException [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Exceptions/NetworkException.cs#L7)
```csharp
public NetworkException(string msg)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | msg |   |

#### NetworkException [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Exceptions/NetworkException.cs#L11)
```csharp
public NetworkException(string msg, Socket s)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | msg |   |
| `Socket` | s |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
