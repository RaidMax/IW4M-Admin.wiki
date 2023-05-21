# ConfigurationExtensions `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Configuration.Extensions
  SharedLibraryCore.Configuration.Extensions.ConfigurationExtensions[[ConfigurationExtensions]]
  end
```

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| (`string` Item1, `string` Item2)`[]` | [`TryGetRConPasswords`](#trygetrconpasswords)([`IRConParser`](./sharedlibrarycoreinterfaces-IRConParser) parser) |
| `void` | [`TrySetIpAddress`](#trysetipaddress)([`ServerConfiguration`](./sharedlibrarycoreconfiguration-ServerConfiguration) config) |

## Details
### Methods
#### TrySetIpAddress
```csharp
public static void TrySetIpAddress(ServerConfiguration config)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ServerConfiguration`](./sharedlibrarycoreconfiguration-ServerConfiguration) | config |   |

#### TryGetRConPasswords
```csharp
public static (string Item1, string Item2) TryGetRConPasswords(IRConParser parser)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IRConParser`](./sharedlibrarycoreinterfaces-IRConParser) | parser |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
