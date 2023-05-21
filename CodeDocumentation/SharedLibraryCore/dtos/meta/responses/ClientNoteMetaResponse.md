# ClientNoteMetaResponse `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Dtos.Meta.Responses
  SharedLibraryCore.Dtos.Meta.Responses.ClientNoteMetaResponse[[ClientNoteMetaResponse]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `DateTime` | [`ModifiedDate`](#modifieddate) | `get, set` |
| `string` | [`Note`](#note) | `get, set` |
| `int` | [`OriginEntityId`](#originentityid) | `get, set` |
| `string` | [`OriginEntityName`](#originentityname) | `get, set` |

## Details
### Constructors
#### ClientNoteMetaResponse
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/ServerDataViewer.cs#L16707566)
```csharp
public ClientNoteMetaResponse()
```

### Properties
#### Note
```csharp
public string Note { get; set; }
```

#### OriginEntityId
```csharp
public int OriginEntityId { get; set; }
```

#### OriginEntityName
```csharp
public string OriginEntityName { get; set; }
```

#### ModifiedDate
```csharp
public DateTime ModifiedDate { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
