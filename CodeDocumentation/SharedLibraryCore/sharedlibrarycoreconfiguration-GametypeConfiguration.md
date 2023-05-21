# GametypeConfiguration `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Configuration
  SharedLibraryCore.Configuration.GametypeConfiguration[[GametypeConfiguration]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `Game` | [`Game`](#game) | `get, set` |
| [`Gametype`](./sharedlibrarycore-Gametype)`[]` | [`Gametypes`](#gametypes) | `get, set` |

## Details
### Constructors
#### GametypeConfiguration
```csharp
public GametypeConfiguration()
```

### Properties
#### Game
```csharp
public Game Game { get; set; }
```

#### Gametypes
```csharp
public Gametype Gametypes { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
