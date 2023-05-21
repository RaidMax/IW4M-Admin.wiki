# EventInfo `Public class`

## Description
This class wraps the information related to a generated event for the API

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Dtos
  SharedLibraryCore.Dtos.EventInfo[[EventInfo]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `DateTime` | [`EventTime`](#eventtime) | `get, set` |
| [`EntityInfo`](./sharedlibrarycoredtos-EntityInfo) | [`EventType`](#eventtype) | `get, set` |
| `string` | [`ExtraInfo`](#extrainfo) | `get, set` |
| [`EntityInfo`](./sharedlibrarycoredtos-EntityInfo) | [`GameInfo`](#gameinfo) | `get, set` |
| `string` | [`Id`](#id) | `get` |
| [`EntityInfo`](./sharedlibrarycoredtos-EntityInfo) | [`OriginEntity`](#originentity) | `get, set` |
| [`EntityInfo`](./sharedlibrarycoredtos-EntityInfo) | [`OwnerEntity`](#ownerentity) | `get, set` |
| [`EntityInfo`](./sharedlibrarycoredtos-EntityInfo) | [`TargetEntity`](#targetentity) | `get, set` |

## Details
### Summary
This class wraps the information related to a generated event for the API

### Constructors
#### EventInfo
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Dtos/EventInfo.cs#L17)
```csharp
public EventInfo()
```

### Properties
#### GameInfo
```csharp
public EntityInfo GameInfo { get; set; }
```

#### OriginEntity
```csharp
public EntityInfo OriginEntity { get; set; }
```

#### TargetEntity
```csharp
public EntityInfo TargetEntity { get; set; }
```

#### EventType
```csharp
public EntityInfo EventType { get; set; }
```

#### OwnerEntity
```csharp
public EntityInfo OwnerEntity { get; set; }
```

#### EventTime
```csharp
public DateTime EventTime { get; set; }
```

#### ExtraInfo
```csharp
public string ExtraInfo { get; set; }
```

#### Id
```csharp
public string Id { get; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
