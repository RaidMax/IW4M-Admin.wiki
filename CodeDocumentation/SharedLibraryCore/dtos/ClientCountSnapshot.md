# ClientCountSnapshot `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Dtos
  SharedLibraryCore.Dtos.ClientCountSnapshot[[ClientCountSnapshot]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `int` | [`ClientCount`](#clientcount) | `get, set` |
| `bool` | [`ConnectionInterrupted`](#connectioninterrupted) | `get, set` |
| `string` | [`Map`](#map) | `get, set` |
| `string` | [`MapAlias`](#mapalias) | `get, set` |
| `DateTime` | [`Time`](#time) | `get, set` |
| `string` | [`TimeString`](#timestring) | `get` |

## Details
### Constructors
#### ClientCountSnapshot
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Client/Stats/Reference/EFWeaponAttachmentCombo.cs#L11)
```csharp
public ClientCountSnapshot()
```

### Properties
#### Time
```csharp
public DateTime Time { get; set; }
```

#### TimeString
```csharp
public string TimeString { get; }
```

#### ClientCount
```csharp
public int ClientCount { get; set; }
```

#### ConnectionInterrupted
```csharp
public bool ConnectionInterrupted { get; set; }
```

#### Map
```csharp
public string Map { get; set; }
```

#### MapAlias
```csharp
public string MapAlias { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
