# Gametype `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore
  SharedLibraryCore.Gametype[[Gametype]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`Alias`](#alias) | `get, set` |
| `string` | [`Name`](#name) | `get, set` |

## Details
### Constructors
#### Gametype
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/ApplicationManager.cs#L51)
```csharp
public Gametype()
```

### Properties
#### Name
```csharp
public string Name { get; set; }
```

#### Alias
```csharp
public string Alias { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
