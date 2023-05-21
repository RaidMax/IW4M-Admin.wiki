# ClientInfo `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Dtos
  SharedLibraryCore.Dtos.ClientInfo[[ClientInfo]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `int` | [`ClientId`](#clientid) | `get, set` |
| `Game` | [`Game`](#game) | `get, set` |
| `bool` | [`IsMasked`](#ismasked) | `get, set` |
| `DateTime` | [`LastConnection`](#lastconnection) | `get, set` |
| `Permission` | [`Level`](#level) | `get, set` |
| `int` | [`LinkId`](#linkid) | `get, set` |
| `string` | [`Name`](#name) | `get, set` |

## Details
### Constructors
#### ClientInfo
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Plugin/Script/ScriptPluginV2.cs#L518)
```csharp
public ClientInfo()
```

### Properties
#### Name
```csharp
public string Name { get; set; }
```

#### ClientId
```csharp
public int ClientId { get; set; }
```

#### LinkId
```csharp
public int LinkId { get; set; }
```

#### Level
```csharp
public Permission Level { get; set; }
```

#### LastConnection
```csharp
public DateTime LastConnection { get; set; }
```

#### Game
```csharp
public Game Game { get; set; }
```

#### IsMasked
```csharp
public bool IsMasked { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
