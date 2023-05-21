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
| `Task` | [`ExecuteAsync`](#executeasync)([`GameEvent`](./sharedlibrarycore-GameEvent) e) |

## Details
### Summary
generic script command implementation

### Inheritance
 - [
`Command`
](./sharedlibrarycore-Command)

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
| `IEnumerable`&lt;[`CommandArgument`](./sharedlibrarycorecommands-CommandArgument)&gt; | args |   |
| `Func`&lt;[`GameEvent`](./sharedlibrarycore-GameEvent), `Task`&gt; | executeAction |   |
| [`CommandConfiguration`](./sharedlibrarycoreconfiguration-CommandConfiguration) | config |   |
| [`ITranslationLookup`](./sharedlibrarycoreinterfaces-ITranslationLookup) | layout |   |
| `ILogger`&lt;[`ScriptCommand`](iw4madminapplicationpluginscript-ScriptCommand)&gt; | logger |   |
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
| [`GameEvent`](./sharedlibrarycore-GameEvent) | e |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
