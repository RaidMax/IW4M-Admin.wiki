# EFMeta `Public class`

## Description
This class encapsulates any meta fields as a simple string

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Models
  Data.Models.EFMeta[[EFMeta]]
  Data.Models.SharedEntity[[SharedEntity]]
  end
Data.Models.SharedEntity --> Data.Models.EFMeta
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| [`EFClient`](./datamodelsclient-EFClient) | [`Client`](#client) | `get, set` |
| `Nullable`&lt;`int`&gt; | [`ClientId`](#clientid) | `get, set` |
| `DateTime` | [`Created`](#created) | `get, set` |
| `string` | [`Extra`](#extra) | `get, set` |
| `string` | [`Key`](#key) | `get, set` |
| [`EFMeta`](datamodels-EFMeta) | [`LinkedMeta`](#linkedmeta) | `get, set` |
| `Nullable`&lt;`int`&gt; | [`LinkedMetaId`](#linkedmetaid) | `get, set` |
| `int` | [`MetaId`](#metaid) | `get, set` |
| `DateTime` | [`Updated`](#updated) | `get, set` |
| `string` | [`Value`](#value) | `get, set` |

## Details
### Summary
This class encapsulates any meta fields as a simple string

### Inheritance
 - [
`SharedEntity`
](./datamodels-SharedEntity)

### Constructors
#### EFMeta
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFMeta.cs#L19)
```csharp
public EFMeta()
```

### Properties
#### MetaId
```csharp
public int MetaId { get; set; }
```

#### Created
```csharp
public DateTime Created { get; set; }
```

#### Updated
```csharp
public DateTime Updated { get; set; }
```

#### ClientId
```csharp
public Nullable<int> ClientId { get; set; }
```

#### Client
```csharp
public virtual EFClient Client { get; set; }
```

#### Key
```csharp
public string Key { get; set; }
```

#### Value
```csharp
public string Value { get; set; }
```

#### Extra
```csharp
public string Extra { get; set; }
```

#### LinkedMetaId
```csharp
public Nullable<int> LinkedMetaId { get; set; }
```

#### LinkedMeta
```csharp
public virtual EFMeta LinkedMeta { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
