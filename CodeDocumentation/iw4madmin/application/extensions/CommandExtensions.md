# CommandExtensions `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Extensions
  IW4MAdmin.Application.Extensions.CommandExtensions[[CommandExtensions]]
  end
```

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `string` | [`CommandConfigNameForType`](#commandconfignamefortype)([`IManagerCommand`](../../../sharedlibrarycore/interfaces/IManagerCommand.md) command)<br>determines the command configuration name for given manager command |
| `IList`&lt;[`Gametype`](../../../sharedlibrarycore/Gametype.md)&gt; | [`FindGametype`](#findgametype)([`DefaultSettings`](../../../sharedlibrarycore/configuration/DefaultSettings.md) settings, `string` gameType, `Nullable`&lt;`Game`&gt; game) |
| `IList`&lt;[`Map`](../../../sharedlibrarycore/Map.md)&gt; | [`FindMap`](#findmap)([`Server`](../../../sharedlibrarycore/Server.md) server, `string` mapName) |

## Details
### Methods
#### CommandConfigNameForType
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Extensions/CommandExtensions.cs#L19)
```csharp
public static string CommandConfigNameForType(IManagerCommand command)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IManagerCommand`](../../../sharedlibrarycore/interfaces/IManagerCommand.md) | command | command to determine config name for |

##### Summary
determines the command configuration name for given manager command

##### Returns


#### FindMap
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Extensions/CommandExtensions.cs#L16707566)
```csharp
public static IList<Map> FindMap(Server server, string mapName)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Server`](../../../sharedlibrarycore/Server.md) | server |   |
| `string` | mapName |   |

#### FindGametype
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Extensions/CommandExtensions.cs#L16707566)
```csharp
public static IList<Gametype> FindGametype(DefaultSettings settings, string gameType, Nullable<Game> game)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`DefaultSettings`](../../../sharedlibrarycore/configuration/DefaultSettings.md) | settings |   |
| `string` | gameType |   |
| `Nullable`&lt;`Game`&gt; | game |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
