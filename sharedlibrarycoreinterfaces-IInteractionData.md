# IInteractionData `Public interface`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IInteractionData[[IInteractionData]]
  class SharedLibraryCore.Interfaces.IInteractionData interfaceStyle;
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `Func`&lt;`int`, `Nullable`&lt;`int`&gt;, `Nullable`&lt;`Game`&gt;, `IDictionary`&lt;`string`, `string`&gt;, `CancellationToken`, `Task`&lt;`string`&gt;&gt; | [`Action`](#action) | `get` |
| `Dictionary`&lt;`string`, `string`&gt; | [`ActionMeta`](#actionmeta) | `get` |
| `string` | [`ActionPath`](#actionpath) | `get` |
| `string` | [`ActionUri`](#actionuri) | `get` |
| `string` | [`Description`](#description) | `get` |
| `string` | [`DisplayMeta`](#displaymeta) | `get` |
| `bool` | [`Enabled`](#enabled) | `get` |
| `Nullable`&lt;`int`&gt; | [`EntityId`](#entityid) | `get` |
| `string` | [`InteractionId`](#interactionid) | `get` |
| [`InteractionType`](./sharedlibrarycoreinterfaces-InteractionType) | [`InteractionType`](#interactiontype) | `get` |
| `Nullable`&lt;`Permission`&gt; | [`MinimumPermission`](#minimumpermission) | `get` |
| `string` | [`Name`](#name) | `get` |
| `string` | [`PermissionAccess`](#permissionaccess) | `get` |
| `string` | [`PermissionEntity`](#permissionentity) | `get` |
| `Delegate` | [`ScriptAction`](#scriptaction) | `get` |
| `string` | [`Source`](#source) | `get` |

## Details
### Properties
#### EntityId
```csharp
public Nullable<int> EntityId { get; }
```

#### InteractionId
```csharp
public string InteractionId { get; }
```

#### InteractionType
```csharp
public InteractionType InteractionType { get; }
```

#### Enabled
```csharp
public bool Enabled { get; }
```

#### Name
```csharp
public string Name { get; }
```

#### Description
```csharp
public string Description { get; }
```

#### DisplayMeta
```csharp
public string DisplayMeta { get; }
```

#### ActionPath
```csharp
public string ActionPath { get; }
```

#### ActionMeta
```csharp
public Dictionary<string, string> ActionMeta { get; }
```

#### ActionUri
```csharp
public string ActionUri { get; }
```

#### MinimumPermission
```csharp
public Nullable<Permission> MinimumPermission { get; }
```

#### PermissionEntity
```csharp
public string PermissionEntity { get; }
```

#### PermissionAccess
```csharp
public string PermissionAccess { get; }
```

#### Source
```csharp
public string Source { get; }
```

#### Action
```csharp
public Func<int, Nullable<int>, Nullable<Game>, IDictionary<string, string>, CancellationToken, Task<string>> Action { get; }
```

#### ScriptAction
```csharp
public Delegate ScriptAction { get; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
