# IClientNoticeMessageFormatter `Public interface`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IClientNoticeMessageFormatter[[IClientNoticeMessageFormatter]]
  class SharedLibraryCore.Interfaces.IClientNoticeMessageFormatter interfaceStyle;
  end
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `string` | [`BuildFormattedMessage`](#buildformattedmessage)([`IRConParserConfiguration`](./IRConParserConfiguration.md) config, [`EFPenalty`](../../data/models/EFPenalty.md) currentPenalty, [`EFPenalty`](../../data/models/EFPenalty.md) originalPenalty)<br>builds a game formatted notice message |

## Details
### Methods
#### BuildFormattedMessage
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/MiddlewareActionHandler.cs#L15)
```csharp
public string BuildFormattedMessage(IRConParserConfiguration config, EFPenalty currentPenalty, EFPenalty originalPenalty)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IRConParserConfiguration`](./IRConParserConfiguration.md) | config | RCon parser config |
| [`EFPenalty`](../../data/models/EFPenalty.md) | currentPenalty | current penalty the message is for |
| [`EFPenalty`](../../data/models/EFPenalty.md) | originalPenalty | previous penalty the current penalty relates to |

##### Summary
builds a game formatted notice message

##### Returns


*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
