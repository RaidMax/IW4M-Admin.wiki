# DefaultSettings `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Configuration
  SharedLibraryCore.Configuration.DefaultSettings[[DefaultSettings]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IBaseConfiguration[[IBaseConfiguration]]
  class SharedLibraryCore.Interfaces.IBaseConfiguration interfaceStyle;
  end
SharedLibraryCore.Interfaces.IBaseConfiguration --> SharedLibraryCore.Configuration.DefaultSettings
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string``[]` | [`AutoMessages`](#automessages) | `get, set` |
| `string``[]` | [`DisallowedClientNames`](#disallowedclientnames) | `get, set` |
| [`GameStringConfiguration`](./sharedlibrarycoreconfiguration-GameStringConfiguration) | [`GameStrings`](#gamestrings) | `get, set` |
| [`GametypeConfiguration`](./sharedlibrarycoreconfiguration-GametypeConfiguration)`[]` | [`Gametypes`](#gametypes) | `get, set` |
| `string``[]` | [`GlobalRules`](#globalrules) | `get, set` |
| [`MapConfiguration`](./sharedlibrarycoreconfiguration-MapConfiguration)`[]` | [`Maps`](#maps) | `get, set` |
| [`QuickMessageConfiguration`](./sharedlibrarycoreconfiguration-QuickMessageConfiguration)`[]` | [`QuickMessages`](#quickmessages) | `get, set` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| [`IBaseConfiguration`](./sharedlibrarycoreinterfaces-IBaseConfiguration) | [`Generate`](#generate)() |
| `string` | [`Name`](#name)() |

## Details
### Inheritance
 - [
`IBaseConfiguration`
](./sharedlibrarycoreinterfaces-IBaseConfiguration)

### Constructors
#### DefaultSettings
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Migrations/Postgresql/20220404185627_AddSearchableIPToEFAlias.Designer.cs#L19)
```csharp
public DefaultSettings()
```

### Methods
#### Generate
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Configuration/DefaultSettings.cs#L16)
```csharp
public virtual IBaseConfiguration Generate()
```

#### Name
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Configuration/DefaultSettings.cs#L21)
```csharp
public virtual string Name()
```

### Properties
#### AutoMessages
```csharp
public string AutoMessages { get; set; }
```

#### GlobalRules
```csharp
public string GlobalRules { get; set; }
```

#### Maps
```csharp
public MapConfiguration Maps { get; set; }
```

#### Gametypes
```csharp
public GametypeConfiguration Gametypes { get; set; }
```

#### QuickMessages
```csharp
public QuickMessageConfiguration QuickMessages { get; set; }
```

#### DisallowedClientNames
```csharp
public string DisallowedClientNames { get; set; }
```

#### GameStrings
```csharp
public GameStringConfiguration GameStrings { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
