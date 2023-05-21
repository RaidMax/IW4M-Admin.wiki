# BuildNumber `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Helpers
  SharedLibraryCore.Helpers.BuildNumber[[BuildNumber]]
  end
  subgraph System
System.IComparable[[IComparable]]
  end
System.IComparable --> SharedLibraryCore.Helpers.BuildNumber
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `int` | [`Build`](#build) | `get, private set` |
| `int` | [`Major`](#major) | `get, private set` |
| `int` | [`Minor`](#minor) | `get, private set` |
| `int` | [`Revision`](#revision) | `get, private set` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `int` | [`CompareTo`](#compareto)(`object` obj) |
| `bool` | [`Equals`](#equals)(`object` obj) |
| `int` | [`GetHashCode`](#gethashcode)() |
| `string` | [`ToString`](#tostring)() |

#### Public Static methods
| Returns | Name |
| --- | --- |
| `bool` | `operator` [`<`](#operator-)([`BuildNumber`](sharedlibrarycore/helpers/BuildNumber.md) first, [`BuildNumber`](sharedlibrarycore/helpers/BuildNumber.md) second) |
| `bool` | `operator` [`>`](#operator-)([`BuildNumber`](sharedlibrarycore/helpers/BuildNumber.md) first, [`BuildNumber`](sharedlibrarycore/helpers/BuildNumber.md) second) |
| [`BuildNumber`](sharedlibrarycore/helpers/BuildNumber.md) | [`Parse`](#parse)(`string` buildNumber)<br>Parses a build number string into a BuildNumber class |
| `bool` | [`TryParse`](#tryparse)(`string` input, out [`BuildNumber`](sharedlibrarycore/helpers/BuildNumber.md) buildNumber) |

## Details
### Inheritance
 - `IComparable`

### Methods
#### CompareTo
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Helpers/BuildNumber.cs#L19)
```csharp
public virtual int CompareTo(object obj)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `object` | obj |   |

#### TryParse
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Helpers/BuildNumber.cs#L46)
```csharp
public static bool TryParse(string input, out BuildNumber buildNumber)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | input |   |
| `out` [`BuildNumber`](sharedlibrarycore/helpers/BuildNumber.md) | buildNumber |   |

#### Parse
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Helpers/BuildNumber.cs#L77)
```csharp
public static BuildNumber Parse(string buildNumber)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | buildNumber | The build number string to parse |

##### Summary
Parses a build number string into a BuildNumber class

##### Returns
A new BuildNumber class set from the buildNumber string

##### Exceptions
| Name | Description |
| --- | --- |
| ArgumentException | Thrown if there are less than 2 or<br>                more than 4 version parts to the build number |
| FormatException | Thrown if string cannot be parsed<br>                to a series of integers |
| ArgumentOutOfRangeException | Thrown if any version<br>                integer is less than zero |

#### ToString
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Helpers/BuildNumber.cs#L129)
```csharp
public override string ToString()
```

#### Operator >
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Helpers/BuildNumber.cs#L136)
```csharp
public static bool operator >(BuildNumber first, BuildNumber second)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`BuildNumber`](sharedlibrarycore/helpers/BuildNumber.md) | first |   |
| [`BuildNumber`](sharedlibrarycore/helpers/BuildNumber.md) | second |   |

#### Operator <
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Helpers/BuildNumber.cs#L141)
```csharp
public static bool operator <(BuildNumber first, BuildNumber second)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`BuildNumber`](sharedlibrarycore/helpers/BuildNumber.md) | first |   |
| [`BuildNumber`](sharedlibrarycore/helpers/BuildNumber.md) | second |   |

#### Equals
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Helpers/BuildNumber.cs#L146)
```csharp
public override bool Equals(object obj)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `object` | obj |   |

#### GetHashCode
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Helpers/BuildNumber.cs#L151)
```csharp
public override int GetHashCode()
```

### Properties
#### Major
```csharp
public int Major { get; private set; }
```

#### Minor
```csharp
public int Minor { get; private set; }
```

#### Build
```csharp
public int Build { get; private set; }
```

#### Revision
```csharp
public int Revision { get; private set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
