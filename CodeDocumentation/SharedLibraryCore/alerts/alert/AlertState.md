# AlertState `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Alerts.Alert
  SharedLibraryCore.Alerts.Alert.AlertState[[AlertState]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `Guid` | [`AlertId`](#alertid) | `get` |
| `AlertCategory` | [`Category`](#category) | `get, set` |
| `Nullable`&lt;`bool`&gt; | [`Consumed`](#consumed) | `get, set` |
| `Nullable`&lt;`bool`&gt; | [`Delivered`](#delivered) | `get, set` |
| `Nullable`&lt;`DateTime`&gt; | [`ExpiresAt`](#expiresat) | `get, set` |
| `string` | [`Message`](#message) | `get, set` |
| `Nullable`&lt;`Permission`&gt; | [`MinimumPermission`](#minimumpermission) | `get, set` |
| `DateTime` | [`OccuredAt`](#occuredat) | `get, set` |
| `Nullable`&lt;`int`&gt; | [`RecipientId`](#recipientid) | `get, set` |
| `Nullable`&lt;`int`&gt; | [`ReferenceId`](#referenceid) | `get, set` |
| `string` | [`Source`](#source) | `get, set` |
| `Nullable`&lt;`int`&gt; | [`SourceId`](#sourceid) | `get, set` |
| `string` | [`Type`](#type) | `get, set` |

### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `AlertState` | [`Build`](#build)() |

## Details
### Constructors
#### AlertState
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Alerts/Alert.cs#L18)
```csharp
public AlertState()
```

### Methods
#### Build
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Alerts/Alert.cs#L31)
```csharp
public static AlertState Build()
```

### Properties
#### AlertId
```csharp
public Guid AlertId { get; }
```

#### Category
```csharp
public AlertCategory Category { get; set; }
```

#### OccuredAt
```csharp
public DateTime OccuredAt { get; set; }
```

#### ExpiresAt
```csharp
public Nullable<DateTime> ExpiresAt { get; set; }
```

#### Message
```csharp
public string Message { get; set; }
```

#### Source
```csharp
public string Source { get; set; }
```

#### RecipientId
```csharp
public Nullable<int> RecipientId { get; set; }
```

#### SourceId
```csharp
public Nullable<int> SourceId { get; set; }
```

#### ReferenceId
```csharp
public Nullable<int> ReferenceId { get; set; }
```

#### Delivered
```csharp
public Nullable<bool> Delivered { get; set; }
```

#### Consumed
```csharp
public Nullable<bool> Consumed { get; set; }
```

#### MinimumPermission
```csharp
public Nullable<Permission> MinimumPermission { get; set; }
```

#### Type
```csharp
public string Type { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
