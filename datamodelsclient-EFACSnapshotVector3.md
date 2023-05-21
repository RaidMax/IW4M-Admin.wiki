# EFACSnapshotVector3 `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Models.Client
  Data.Models.Client.EFACSnapshotVector3[[EFACSnapshotVector3]]
  end
  subgraph Data.Models
  Data.Models.SharedEntity[[SharedEntity]]
  end
Data.Models.SharedEntity --> Data.Models.Client.EFACSnapshotVector3
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `int` | [`ACSnapshotVector3Id`](#acsnapshotvector3id) | `get, set` |
| [`EFACSnapshot`](./datamodelsclientstats-EFACSnapshot) | [`Snapshot`](#snapshot) | `get, set` |
| `int` | [`SnapshotId`](#snapshotid) | `get, set` |
| [`Vector3`](./datamodels-Vector3) | [`Vector`](#vector) | `get, set` |
| `int` | [`Vector3Id`](#vector3id) | `get, set` |

## Details
### Inheritance
 - [
`SharedEntity`
](./datamodels-SharedEntity)

### Constructors
#### EFACSnapshotVector3
```csharp
public EFACSnapshotVector3()
```

### Properties
#### ACSnapshotVector3Id
```csharp
public int ACSnapshotVector3Id { get; set; }
```

#### SnapshotId
```csharp
public int SnapshotId { get; set; }
```

#### Snapshot
```csharp
public EFACSnapshot Snapshot { get; set; }
```

#### Vector3Id
```csharp
public int Vector3Id { get; set; }
```

#### Vector
```csharp
public Vector3 Vector { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
