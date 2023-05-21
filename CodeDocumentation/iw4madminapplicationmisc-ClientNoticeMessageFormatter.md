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
| `string` | [`BuildFormattedMessage`](#buildformattedmessage)([`IRConParserConfiguration`](./sharedlibrarycoreinterfaces-IRConParserConfiguration) config, [`EFPenalty`](./datamodels-EFPenalty) currentPenalty, [`EFPenalty`](./datamodels-EFPenalty) originalPenalty) |

## Details
### Summary
implementation of IClientNoticeMessageFormatter

### Inheritance
 - [
`IClientNoticeMessageFormatter`
](./sharedlibrarycoreinterfaces-IClientNoticeMessageFormatter)

### Constructors
#### ClientNoticeMessageFormatter
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/PartialEntities/EFClient.cs#L115)
```csharp
public ClientNoticeMessageFormatter(ITranslationLookup transLookup, ApplicationConfiguration appConfig)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ITranslationLookup`](./sharedlibrarycoreinterfaces-ITranslationLookup) | transLookup |   |
| [`ApplicationConfiguration`](./sharedlibrarycoreconfiguration-ApplicationConfiguration) | appConfig |   |

### Methods
#### BuildFormattedMessage
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/PartialEntities/EFClient.cs#L117)
```csharp
public virtual string BuildFormattedMessage(IRConParserConfiguration config, EFPenalty currentPenalty, EFPenalty originalPenalty)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IRConParserConfiguration`](./sharedlibrarycoreinterfaces-IRConParserConfiguration) | config |   |
| [`EFPenalty`](./datamodels-EFPenalty) | currentPenalty |   |
| [`EFPenalty`](./datamodels-EFPenalty) | originalPenalty |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
