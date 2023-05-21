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
| (`string` Item1, `string` Item2)`[]` | [`TryGetRConPasswords`](#trygetrconpasswords)([`IRConParser`](../../interfaces/IRConParser.md) parser) |
| `void` | [`TrySetIpAddress`](#trysetipaddress)([`ServerConfiguration`](../ServerConfiguration.md) config) |

## Details
### Methods
#### TrySetIpAddress
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Configuration/Extensions/ConfigurationExtensions.cs#L17)
```csharp
public static void TrySetIpAddress(ServerConfiguration config)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ServerConfiguration`](../ServerConfiguration.md) | config |   |

#### TryGetRConPasswords
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Configuration/Extensions/ConfigurationExtensions.cs#L42)
```csharp
public static (string Item1, string Item2) TryGetRConPasswords(IRConParser parser)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IRConParser`](../../interfaces/IRConParser.md) | parser |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
