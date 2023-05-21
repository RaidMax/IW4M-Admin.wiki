# TagMeta `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Commands.ClientTags
  IW4MAdmin.Application.Commands.ClientTags.TagMeta[[TagMeta]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.ILookupValue_1[[ILookupValue< TObject >]]
  class SharedLibraryCore.Interfaces.ILookupValue_1 interfaceStyle;

  end
SharedLibraryCore.Interfaces.ILookupValue_1 --> IW4MAdmin.Application.Commands.ClientTags.TagMeta
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `int` | [`Id`](#id) | `get, set` |
| `int` | [`TagId`](#tagid) | `get` |
| `string` | [`TagName`](#tagname) | `get` |
| `string` | [`Value`](#value) | `get, set` |

## Details
### Inheritance
 - [`ILookupValue`](../../../../sharedlibrarycore/interfaces/ILookupValueT.md)&lt;`string`&gt;

### Constructors
#### TagMeta
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Server/EFServerStatistics.cs#L14)
```csharp
public TagMeta()
```

### Properties
#### TagId
```csharp
public int TagId { get; }
```

#### TagName
```csharp
public string TagName { get; }
```

#### Id
```csharp
public int Id { get; set; }
```

#### Value
```csharp
public string Value { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
