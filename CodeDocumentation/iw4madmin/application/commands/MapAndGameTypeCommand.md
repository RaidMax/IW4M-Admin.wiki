# MapAndGameTypeCommand `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Commands
  IW4MAdmin.Application.Commands.MapAndGameTypeCommand[[MapAndGameTypeCommand]]
  end
  subgraph SharedLibraryCore
  SharedLibraryCore.Command[[Command]]
  class SharedLibraryCore.Command abstractStyle;
  end
SharedLibraryCore.Command --> IW4MAdmin.Application.Commands.MapAndGameTypeCommand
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
#### MapAndGameTypeCommand
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Commands/MapAndGameTypeCommand.cs#L22)
```csharp
public MapAndGameTypeCommand(ILogger<MapAndGameTypeCommand> logger, CommandConfiguration config, DefaultSettings defaultSettings, ITranslationLookup layout)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ILogger`&lt;[`MapAndGameTypeCommand`](iw4madmin/application/commands/MapAndGameTypeCommand.md)&gt; | logger |   |
| [`CommandConfiguration`](../../../sharedlibrarycore/configuration/CommandConfiguration.md) | config |   |
| [`DefaultSettings`](../../../sharedlibrarycore/configuration/DefaultSettings.md) | defaultSettings |   |
| [`ITranslationLookup`](../../../sharedlibrarycore/interfaces/ITranslationLookup.md) | layout |   |

### Methods
#### ExecuteAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Server/EFServer.cs#L20)
```csharp
public override async Task ExecuteAsync(GameEvent gameEvent)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`GameEvent`](../../../sharedlibrarycore/GameEvent.md) | gameEvent |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
