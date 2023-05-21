# LogInfo `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.API.GameLogServer
  IW4MAdmin.Application.API.GameLogServer.LogInfo[[LogInfo]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`Data`](#data) | `get, set` |
| `int` | [`Length`](#length) | `get, set` |
| `string` | [`NextKey`](#nextkey) | `get, set` |
| `bool` | [`Success`](#success) | `get, set` |

## Details
### Constructors
#### LogInfo
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Client/EFClient.cs#L87)
```csharp
public LogInfo()
```

### Properties
#### Success
```csharp
public bool Success { get; set; }
```

#### Length
```csharp
public int Length { get; set; }
```

#### Data
```csharp
public string Data { get; set; }
```

#### NextKey
```csharp
public string NextKey { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
