# IClientMeta `Public interface`

## Description
describes all the base attributes of a client meta object

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IClientMeta[[IClientMeta]]
  class SharedLibraryCore.Interfaces.IClientMeta interfaceStyle;
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `Nullable`&lt;`int`&gt; | [`Column`](#column) | `get, set` |
| `bool` | [`IsSensitive`](#issensitive) | `get` |
| `Nullable`&lt;`int`&gt; | [`Order`](#order) | `get, set` |
| `bool` | [`ShouldDisplay`](#shoulddisplay) | `get` |
| [`MetaType`](./sharedlibrarycoreinterfaces-MetaType) | [`Type`](#type) | `get` |
| `DateTime` | [`When`](#when) | `get` |

## Details
### Summary
describes all the base attributes of a client meta object

### Properties
#### Type
```csharp
public MetaType Type { get; }
```

#### When
```csharp
public DateTime When { get; }
```

#### IsSensitive
```csharp
public bool IsSensitive { get; }
```

#### ShouldDisplay
```csharp
public bool ShouldDisplay { get; }
```

#### Column
```csharp
public Nullable<int> Column { get; set; }
```

#### Order
```csharp
public Nullable<int> Order { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
