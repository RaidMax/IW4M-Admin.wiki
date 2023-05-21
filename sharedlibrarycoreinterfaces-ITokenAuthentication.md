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
| `bool` | [`AuthorizeToken`](#authorizetoken)([`ITokenIdentifier`](./sharedlibrarycoreinterfaces-ITokenIdentifier) authInfo)<br>authorizes given token |
| [`TokenState`](./sharedlibrarycorehelpers-TokenState) | [`GenerateNextToken`](#generatenexttoken)([`ITokenIdentifier`](./sharedlibrarycoreinterfaces-ITokenIdentifier) authInfo)<br>generates and returns a token for the given network id |

## Details
### Methods
#### GenerateNextToken
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/API/Master/IMasterApi.cs#L43)
```csharp
public TokenState GenerateNextToken(ITokenIdentifier authInfo)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ITokenIdentifier`](./sharedlibrarycoreinterfaces-ITokenIdentifier) | authInfo | auth information for next token generation |

##### Summary
generates and returns a token for the given network id

##### Returns
4 character string token

#### AuthorizeToken
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/API/Master/IMasterApi.cs#L43)
```csharp
public bool AuthorizeToken(ITokenIdentifier authInfo)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ITokenIdentifier`](./sharedlibrarycoreinterfaces-ITokenIdentifier) | authInfo | auth information |

##### Summary
authorizes given token

##### Returns
true if token authorized successfully, false otherwise

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
