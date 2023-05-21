# ServerConfiguration `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Configuration
  SharedLibraryCore.Configuration.ServerConfiguration[[ServerConfiguration]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IBaseConfiguration[[IBaseConfiguration]]
  class SharedLibraryCore.Interfaces.IBaseConfiguration interfaceStyle;
  end
SharedLibraryCore.Interfaces.IBaseConfiguration --> SharedLibraryCore.Configuration.ServerConfiguration
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string``[]` | [`AutoMessages`](#automessages) | `get, set` |
| `string` | [`CustomHostname`](#customhostname) | `get, set` |
| `string` | [`EventParserVersion`](#eventparserversion) | `get, set` |
| `Uri` | [`GameLogServerUrl`](#gamelogserverurl) | `get, set` |
| `string` | [`IPAddress`](#ipaddress) | `get, set` |
| `string` | [`ManualLogPath`](#manuallogpath) | `get, set` |
| `string` | [`Password`](#password) | `get, set` |
| `string` | [`PerformanceBucket`](#performancebucket) | `get, set` |
| `int` | [`Port`](#port) | `get, set` |
| `string` | [`RConParserVersion`](#rconparserversion) | `get, set` |
| `int` | [`ReservedSlotNumber`](#reservedslotnumber) | `get, set` |
| `string``[]` | [`Rules`](#rules) | `get, set` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`AddEventParser`](#addeventparser)([`IEventParser`](./sharedlibrarycoreinterfaces-IEventParser) parser) |
| `void` | [`AddRConParser`](#addrconparser)([`IRConParser`](./sharedlibrarycoreinterfaces-IRConParser) parser) |
| [`IBaseConfiguration`](./sharedlibrarycoreinterfaces-IBaseConfiguration) | [`Generate`](#generate)() |
| `void` | [`ModifyParsers`](#modifyparsers)() |
| `string` | [`Name`](#name)() |

## Details
### Inheritance
 - [
`IBaseConfiguration`
](./sharedlibrarycoreinterfaces-IBaseConfiguration)

### Constructors
#### ServerConfiguration
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Configuration/ServerConfiguration.cs#L32)
```csharp
public ServerConfiguration()
```

### Methods
#### Generate
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Configuration/ServerConfiguration.cs#L60)
```csharp
public virtual IBaseConfiguration Generate()
```

#### Name
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Configuration/ServerConfiguration.cs#L125)
```csharp
public virtual string Name()
```

#### AddRConParser
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Configuration/ServerConfiguration.cs#L130)
```csharp
public void AddRConParser(IRConParser parser)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IRConParser`](./sharedlibrarycoreinterfaces-IRConParser) | parser |   |

#### AddEventParser
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Configuration/ServerConfiguration.cs#L135)
```csharp
public void AddEventParser(IEventParser parser)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IEventParser`](./sharedlibrarycoreinterfaces-IEventParser) | parser |   |

#### ModifyParsers
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Configuration/ServerConfiguration.cs#L16707566)
```csharp
public void ModifyParsers()
```

### Properties
#### IPAddress
```csharp
public string IPAddress { get; set; }
```

#### Port
```csharp
public int Port { get; set; }
```

#### Password
```csharp
public string Password { get; set; }
```

#### Rules
```csharp
public string Rules { get; set; }
```

#### AutoMessages
```csharp
public string AutoMessages { get; set; }
```

#### ManualLogPath
```csharp
public string ManualLogPath { get; set; }
```

#### RConParserVersion
```csharp
public string RConParserVersion { get; set; }
```

#### EventParserVersion
```csharp
public string EventParserVersion { get; set; }
```

#### ReservedSlotNumber
```csharp
public int ReservedSlotNumber { get; set; }
```

#### GameLogServerUrl
```csharp
public Uri GameLogServerUrl { get; set; }
```

#### CustomHostname
```csharp
public string CustomHostname { get; set; }
```

#### PerformanceBucket
```csharp
public string PerformanceBucket { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
