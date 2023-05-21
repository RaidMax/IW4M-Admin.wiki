# ITokenIdentifier `Public interface`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.ITokenIdentifier[[ITokenIdentifier]]
  class SharedLibraryCore.Interfaces.ITokenIdentifier interfaceStyle;
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `int` | [`ClientId`](#clientid) | `get` |
| `string` | [`Token`](#token) | `get` |

## Details
### Properties
#### ClientId
```csharp
public int ClientId { get; }
```

#### Token
```csharp
public string Token { get; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
