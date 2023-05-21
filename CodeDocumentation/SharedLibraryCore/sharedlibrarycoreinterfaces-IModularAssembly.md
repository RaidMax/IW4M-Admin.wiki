# IModularAssembly `Public interface`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IModularAssembly[[IModularAssembly]]
  class SharedLibraryCore.Interfaces.IModularAssembly interfaceStyle;
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`Author`](#author) | `get` |
| `string``[]` | [`Claims`](#claims) | `get` |
| `string` | [`Name`](#name) | `get` |
| `string` | [`Role`](#role) | `get` |
| `string` | [`Scope`](#scope) | `get` |
| `string` | [`Version`](#version) | `get` |

## Details
### Properties
#### Name
```csharp
public string Name { get; }
```

#### Author
```csharp
public string Author { get; }
```

#### Version
```csharp
public string Version { get; }
```

#### Scope
```csharp
public string Scope { get; }
```

#### Role
```csharp
public string Role { get; }
```

#### Claims
```csharp
public string Claims { get; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
