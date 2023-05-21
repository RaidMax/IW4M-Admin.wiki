# ITokenAuthentication `Public interface`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.ITokenAuthentication[[ITokenAuthentication]]
  class SharedLibraryCore.Interfaces.ITokenAuthentication interfaceStyle;
  end
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `bool` | [`AuthorizeToken`](#authorizetoken)([`ITokenIdentifier`](./ITokenIdentifier.md) authInfo)<br>authorizes given token |
| [`TokenState`](../helpers/TokenState.md) | [`GenerateNextToken`](#generatenexttoken)([`ITokenIdentifier`](./ITokenIdentifier.md) authInfo)<br>generates and returns a token for the given network id |

## Details
### Methods
#### GenerateNextToken
```csharp
public TokenState GenerateNextToken(ITokenIdentifier authInfo)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ITokenIdentifier`](./ITokenIdentifier.md) | authInfo | auth information for next token generation |

##### Summary
generates and returns a token for the given network id

##### Returns
4 character string token

#### AuthorizeToken
```csharp
public bool AuthorizeToken(ITokenIdentifier authInfo)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ITokenIdentifier`](./ITokenIdentifier.md) | authInfo | auth information |

##### Summary
authorizes given token

##### Returns
true if token authorized successfully, false otherwise

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
