# ScriptCommand `Public class`

## Description
generic script command implementation

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Plugin.Script
  IW4MAdmin.Application.Plugin.Script.ScriptCommand[[ScriptCommand]]
  end
  subgraph SharedLibraryCore
  SharedLibraryCore.Command[[Command]]
  class SharedLibraryCore.Command abstractStyle;
  end
SharedLibraryCore.Command --> IW4MAdmin.Application.Plugin.Script.ScriptCommand
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task` | [`ExecuteAsync`](#executeasync)([`GameEvent`](../../../../sharedlibrarycore/GameEvent.md) e) |

## Details
### Summary
generic script command implementation

### Inheritance
 - [
`Command`
](../../../../sharedlibrarycore/Command.md)

### Constructors
#### ScriptCommand
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptCommand.cs#L28)
```csharp
public ScriptCommand(string name, string alias, string description, bool isTargetRequired, Permission permission, IEnumerable<CommandArgument> args, Func<GameEvent, Task> executeAction, CommandConfiguration config, ITranslationLookup layout, ILogger<ScriptCommand> logger, IEnumerable<Game> supportedGames)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | name |   |
| `string` | alias |   |
| `string` | description |   |
| `bool` | isTargetRequired |   |
| `Permission` | permission |   |
| `IEnumerable`&lt;[`CommandArgument`](../../../../sharedlibrarycore/commands/CommandArgument.md)&gt; | args |   |
| `Func`&lt;[`GameEvent`](../../../../sharedlibrarycore/GameEvent.md), `Task`&gt; | executeAction |   |
| [`CommandConfiguration`](../../../../sharedlibrarycore/configuration/CommandConfiguration.md) | config |   |
| [`ITranslationLookup`](../../../../sharedlibrarycore/interfaces/ITranslationLookup.md) | layout |   |
| `ILogger`&lt;[`ScriptCommand`](iw4madmin/application/plugin/script/ScriptCommand.md)&gt; | logger |   |
| `IEnumerable`&lt;`Game`&gt; | supportedGames |   |

### Methods
#### ExecuteAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Utilities.cs#L1179)
```csharp
public override async Task ExecuteAsync(GameEvent e)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`GameEvent`](../../../../sharedlibrarycore/GameEvent.md) | e |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
