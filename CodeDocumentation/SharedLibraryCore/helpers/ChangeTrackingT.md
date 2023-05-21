# ChangeTracking&lt;T&gt; `Public class`

## Description
This class provides a way to keep track of changes to an entity

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Helpers
  SharedLibraryCore.Helpers.ChangeTracking_1[[ChangeTracking< T >]]

  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `bool` | [`HasChanges`](#haschanges) | `get` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `T` | [`GetNextChange`](#getnextchange)() |
| `void` | [`OnChange`](#onchange)(`T` value) |

## Details
### Summary
This class provides a way to keep track of changes to an entity

### Generic types
| Type | Description | Constraints |
| --- | --- | --- |
| `T` | Type of entity to keep track of changes to |  |

### Constructors
#### ChangeTracking
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Helpers/ChangeTracking.cs#L13)
```csharp
public ChangeTracking()
```

### Methods
#### OnChange
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Helpers/ChangeTracking.cs#L21)
```csharp
public void OnChange(T value)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `T` | value |   |

#### GetNextChange
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Helpers/ChangeTracking.cs#L31)
```csharp
public T GetNextChange()
```

### Properties
#### HasChanges
```csharp
public bool HasChanges { get; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
