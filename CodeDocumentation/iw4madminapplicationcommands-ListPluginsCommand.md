# ListPluginsCommand `Public class`

## Description
Lists the loaded plugins

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Commands
  IW4MAdmin.Application.Commands.ListPluginsCommand[[ListPluginsCommand]]
  end
  subgraph SharedLibraryCore
  SharedLibraryCore.Command[[Command]]
  class SharedLibraryCore.Command abstractStyle;
  end
SharedLibraryCore.Command --> IW4MAdmin.Application.Commands.ListPluginsCommand
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task` | [`ExecuteAsync`](#executeasync)([`GameEvent`](./sharedlibrarycore-GameEvent) gameEvent) |

## Details
### Summary
Lists the loaded plugins

### Inheritance
 - [
`Command`
](./sharedlibrarycore-Command)

### Constructors
#### ListPluginsCommand
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Interfaces/IModularAssembly.cs#L10)
```csharp
public ListPluginsCommand(CommandConfiguration config, ITranslationLookup translationLookup, IEnumerable<IPlugin> plugins)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`CommandConfiguration`](./sharedlibrarycoreconfiguration-CommandConfiguration) | config |   |
| [`ITranslationLookup`](./sharedlibrarycoreinterfaces-ITranslationLookup) | translationLookup |   |
| `IEnumerable`&lt;[`IPlugin`](./sharedlibrarycoreinterfaces-IPlugin)&gt; | plugins |   |

### Methods
#### ExecuteAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Commands/ListPluginsCommand.cs#L30)
```csharp
public override Task ExecuteAsync(GameEvent gameEvent)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`GameEvent`](./sharedlibrarycore-GameEvent) | gameEvent |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
