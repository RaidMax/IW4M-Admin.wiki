# CommandResponseInfo `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Dtos
  SharedLibraryCore.Dtos.CommandResponseInfo[[CommandResponseInfo]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `int` | [`ClientId`](#clientid) | `get, set` |
| `string` | [`Response`](#response) | `get, set` |

## Details
### Constructors
#### CommandResponseInfo
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Migrations/Sqlite/20180409183408_InitialCreate.cs#L448)
```csharp
public CommandResponseInfo()
```

### Properties
#### Response
```csharp
public string Response { get; set; }
```

#### ClientId
```csharp
public int ClientId { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
