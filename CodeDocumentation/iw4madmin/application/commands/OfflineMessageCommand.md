# OfflineMessageCommand `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Commands
  IW4MAdmin.Application.Commands.OfflineMessageCommand[[OfflineMessageCommand]]
  end
  subgraph SharedLibraryCore
  SharedLibraryCore.Command[[Command]]
  class SharedLibraryCore.Command abstractStyle;
  end
SharedLibraryCore.Command --> IW4MAdmin.Application.Commands.OfflineMessageCommand
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task` | [`ExecuteAsync`](#executeasync)([`GameEvent`](../../../sharedlibrarycore/GameEvent.md) gameEvent) |

## Details
### Inheritance
 - [
`Command`
](../../../sharedlibrarycore/Command.md)

### Constructors
#### OfflineMessageCommand
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Commands/OfflineMessageCommand.cs#L16707566)
```csharp
public OfflineMessageCommand(CommandConfiguration config, ITranslationLookup layout, IDatabaseContextFactory contextFactory, ILogger<IDatabaseContextFactory> logger, IAlertManager alertManager)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`CommandConfiguration`](../../../sharedlibrarycore/configuration/CommandConfiguration.md) | config |   |
| [`ITranslationLookup`](../../../sharedlibrarycore/interfaces/ITranslationLookup.md) | layout |   |
| [`IDatabaseContextFactory`](../../../data/abstractions/IDatabaseContextFactory.md) | contextFactory |   |
| `ILogger`&lt;[`IDatabaseContextFactory`](../../../data/abstractions/IDatabaseContextFactory.md)&gt; | logger |   |
| [`IAlertManager`](../../../sharedlibrarycore/interfaces/IAlertManager.md) | alertManager |   |

### Methods
#### ExecuteAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Server/EFServerSnapshot.cs#L11)
```csharp
public override async Task ExecuteAsync(GameEvent gameEvent)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`GameEvent`](../../../sharedlibrarycore/GameEvent.md) | gameEvent |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
