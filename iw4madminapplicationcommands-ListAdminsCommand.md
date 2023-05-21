# ListAdminsCommand `Public class`

## Description
Lists all unmasked admins

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Commands
  IW4MAdmin.Application.Commands.ListAdminsCommand[[ListAdminsCommand]]
  end
  subgraph SharedLibraryCore
  SharedLibraryCore.Command[[Command]]
  class SharedLibraryCore.Command abstractStyle;
  end
SharedLibraryCore.Command --> IW4MAdmin.Application.Commands.ListAdminsCommand
```

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `string` | [`OnlineAdmins`](#onlineadmins)([`Server`](./sharedlibrarycore-Server) server, [`ITranslationLookup`](./sharedlibrarycoreinterfaces-ITranslationLookup) lookup) |

#### Public  methods
| Returns | Name |
| --- | --- |
| `Task` | [`ExecuteAsync`](#executeasync)([`GameEvent`](./sharedlibrarycore-GameEvent) gameEvent) |

## Details
### Summary
Lists all unmasked admins

### Inheritance
 - [
`Command`
](./sharedlibrarycore-Command)

### Constructors
#### ListAdminsCommand
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Commands/ListAdminsCommand.cs#L16)
```csharp
public ListAdminsCommand(CommandConfiguration config, ITranslationLookup translationLookup)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`CommandConfiguration`](./sharedlibrarycoreconfiguration-CommandConfiguration) | config |   |
| [`ITranslationLookup`](./sharedlibrarycoreinterfaces-ITranslationLookup) | translationLookup |   |

### Methods
#### OnlineAdmins
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Commands/ListAdminsCommand.cs#L27)
```csharp
public static string OnlineAdmins(Server server, ITranslationLookup lookup)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Server`](./sharedlibrarycore-Server) | server |   |
| [`ITranslationLookup`](./sharedlibrarycoreinterfaces-ITranslationLookup) | lookup |   |

#### ExecuteAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Commands/ListAdminsCommand.cs#L39)
```csharp
public override Task ExecuteAsync(GameEvent gameEvent)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`GameEvent`](./sharedlibrarycore-GameEvent) | gameEvent |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
