# RestartCommand `Public class`

## Description
Restarts IW4MAdmin

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Commands
  SharedLibraryCore.Commands.RestartCommand[[RestartCommand]]
  end
  subgraph SharedLibraryCore
  SharedLibraryCore.Command[[Command]]
  class SharedLibraryCore.Command abstractStyle;
  end
SharedLibraryCore.Command --> SharedLibraryCore.Commands.RestartCommand
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task` | [`ExecuteAsync`](#executeasync)([`GameEvent`](../GameEvent.md) gameEvent) |

## Details
### Summary
Restarts IW4MAdmin

### Inheritance
 - [
`Command`
](../Command.md)

### Constructors
#### RestartCommand
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Commands/NativeCommands.cs#L47)
```csharp
public RestartCommand(CommandConfiguration config, ITranslationLookup translationLookup)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`CommandConfiguration`](../configuration/CommandConfiguration.md) | config |   |
| [`ITranslationLookup`](../interfaces/ITranslationLookup.md) | translationLookup |   |

### Methods
#### ExecuteAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Migrations/MySql/20180907020706_AddVision.Designer.cs#L16)
```csharp
public override async Task ExecuteAsync(GameEvent gameEvent)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`GameEvent`](../GameEvent.md) | gameEvent |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
