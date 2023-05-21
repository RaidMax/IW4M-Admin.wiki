# InteractionData `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Helpers
  SharedLibraryCore.Helpers.InteractionData[[InteractionData]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IInteractionData[[IInteractionData]]
  class SharedLibraryCore.Interfaces.IInteractionData interfaceStyle;
  end
SharedLibraryCore.Interfaces.IInteractionData --> SharedLibraryCore.Helpers.InteractionData
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `Func`&lt;`int`, `Nullable`&lt;`int`&gt;, `Nullable`&lt;`Game`&gt;, `IDictionary`&lt;`string`, `string`&gt;, `CancellationToken`, `Task`&lt;`string`&gt;&gt; | [`Action`](#action) | `get, set` |
| `Dictionary`&lt;`string`, `string`&gt; | [`ActionMeta`](#actionmeta) | `get, set` |
| `string` | [`ActionPath`](#actionpath) | `get, set` |
| `string` | [`ActionUri`](#actionuri) | `get` |
| `string` | [`Description`](#description) | `get, set` |
| `string` | [`DisplayMeta`](#displaymeta) | `get, set` |
| `bool` | [`Enabled`](#enabled) | `get, set` |
| `Nullable`&lt;`int`&gt; | [`EntityId`](#entityid) | `get, set` |
| `string` | [`InteractionId`](#interactionid) | `get, set` |
| [`InteractionType`](./sharedlibrarycoreinterfaces-InteractionType) | [`InteractionType`](#interactiontype) | `get, set` |
| `Nullable`&lt;`Permission`&gt; | [`MinimumPermission`](#minimumpermission) | `get, set` |
| `string` | [`Name`](#name) | `get, set` |
| `string` | [`PermissionAccess`](#permissionaccess) | `get, set` |
| `string` | [`PermissionEntity`](#permissionentity) | `get, set` |
| `Delegate` | [`ScriptAction`](#scriptaction) | `get, set` |
| `string` | [`Source`](#source) | `get, set` |

## Details
### Inheritance
 - [
`IInteractionData`
](./sharedlibrarycoreinterfaces-IInteractionData)

### Constructors
#### InteractionData
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Helpers/InteractionData.cs#L20)
```csharp
public InteractionData()
```

### Properties
#### EntityId
```csharp
public Nullable<int> EntityId { get; set; }
```

#### InteractionId
```csharp
public string InteractionId { get; set; }
```

#### InteractionType
```csharp
public InteractionType InteractionType { get; set; }
```

#### Enabled
```csharp
public bool Enabled { get; set; }
```

#### Name
```csharp
public string Name { get; set; }
```

#### Description
```csharp
public string Description { get; set; }
```

#### DisplayMeta
```csharp
public string DisplayMeta { get; set; }
```

#### ActionPath
```csharp
public string ActionPath { get; set; }
```

#### ActionMeta
```csharp
public Dictionary<string, string> ActionMeta { get; set; }
```

#### ActionUri
```csharp
public virtual string ActionUri { get; }
```

#### MinimumPermission
```csharp
public Nullable<Permission> MinimumPermission { get; set; }
```

#### PermissionEntity
```csharp
public string PermissionEntity { get; set; }
```

#### PermissionAccess
```csharp
public string PermissionAccess { get; set; }
```

#### Source
```csharp
public string Source { get; set; }
```

#### Action
```csharp
public Func<int, Nullable<int>, Nullable<Game>, IDictionary<string, string>, CancellationToken, Task<string>> Action { get; set; }
```

#### ScriptAction
```csharp
public Delegate ScriptAction { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
