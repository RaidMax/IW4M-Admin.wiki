# ChatInfo `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Dtos
  SharedLibraryCore.Dtos.ChatInfo[[ChatInfo]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `int` | [`ClientId`](#clientid) | `get, set` |
| `string` | [`HiddenMessage`](#hiddenmessage) | `get` |
| `bool` | [`IsHidden`](#ishidden) | `get, set` |
| `bool` | [`IsQuickMessage`](#isquickmessage) | `get, set` |
| `string` | [`Message`](#message) | `get, set` |
| `string` | [`Name`](#name) | `get, set` |
| `Game` | [`ServerGame`](#servergame) | `get, set` |
| `DateTime` | [`Time`](#time) | `get, set` |

## Details
### Constructors
#### ChatInfo
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Client/Stats/Reference/EFWeapon.cs#L10)
```csharp
public ChatInfo()
```

### Properties
#### ClientId
```csharp
public int ClientId { get; set; }
```

#### Message
```csharp
public string Message { get; set; }
```

#### Time
```csharp
public DateTime Time { get; set; }
```

#### Name
```csharp
public string Name { get; set; }
```

#### ServerGame
```csharp
public Game ServerGame { get; set; }
```

#### IsQuickMessage
```csharp
public bool IsQuickMessage { get; set; }
```

#### IsHidden
```csharp
public bool IsHidden { get; set; }
```

#### HiddenMessage
```csharp
public string HiddenMessage { get; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
