# LookupValue&lt;TObject&gt; `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Dtos
  SharedLibraryCore.Dtos.LookupValue_1[[LookupValue< TObject >]]

  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.ILookupValue_1[[ILookupValue< TObject >]]
  class SharedLibraryCore.Interfaces.ILookupValue_1 interfaceStyle;

  end
SharedLibraryCore.Interfaces.ILookupValue_1 --> SharedLibraryCore.Dtos.LookupValue_1
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `int` | [`Id`](#id) | `get, set` |
| `TObject` | [`Value`](#value) | `get, set` |

## Details
### Inheritance
 - [`ILookupValue`](./sharedlibrarycoreinterfaces-ILookupValueT)&lt;`TObject`&gt;

### Constructors
#### LookupValue
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/MasterCommunication.cs#L16707566)
```csharp
public LookupValue()
```

### Properties
#### Id
```csharp
public int Id { get; set; }
```

#### Value
```csharp
public TObject Value { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
