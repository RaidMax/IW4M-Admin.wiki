# MemoryUsageCommand `Public class`

## Description
Prints the amount of memory IW4MAdmin is using

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Commands
  SharedLibraryCore.Commands.MemoryUsageCommand[[MemoryUsageCommand]]
  end
  subgraph SharedLibraryCore
  SharedLibraryCore.Command[[Command]]
  class SharedLibraryCore.Command abstractStyle;
  end
SharedLibraryCore.Command --> SharedLibraryCore.Commands.MemoryUsageCommand
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task` | [`ExecuteAsync`](#executeasync)([`GameEvent`](../GameEvent.md) E) |

## Details
### Summary
Prints the amount of memory IW4MAdmin is using

### Inheritance
 - [
`Command`
](../Command.md)

### Constructors
#### MemoryUsageCommand
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Commands/NativeCommands.cs#L610)
```csharp
public MemoryUsageCommand(CommandConfiguration config, ITranslationLookup translationLookup)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`CommandConfiguration`](../configuration/CommandConfiguration.md) | config |   |
| [`ITranslationLookup`](../interfaces/ITranslationLookup.md) | translationLookup |   |

### Methods
#### ExecuteAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Commands/NativeCommands.cs#L621)
```csharp
public override Task ExecuteAsync(GameEvent E)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`GameEvent`](../GameEvent.md) | E |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
