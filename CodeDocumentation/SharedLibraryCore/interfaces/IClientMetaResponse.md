# IClientMetaResponse `Public interface`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IClientMetaResponse[[IClientMetaResponse]]
  class SharedLibraryCore.Interfaces.IClientMetaResponse interfaceStyle;
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `int` | [`ClientId`](#clientid) | `get` |
| `long` | [`MetaId`](#metaid) | `get` |

## Details
### Properties
#### ClientId
```csharp
public int ClientId { get; }
```

#### MetaId
```csharp
public long MetaId { get; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
