# FindClientResult `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Dtos
  SharedLibraryCore.Dtos.FindClientResult[[FindClientResult]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `int` | [`ClientId`](#clientid)<br>client identifier | `get, set` |
| `string` | [`Name`](#name)<br>name of client | `get, set` |
| `string` | [`Xuid`](#xuid)<br>networkid of client | `get, set` |

## Details
### Constructors
#### FindClientResult
```csharp
public FindClientResult()
```

### Properties
#### ClientId
```csharp
public int ClientId { get; set; }
```
##### Summary
client identifier

#### Xuid
```csharp
public string Xuid { get; set; }
```
##### Summary
networkid of client

#### Name
```csharp
public string Name { get; set; }
```
##### Summary
name of client

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
