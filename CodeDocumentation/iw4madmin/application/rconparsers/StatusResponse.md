# StatusResponse `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.RConParsers
  IW4MAdmin.Application.RConParsers.StatusResponse[[StatusResponse]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IStatusResponse[[IStatusResponse]]
  class SharedLibraryCore.Interfaces.IStatusResponse interfaceStyle;
  end
SharedLibraryCore.Interfaces.IStatusResponse --> IW4MAdmin.Application.RConParsers.StatusResponse
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| [`EFClient`](../../../sharedlibrarycore/database/models/EFClient.md)`[]` | [`Clients`](#clients) | `get, set` |
| `string` | [`GameType`](#gametype) | `get, set` |
| `string` | [`Hostname`](#hostname) | `get, set` |
| `string` | [`Map`](#map) | `get, set` |
| `Nullable`&lt;`int`&gt; | [`MaxClients`](#maxclients) | `get, set` |

## Details
### Inheritance
 - [
`IStatusResponse`
](../../../sharedlibrarycore/interfaces/IStatusResponse.md)

### Constructors
#### StatusResponse
```csharp
public StatusResponse()
```

### Properties
#### Map
```csharp
public string Map { get; set; }
```

#### GameType
```csharp
public string GameType { get; set; }
```

#### Hostname
```csharp
public string Hostname { get; set; }
```

#### MaxClients
```csharp
public Nullable<int> MaxClients { get; set; }
```

#### Clients
```csharp
public EFClient Clients { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
