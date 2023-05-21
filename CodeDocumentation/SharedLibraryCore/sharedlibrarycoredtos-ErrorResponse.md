# ErrorResponse `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Dtos
  SharedLibraryCore.Dtos.ErrorResponse[[ErrorResponse]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string``[]` | [`Messages`](#messages)<br>relevant error messages | `get, set` |
| `string` | [`Type`](#type)<br>todo: type of error | `get, set` |

## Details
### Constructors
#### ErrorResponse
```csharp
public ErrorResponse()
```

### Properties
#### Type
```csharp
public string Type { get; set; }
```
##### Summary
todo: type of error

#### Messages
```csharp
public string Messages { get; set; }
```
##### Summary
relevant error messages

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
