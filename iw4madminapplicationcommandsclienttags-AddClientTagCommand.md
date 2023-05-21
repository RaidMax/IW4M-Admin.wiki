# AddClientTagCommand `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Commands.ClientTags
  IW4MAdmin.Application.Commands.ClientTags.AddClientTagCommand[[AddClientTagCommand]]
  end
  subgraph SharedLibraryCore
  SharedLibraryCore.Command[[Command]]
  class SharedLibraryCore.Command abstractStyle;
  end
SharedLibraryCore.Command --> IW4MAdmin.Application.Commands.ClientTags.AddClientTagCommand
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task` | [`ExecuteAsync`](#executeasync)([`GameEvent`](./sharedlibrarycore-GameEvent) gameEvent) |

## Details
### Inheritance
 - [
`Command`
](./sharedlibrarycore-Command)

### Constructors
#### AddClientTagCommand
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Commands/ClientTags/AddClientTagCommand.cs#L20)
```csharp
public AddClientTagCommand(ILogger<AddClientTagCommand> commandLogger, CommandConfiguration config, ITranslationLookup layout, IMetaServiceV2 metaService)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ILogger`&lt;[`AddClientTagCommand`](iw4madminapplicationcommandsclienttags-AddClientTagCommand)&gt; | commandLogger |   |
| [`CommandConfiguration`](./sharedlibrarycoreconfiguration-CommandConfiguration) | config |   |
| [`ITranslationLookup`](./sharedlibrarycoreinterfaces-ITranslationLookup) | layout |   |
| [`IMetaServiceV2`](./sharedlibrarycoreinterfaces-IMetaServiceV2) | metaService |   |

### Methods
#### ExecuteAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Server/EFServerSnapshot.cs#L34)
```csharp
public override async Task ExecuteAsync(GameEvent gameEvent)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`GameEvent`](./sharedlibrarycore-GameEvent) | gameEvent |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
