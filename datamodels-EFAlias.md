# EFAlias `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Models
  Data.Models.EFAlias[[EFAlias]]
  Data.Models.SharedEntity[[SharedEntity]]
  end
Data.Models.SharedEntity --> Data.Models.EFAlias
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `int` | [`AliasId`](#aliasid) | `get, set` |
| `DateTime` | [`DateAdded`](#dateadded) | `get, set` |
| `Nullable`&lt;`int`&gt; | [`IPAddress`](#ipaddress) | `get, set` |
| [`EFAliasLink`](./datamodels-EFAliasLink) | [`Link`](#link) | `get, set` |
| `int` | [`LinkId`](#linkid) | `get, set` |
| `string` | [`Name`](#name) | `get, set` |
| `string` | [`SearchableIPAddress`](#searchableipaddress) | `get, set` |
| `string` | [`SearchableName`](#searchablename) | `get, set` |

## Details
### Inheritance
 - [
`SharedEntity`
](./datamodels-SharedEntity)

### Constructors
#### EFAlias
```csharp
public EFAlias()
```

### Properties
#### AliasId
```csharp
public int AliasId { get; set; }
```

#### LinkId
```csharp
public int LinkId { get; set; }
```

#### Link
```csharp
public virtual EFAliasLink Link { get; set; }
```

#### Name
```csharp
public string Name { get; set; }
```

#### SearchableName
```csharp
public string SearchableName { get; set; }
```

#### IPAddress
```csharp
public Nullable<int> IPAddress { get; set; }
```

#### SearchableIPAddress
```csharp
public string SearchableIPAddress { get; set; }
```

#### DateAdded
```csharp
public DateTime DateAdded { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
