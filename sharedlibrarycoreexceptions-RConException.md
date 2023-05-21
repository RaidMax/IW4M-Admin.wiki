# RConException `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Exceptions
  SharedLibraryCore.Exceptions.RConException[[RConException]]
  end
  subgraph System
System.Exception[[Exception]]
  end
System.Exception --> SharedLibraryCore.Exceptions.RConException
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `bool` | [`IsOperationCancelled`](#isoperationcancelled) | `get` |

## Details
### Inheritance
 - `Exception`

### Constructors
#### RConException [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Exceptions/RConException.cs#L9)
```csharp
public RConException(string message)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | message |   |

#### RConException [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Exceptions/RConException.cs#L13)
```csharp
public RConException(string message, bool isOperationCancelled)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | message |   |
| `bool` | isOperationCancelled |   |

### Properties
#### IsOperationCancelled
```csharp
public bool IsOperationCancelled { get; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
