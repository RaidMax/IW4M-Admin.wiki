# WhoAmICommand `Public class`

## Description
Prints client information

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Commands
  IW4MAdmin.Application.Commands.WhoAmICommand[[WhoAmICommand]]
  end
  subgraph SharedLibraryCore
  SharedLibraryCore.Command[[Command]]
  class SharedLibraryCore.Command abstractStyle;
  end
SharedLibraryCore.Command --> IW4MAdmin.Application.Commands.WhoAmICommand
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task` | [`ExecuteAsync`](#executeasync)([`GameEvent`](../../../sharedlibrarycore/GameEvent.md) gameEvent) |

## Details
### Summary
Prints client information

### Inheritance
 - [
`Command`
](../../../sharedlibrarycore/Command.md)

### Constructors
#### WhoAmICommand
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Commands/WhoAmICommand.cs#L14)
```csharp
public WhoAmICommand(CommandConfiguration config, ITranslationLookup translationLookup)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`CommandConfiguration`](../../../sharedlibrarycore/configuration/CommandConfiguration.md) | config |   |
| [`ITranslationLookup`](../../../sharedlibrarycore/interfaces/ITranslationLookup.md) | translationLookup |   |

### Methods
#### ExecuteAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Commands/WhoAmICommand.cs#L25)
```csharp
public override Task ExecuteAsync(GameEvent gameEvent)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`GameEvent`](../../../sharedlibrarycore/GameEvent.md) | gameEvent |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
