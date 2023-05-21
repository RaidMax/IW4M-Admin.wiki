# CommandProcessing `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Commands
  SharedLibraryCore.Commands.CommandProcessing[[CommandProcessing]]
  end
```

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `Task`&lt;[`Command`](../Command.md)&gt; | [`ValidateCommand`](#validatecommand)([`GameEvent`](../GameEvent.md) gameEvent, [`ApplicationConfiguration`](../configuration/ApplicationConfiguration.md) appConfig, [`CommandConfiguration`](../configuration/CommandConfiguration.md) commandConfig) |

## Details
### Constructors
#### CommandProcessing
```csharp
public CommandProcessing()
```

### Methods
#### ValidateCommand
```csharp
public static async Task<Command> ValidateCommand(GameEvent gameEvent, ApplicationConfiguration appConfig, CommandConfiguration commandConfig)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`GameEvent`](../GameEvent.md) | gameEvent |   |
| [`ApplicationConfiguration`](../configuration/ApplicationConfiguration.md) | appConfig |   |
| [`CommandConfiguration`](../configuration/CommandConfiguration.md) | commandConfig |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
