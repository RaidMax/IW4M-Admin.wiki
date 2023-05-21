# BaseMetaResponse `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Dtos.Meta.Responses
  SharedLibraryCore.Dtos.Meta.Responses.BaseMetaResponse[[BaseMetaResponse]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IClientMeta[[IClientMeta]]
  class SharedLibraryCore.Interfaces.IClientMeta interfaceStyle;
  SharedLibraryCore.Interfaces.IClientMetaResponse[[IClientMetaResponse]]
  class SharedLibraryCore.Interfaces.IClientMetaResponse interfaceStyle;
  end
SharedLibraryCore.Interfaces.IClientMeta --> SharedLibraryCore.Dtos.Meta.Responses.BaseMetaResponse
SharedLibraryCore.Interfaces.IClientMetaResponse --> SharedLibraryCore.Dtos.Meta.Responses.BaseMetaResponse
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `int` | [`ClientId`](#clientid) | `get, set` |
| `Nullable`&lt;`int`&gt; | [`Column`](#column) | `get, set` |
| `bool` | [`IsSensitive`](#issensitive) | `get, set` |
| `long` | [`MetaId`](#metaid) | `get, set` |
| `Nullable`&lt;`int`&gt; | [`Order`](#order) | `get, set` |
| `bool` | [`ShouldDisplay`](#shoulddisplay) | `get, set` |
| [`MetaType`](./sharedlibrarycoreinterfaces-MetaType) | [`Type`](#type) | `get, set` |
| `DateTime` | [`When`](#when) | `get, set` |

## Details
### Inheritance
 - [
`IClientMeta`
](./sharedlibrarycoreinterfaces-IClientMeta)
 - [
`IClientMetaResponse`
](./sharedlibrarycoreinterfaces-IClientMetaResponse)

### Constructors
#### BaseMetaResponse
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Migrations/Sqlite/20220609022511_AddIndexToEFRankingHistoryCreatedDatetime.cs#L18)
```csharp
public BaseMetaResponse()
```

### Properties
#### Type
```csharp
public MetaType Type { get; set; }
```

#### When
```csharp
public DateTime When { get; set; }
```

#### IsSensitive
```csharp
public bool IsSensitive { get; set; }
```

#### ShouldDisplay
```csharp
public bool ShouldDisplay { get; set; }
```

#### Column
```csharp
public virtual Nullable<int> Column { get; set; }
```

#### Order
```csharp
public virtual Nullable<int> Order { get; set; }
```

#### MetaId
```csharp
public long MetaId { get; set; }
```

#### ClientId
```csharp
public int ClientId { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
