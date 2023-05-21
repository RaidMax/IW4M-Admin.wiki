# SetGravatarCommand `Public class`

## Description
Sets the email for gravatar in webfront

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Commands
  SharedLibraryCore.Commands.SetGravatarCommand[[SetGravatarCommand]]
  end
  subgraph SharedLibraryCore
  SharedLibraryCore.Command[[Command]]
  class SharedLibraryCore.Command abstractStyle;
  end
SharedLibraryCore.Command --> SharedLibraryCore.Commands.SetGravatarCommand
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task` | [`ExecuteAsync`](#executeasync)([`GameEvent`](./sharedlibrarycore-GameEvent) E) |

## Details
### Summary
Sets the email for gravatar in webfront

### Inheritance
 - [
`Command`
](./sharedlibrarycore-Command)

### Constructors
#### SetGravatarCommand
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Commands/NativeCommands.cs#L1139)
```csharp
public SetGravatarCommand(CommandConfiguration config, ITranslationLookup translationLookup, IMetaServiceV2 metaService)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`CommandConfiguration`](./sharedlibrarycoreconfiguration-CommandConfiguration) | config |   |
| [`ITranslationLookup`](./sharedlibrarycoreinterfaces-ITranslationLookup) | translationLookup |   |
| [`IMetaServiceV2`](./sharedlibrarycoreinterfaces-IMetaServiceV2) | metaService |   |

### Methods
#### ExecuteAsync
```csharp
public override async Task ExecuteAsync(GameEvent E)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`GameEvent`](./sharedlibrarycore-GameEvent) | E |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
