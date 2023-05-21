# IScriptCommandFactory `Public interface`

## Description
defines capabilities of script command factory

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IScriptCommandFactory[[IScriptCommandFactory]]
  class SharedLibraryCore.Interfaces.IScriptCommandFactory interfaceStyle;
  end
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| [`IManagerCommand`](./sharedlibrarycoreinterfaces-IManagerCommand) | [`CreateScriptCommand`](#createscriptcommand)(`string` name, `string` alias, `string` description, `string` permission, `bool` isTargetRequired, `IEnumerable`&lt;[`CommandArgument`](./sharedlibrarycorecommands-CommandArgument)&gt; args, `Func`&lt;[`GameEvent`](./sharedlibrarycore-GameEvent), `Task`&gt; executeAction, `IEnumerable`&lt;`Game`&gt; supportedGames) |

## Details
### Summary
defines capabilities of script command factory

### Methods
#### CreateScriptCommand
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/API/Master/ApiServer.cs#L27)
```csharp
public IManagerCommand CreateScriptCommand(string name, string alias, string description, string permission, bool isTargetRequired, IEnumerable<CommandArgument> args, Func<GameEvent, Task> executeAction, IEnumerable<Game> supportedGames)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | name |   |
| `string` | alias |   |
| `string` | description |   |
| `string` | permission |   |
| `bool` | isTargetRequired |   |
| `IEnumerable`&lt;[`CommandArgument`](./sharedlibrarycorecommands-CommandArgument)&gt; | args |   |
| `Func`&lt;[`GameEvent`](./sharedlibrarycore-GameEvent), `Task`&gt; | executeAction |   |
| `IEnumerable`&lt;`Game`&gt; | supportedGames |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
