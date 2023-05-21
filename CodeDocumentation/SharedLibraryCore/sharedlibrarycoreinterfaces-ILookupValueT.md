# ILookupValue&lt; TObject&gt; `Public interface`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.ILookupValue_1[[ILookupValue< TObject >]]
  class SharedLibraryCore.Interfaces.ILookupValue_1 interfaceStyle;

  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `int` | [`Id`](#id) | `get` |
| `TObject` | [`Value`](#value) | `get` |

## Details
### Properties
#### Id
```csharp
public int Id { get; }
```

#### Value
```csharp
public TObject Value { get; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
