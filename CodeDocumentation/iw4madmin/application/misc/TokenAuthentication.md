# TokenAuthentication `Internal class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Misc
  IW4MAdmin.Application.Misc.TokenAuthentication[[TokenAuthentication]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.ITokenAuthentication[[ITokenAuthentication]]
  class SharedLibraryCore.Interfaces.ITokenAuthentication interfaceStyle;
  end
SharedLibraryCore.Interfaces.ITokenAuthentication --> IW4MAdmin.Application.Misc.TokenAuthentication
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `bool` | [`AuthorizeToken`](#authorizetoken)([`ITokenIdentifier`](../../../sharedlibrarycore/interfaces/ITokenIdentifier.md) authInfo) |
| [`TokenState`](../../../sharedlibrarycore/helpers/TokenState.md) | [`GenerateNextToken`](#generatenexttoken)([`ITokenIdentifier`](../../../sharedlibrarycore/interfaces/ITokenIdentifier.md) authInfo) |

#### Internal Static methods
| Returns | Name |
| --- | --- |
| `bool` | [`<_generateToken>g__ValidCharacter|7_0`](#generatetokengvalidcharacter70)(`char` c) |

## Details
### Inheritance
 - [
`ITokenAuthentication`
](../../../sharedlibrarycore/interfaces/ITokenAuthentication.md)

### Constructors
#### TokenAuthentication
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/TokenAuthentication.cs#L17)
```csharp
public TokenAuthentication()
```

### Methods
#### AuthorizeToken
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/TokenAuthentication.cs#L24)
```csharp
public virtual bool AuthorizeToken(ITokenIdentifier authInfo)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ITokenIdentifier`](../../../sharedlibrarycore/interfaces/ITokenIdentifier.md) | authInfo |   |

#### GenerateNextToken
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/TokenAuthentication.cs#L37)
```csharp
public virtual TokenState GenerateNextToken(ITokenIdentifier authInfo)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ITokenIdentifier`](../../../sharedlibrarycore/interfaces/ITokenIdentifier.md) | authInfo |   |

#### <_generateToken>g__ValidCharacter|7_0
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/TokenAuthentication.cs#L78)
```csharp
internal static bool <_generateToken>g__ValidCharacter|7_0(char c)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `char` | c |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
