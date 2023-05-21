# IGameServerInstanceFactory `Public interface`

## Description
defines the capabilities of game server instance factory

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IGameServerInstanceFactory[[IGameServerInstanceFactory]]
  class SharedLibraryCore.Interfaces.IGameServerInstanceFactory interfaceStyle;
  end
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| [`Server`](./sharedlibrarycore-Server) | [`CreateServer`](#createserver)([`ServerConfiguration`](./sharedlibrarycoreconfiguration-ServerConfiguration) config, [`IManager`](./sharedlibrarycoreinterfaces-IManager) manager)<br>creates the instance of a game server |

## Details
### Summary
defines the capabilities of game server instance factory

### Methods
#### CreateServer
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Vector3.cs#L11)
```csharp
public Server CreateServer(ServerConfiguration config, IManager manager)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ServerConfiguration`](./sharedlibrarycoreconfiguration-ServerConfiguration) | config | server configuration |
| [`IManager`](./sharedlibrarycoreinterfaces-IManager) | manager | application manager |

##### Summary
creates the instance of a game server

##### Returns


*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
