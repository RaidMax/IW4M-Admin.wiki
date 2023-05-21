# Vector3 `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Data.Models
  Data.Models.Vector3[[Vector3]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `int` | [`Vector3Id`](#vector3id) | `get, set` |
| `float` | [`X`](#x) | `get, protected set` |
| `float` | [`Y`](#y) | `get, protected set` |
| `float` | [`Z`](#z) | `get, protected set` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `double` | [`AngleBetween`](#anglebetween)([`Vector3`](data/models/Vector3.md) a) |
| `double` | [`DotProduct`](#dotproduct)([`Vector3`](data/models/Vector3.md) a) |
| `bool` | [`Equals`](#equals)(`object` obj) |
| `double` | [`Magnitude`](#magnitude)() |
| `string` | [`ToString`](#tostring)() |

#### Public Static methods
| Returns | Name |
| --- | --- |
| `double` | [`AbsoluteDistance`](#absolutedistance)([`Vector3`](data/models/Vector3.md) a, [`Vector3`](data/models/Vector3.md) b) |
| `double` | [`Distance`](#distance)([`Vector3`](data/models/Vector3.md) a, [`Vector3`](data/models/Vector3.md) b) |
| [`Vector3`](data/models/Vector3.md) | [`Parse`](#parse)(`string` s) |
| [`Vector3`](data/models/Vector3.md) | [`Subtract`](#subtract)([`Vector3`](data/models/Vector3.md) a, [`Vector3`](data/models/Vector3.md) b) |
| `double` | [`ViewAngleDistance`](#viewangledistance)([`Vector3`](data/models/Vector3.md) a, [`Vector3`](data/models/Vector3.md) b, [`Vector3`](data/models/Vector3.md) c) |

## Details
### Constructors
#### Vector3 [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IO/ConfigurationWatcher.cs#L11)
```csharp
public Vector3()
```

#### Vector3 [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IO/ConfigurationWatcher.cs#L27)
```csharp
public Vector3(float x, float y, float z)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `float` | x |   |
| `float` | y |   |
| `float` | z |   |

### Methods
#### ToString
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IO/ConfigurationWatcher.cs#L33)
```csharp
public override string ToString()
```

#### Equals
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IO/ConfigurationWatcher.cs#L43)
```csharp
public override bool Equals(object obj)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `object` | obj |   |

#### Parse
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IO/ConfigurationWatcher.cs#L51)
```csharp
public static Vector3 Parse(string s)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | s |   |

#### Distance
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IO/GameLogEventDetection.cs#L20)
```csharp
public static double Distance(Vector3 a, Vector3 b)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Vector3`](data/models/Vector3.md) | a |   |
| [`Vector3`](data/models/Vector3.md) | b |   |

#### AbsoluteDistance
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Vector3.cs#L71)
```csharp
public static double AbsoluteDistance(Vector3 a, Vector3 b)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Vector3`](data/models/Vector3.md) | a |   |
| [`Vector3`](data/models/Vector3.md) | b |   |

#### ViewAngleDistance
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Vector3.cs#L83)
```csharp
public static double ViewAngleDistance(Vector3 a, Vector3 b, Vector3 c)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Vector3`](data/models/Vector3.md) | a |   |
| [`Vector3`](data/models/Vector3.md) | b |   |
| [`Vector3`](data/models/Vector3.md) | c |   |

#### Subtract
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IO/GameLogReader.cs#L20)
```csharp
public static Vector3 Subtract(Vector3 a, Vector3 b)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Vector3`](data/models/Vector3.md) | a |   |
| [`Vector3`](data/models/Vector3.md) | b |   |

#### DotProduct
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IO/GameLogReader.cs#L22)
```csharp
public double DotProduct(Vector3 a)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Vector3`](data/models/Vector3.md) | a |   |

#### Magnitude
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IO/GameLogReader.cs#L24)
```csharp
public double Magnitude()
```

#### AngleBetween
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Vector3.cs#L113)
```csharp
public double AngleBetween(Vector3 a)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Vector3`](data/models/Vector3.md) | a |   |

### Properties
#### Vector3Id
```csharp
public int Vector3Id { get; set; }
```

#### X
```csharp
public float X { get; protected set; }
```

#### Y
```csharp
public float Y { get; protected set; }
```

#### Z
```csharp
public float Z { get; protected set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
