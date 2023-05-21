# QuickMessageConfiguration `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Configuration
  SharedLibraryCore.Configuration.QuickMessageConfiguration[[QuickMessageConfiguration]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `Game` | [`Game`](#game) | `get, set` |
| `Dictionary`&lt;`string`, `string`&gt; | [`Messages`](#messages) | `get, set` |

## Details
### Constructors
#### QuickMessageConfiguration
```csharp
public QuickMessageConfiguration()
```

### Properties
#### Game
```csharp
public Game Game { get; set; }
```

#### Messages
```csharp
public Dictionary<string, string> Messages { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
