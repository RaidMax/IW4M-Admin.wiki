# ExecuteRConCommand `Public class`

## Description
Executes RCon command

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Commands
  SharedLibraryCore.Commands.ExecuteRConCommand[[ExecuteRConCommand]]
  end
  subgraph SharedLibraryCore
  SharedLibraryCore.Command[[Command]]
  class SharedLibraryCore.Command abstractStyle;
  end
SharedLibraryCore.Command --> SharedLibraryCore.Commands.ExecuteRConCommand
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task` | [`ExecuteAsync`](#executeasync)([`GameEvent`](../GameEvent.md) E) |

## Details
### Summary
Executes RCon command

### Inheritance
 - [
`Command`
](../Command.md)

### Constructors
#### ExecuteRConCommand
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Commands/NativeCommands.cs#L927)
```csharp
public ExecuteRConCommand(CommandConfiguration config, ITranslationLookup translationLookup)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`CommandConfiguration`](../configuration/CommandConfiguration.md) | config |   |
| [`ITranslationLookup`](../interfaces/ITranslationLookup.md) | translationLookup |   |

### Methods
#### ExecuteAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Migrations/MySql/20181125193243_MakeClientIPNullable.cs#L76)
```csharp
public override async Task ExecuteAsync(GameEvent E)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`GameEvent`](../GameEvent.md) | E |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
