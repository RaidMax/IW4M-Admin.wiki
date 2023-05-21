# ApiServer `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.API.Master
  IW4MAdmin.Application.API.Master.ApiServer[[ApiServer]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `int` | [`ClientNum`](#clientnum) | `get, set` |
| `string` | [`Game`](#game) | `get, set` |
| `string` | [`Gametype`](#gametype) | `get, set` |
| `string` | [`Hostname`](#hostname) | `get, set` |
| `string` | [`IPAddress`](#ipaddress) | `get, set` |
| `long` | [`Id`](#id) | `get, set` |
| `string` | [`Map`](#map) | `get, set` |
| `int` | [`MaxClientNum`](#maxclientnum) | `get, set` |
| `short` | [`Port`](#port) | `get, set` |
| `string` | [`Version`](#version) | `get, set` |

## Details
### Constructors
#### ApiServer
```csharp
public ApiServer()
```

### Properties
#### Id
```csharp
public long Id { get; set; }
```

#### IPAddress
```csharp
public string IPAddress { get; set; }
```

#### Port
```csharp
public short Port { get; set; }
```

#### Version
```csharp
public string Version { get; set; }
```

#### Gametype
```csharp
public string Gametype { get; set; }
```

#### Map
```csharp
public string Map { get; set; }
```

#### Game
```csharp
public string Game { get; set; }
```

#### Hostname
```csharp
public string Hostname { get; set; }
```

#### ClientNum
```csharp
public int ClientNum { get; set; }
```

#### MaxClientNum
```csharp
public int MaxClientNum { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
