# Hashing `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Helpers
  SharedLibraryCore.Helpers.Hashing[[Hashing]]
  end
```

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `string``[]` | [`Hash`](#hash)(`string` password, `string` saltStr)<br>Generate password hash and salt |

## Details
### Constructors
#### Hashing
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IW4MServer.cs#L16707566)
```csharp
public Hashing()
```

### Methods
#### Hash
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Helpers/Hashing.cs#L14)
```csharp
public static string Hash(string password, string saltStr)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | password | plaintext password |
| `string` | saltStr | salt of password |

##### Summary
Generate password hash and salt

##### Returns


*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
