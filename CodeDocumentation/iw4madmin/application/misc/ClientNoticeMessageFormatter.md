# ClientNoticeMessageFormatter `Public class`

## Description
implementation of IClientNoticeMessageFormatter

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Misc
  IW4MAdmin.Application.Misc.ClientNoticeMessageFormatter[[ClientNoticeMessageFormatter]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IClientNoticeMessageFormatter[[IClientNoticeMessageFormatter]]
  class SharedLibraryCore.Interfaces.IClientNoticeMessageFormatter interfaceStyle;
  end
SharedLibraryCore.Interfaces.IClientNoticeMessageFormatter --> IW4MAdmin.Application.Misc.ClientNoticeMessageFormatter
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `string` | [`BuildFormattedMessage`](#buildformattedmessage)([`IRConParserConfiguration`](../../../sharedlibrarycore/interfaces/IRConParserConfiguration.md) config, [`EFPenalty`](../../../data/models/EFPenalty.md) currentPenalty, [`EFPenalty`](../../../data/models/EFPenalty.md) originalPenalty) |

## Details
### Summary
implementation of IClientNoticeMessageFormatter

### Inheritance
 - [
`IClientNoticeMessageFormatter`
](../../../sharedlibrarycore/interfaces/IClientNoticeMessageFormatter.md)

### Constructors
#### ClientNoticeMessageFormatter
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/ClientNoticeMessageFormatter.cs#L20)
```csharp
public ClientNoticeMessageFormatter(ITranslationLookup transLookup, ApplicationConfiguration appConfig)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ITranslationLookup`](../../../sharedlibrarycore/interfaces/ITranslationLookup.md) | transLookup |   |
| [`ApplicationConfiguration`](../../../sharedlibrarycore/configuration/ApplicationConfiguration.md) | appConfig |   |

### Methods
#### BuildFormattedMessage
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/ClientNoticeMessageFormatter.cs#L27)
```csharp
public virtual string BuildFormattedMessage(IRConParserConfiguration config, EFPenalty currentPenalty, EFPenalty originalPenalty)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IRConParserConfiguration`](../../../sharedlibrarycore/interfaces/IRConParserConfiguration.md) | config |   |
| [`EFPenalty`](../../../data/models/EFPenalty.md) | currentPenalty |   |
| [`EFPenalty`](../../../data/models/EFPenalty.md) | originalPenalty |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
