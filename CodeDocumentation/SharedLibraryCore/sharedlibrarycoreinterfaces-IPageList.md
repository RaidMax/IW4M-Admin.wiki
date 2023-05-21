# IPageList `Public interface`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IPageList[[IPageList]]
  class SharedLibraryCore.Interfaces.IPageList interfaceStyle;
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `IDictionary`&lt;`string`, `string`&gt; | [`Pages`](#pages) | `get, set` |

## Details
### Properties
#### Pages
```csharp
public IDictionary<string, string> Pages { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
