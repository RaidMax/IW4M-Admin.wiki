# FindClientRequest `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Dtos
  SharedLibraryCore.Dtos.FindClientRequest[[FindClientRequest]]
  SharedLibraryCore.Dtos.PaginationRequest[[PaginationRequest]]
  end
SharedLibraryCore.Dtos.PaginationRequest --> SharedLibraryCore.Dtos.FindClientRequest
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`Name`](#name)<br>name of client | `get, set` |
| `string` | [`Xuid`](#xuid)<br>network id of client | `get, set` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `string` | [`ToDebugString`](#todebugstring)() |

## Details
### Inheritance
 - [
`PaginationRequest`
](./sharedlibrarycoredtos-PaginationRequest)

### Constructors
#### FindClientRequest
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Migrations/Sqlite/20180614014303_IndexForEFAlias.cs#L18)
```csharp
public FindClientRequest()
```

### Methods
#### ToDebugString
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Dtos/FindClientRequest.cs#L16)
```csharp
public string ToDebugString()
```

### Properties
#### Name
```csharp
public string Name { get; set; }
```
##### Summary
name of client

#### Xuid
```csharp
public string Xuid { get; set; }
```
##### Summary
network id of client

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
