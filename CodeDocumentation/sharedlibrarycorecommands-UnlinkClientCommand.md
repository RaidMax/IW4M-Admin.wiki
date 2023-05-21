# UnlinkClientCommand `Public class`

## Description
Provides a way for administrators to "unlink" linked accounts
                This problem is common in IW4x where the client identifier is a file
                that is commonly transmitted when uploading and sharing the game files
                This command creates a new link and assigns the guid, and all aliases with the current IP
                associated to the provided client ID to the new link

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Commands
  SharedLibraryCore.Commands.UnlinkClientCommand[[UnlinkClientCommand]]
  end
  subgraph SharedLibraryCore
  SharedLibraryCore.Command[[Command]]
  class SharedLibraryCore.Command abstractStyle;
  end
SharedLibraryCore.Command --> SharedLibraryCore.Commands.UnlinkClientCommand
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task` | [`ExecuteAsync`](#executeasync)([`GameEvent`](./sharedlibrarycore-GameEvent) E) |

## Details
### Summary
Provides a way for administrators to "unlink" linked accounts
                This problem is common in IW4x where the client identifier is a file
                that is commonly transmitted when uploading and sharing the game files
                This command creates a new link and assigns the guid, and all aliases with the current IP
                associated to the provided client ID to the new link

### Inheritance
 - [
`Command`
](./sharedlibrarycore-Command)

### Constructors
#### UnlinkClientCommand
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Commands/UnlinkClientCommand.cs#L17)
```csharp
public UnlinkClientCommand(CommandConfiguration config, ITranslationLookup lookup)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`CommandConfiguration`](./sharedlibrarycoreconfiguration-CommandConfiguration) | config |   |
| [`ITranslationLookup`](./sharedlibrarycoreinterfaces-ITranslationLookup) | lookup |   |

### Methods
#### ExecuteAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Migrations/MySql/20190615145212_AddAvgRecoilOffset.Designer.cs#L16)
```csharp
public override async Task ExecuteAsync(GameEvent E)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`GameEvent`](./sharedlibrarycore-GameEvent) | E |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
