# Dvar&lt;T&gt; `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore
  SharedLibraryCore.Dvar_1[[Dvar< T >]]

  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `T` | [`DefaultValue`](#defaultvalue) | `get, set` |
| `string` | [`Domain`](#domain) | `get, set` |
| `T` | [`LatchedValue`](#latchedvalue) | `get, set` |
| `string` | [`Name`](#name) | `get, set` |
| `T` | [`Value`](#value) | `get, set` |

## Details
### Constructors
#### Dvar
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IW4MServer.cs#L985)
```csharp
public Dvar()
```

### Properties
#### Name
```csharp
public string Name { get; set; }
```

#### Value
```csharp
public T Value { get; set; }
```

#### DefaultValue
```csharp
public T DefaultValue { get; set; }
```

#### LatchedValue
```csharp
public T LatchedValue { get; set; }
```

#### Domain
```csharp
public string Domain { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
