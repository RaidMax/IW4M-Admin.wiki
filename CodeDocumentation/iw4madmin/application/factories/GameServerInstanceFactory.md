# GameServerInstanceFactory `Internal class`

## Description
implementation of IGameServerInstanceFactory

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Factories
  IW4MAdmin.Application.Factories.GameServerInstanceFactory[[GameServerInstanceFactory]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IGameServerInstanceFactory[[IGameServerInstanceFactory]]
  class SharedLibraryCore.Interfaces.IGameServerInstanceFactory interfaceStyle;
  end
SharedLibraryCore.Interfaces.IGameServerInstanceFactory --> IW4MAdmin.Application.Factories.GameServerInstanceFactory
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| [`Server`](../../../sharedlibrarycore/Server.md) | [`CreateServer`](#createserver)([`ServerConfiguration`](../../../sharedlibrarycore/configuration/ServerConfiguration.md) config, [`IManager`](../../../sharedlibrarycore/interfaces/IManager.md) manager)<br>creates an IW4MServer instance |

## Details
### Summary
implementation of IGameServerInstanceFactory

### Inheritance
 - [
`IGameServerInstanceFactory`
](../../../sharedlibrarycore/interfaces/IGameServerInstanceFactory.md)

### Constructors
#### GameServerInstanceFactory
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Factories/GameServerInstanceFactory.cs#L25)
```csharp
public GameServerInstanceFactory(ITranslationLookup translationLookup, IMetaServiceV2 metaService, IServiceProvider serviceProvider)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ITranslationLookup`](../../../sharedlibrarycore/interfaces/ITranslationLookup.md) | translationLookup |  |
| [`IMetaServiceV2`](../../../sharedlibrarycore/interfaces/IMetaServiceV2.md) | metaService |   |
| `IServiceProvider` | serviceProvider |   |

##### Summary
base constructor

### Methods
#### CreateServer
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Factories/GameServerInstanceFactory.cs#L41)
```csharp
public virtual Server CreateServer(ServerConfiguration config, IManager manager)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ServerConfiguration`](../../../sharedlibrarycore/configuration/ServerConfiguration.md) | config | server configuration |
| [`IManager`](../../../sharedlibrarycore/interfaces/IManager.md) | manager | application manager |

##### Summary
creates an IW4MServer instance

##### Returns


*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
