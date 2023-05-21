# TokenIdentifier `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Helpers
  SharedLibraryCore.Helpers.TokenIdentifier[[TokenIdentifier]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.ITokenIdentifier[[ITokenIdentifier]]
  class SharedLibraryCore.Interfaces.ITokenIdentifier interfaceStyle;
  end
SharedLibraryCore.Interfaces.ITokenIdentifier --> SharedLibraryCore.Helpers.TokenIdentifier
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `int` | [`ClientId`](#clientid) | `get, set` |
| `string` | [`Token`](#token) | `get, set` |

## Details
### Inheritance
 - [
`ITokenIdentifier`
](./sharedlibrarycoreinterfaces-ITokenIdentifier)

### Constructors
#### TokenIdentifier
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Client/Stats/EFACSnapshot.cs#L45)
```csharp
public TokenIdentifier()
```

### Properties
#### ClientId
```csharp
public int ClientId { get; set; }
```

#### Token
```csharp
public string Token { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
