# ScriptCommandFactory `Public class`

## Description
implementation of IScriptCommandFactory

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Factories
  IW4MAdmin.Application.Factories.ScriptCommandFactory[[ScriptCommandFactory]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IScriptCommandFactory[[IScriptCommandFactory]]
  class SharedLibraryCore.Interfaces.IScriptCommandFactory interfaceStyle;
  end
SharedLibraryCore.Interfaces.IScriptCommandFactory --> IW4MAdmin.Application.Factories.ScriptCommandFactory
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| [`IManagerCommand`](../../../sharedlibrarycore/interfaces/IManagerCommand.md) | [`CreateScriptCommand`](#createscriptcommand)(`string` name, `string` alias, `string` description, `string` permission, `bool` isTargetRequired, `IEnumerable`&lt;[`CommandArgument`](../../../sharedlibrarycore/commands/CommandArgument.md)&gt; args, `Func`&lt;[`GameEvent`](../../../sharedlibrarycore/GameEvent.md), `Task`&gt; executeAction, `IEnumerable`&lt;`Game`&gt; supportedGames) |

## Details
### Summary
implementation of IScriptCommandFactory

### Inheritance
 - [
`IScriptCommandFactory`
](../../../sharedlibrarycore/interfaces/IScriptCommandFactory.md)

### Constructors
#### ScriptCommandFactory
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Factories/ScriptCommandFactory.cs#L25)
```csharp
public ScriptCommandFactory(CommandConfiguration config, ITranslationLookup transLookup, IServiceProvider serviceProvider)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`CommandConfiguration`](../../../sharedlibrarycore/configuration/CommandConfiguration.md) | config |   |
| [`ITranslationLookup`](../../../sharedlibrarycore/interfaces/ITranslationLookup.md) | transLookup |   |
| `IServiceProvider` | serviceProvider |   |

### Methods
#### CreateScriptCommand
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Factories/ScriptCommandFactory.cs#L35)
```csharp
public virtual IManagerCommand CreateScriptCommand(string name, string alias, string description, string permission, bool isTargetRequired, IEnumerable<CommandArgument> args, Func<GameEvent, Task> executeAction, IEnumerable<Game> supportedGames)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | name |   |
| `string` | alias |   |
| `string` | description |   |
| `string` | permission |   |
| `bool` | isTargetRequired |   |
| `IEnumerable`&lt;[`CommandArgument`](../../../sharedlibrarycore/commands/CommandArgument.md)&gt; | args |   |
| `Func`&lt;[`GameEvent`](../../../sharedlibrarycore/GameEvent.md), `Task`&gt; | executeAction |   |
| `IEnumerable`&lt;`Game`&gt; | supportedGames |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
