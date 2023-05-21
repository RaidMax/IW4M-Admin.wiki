# BaseConfigurationHandlerV2&lt;TConfigurationType&gt; `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.IO
  IW4MAdmin.Application.IO.BaseConfigurationHandlerV2_1[[BaseConfigurationHandlerV2< TConfigurationType >]]

  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IConfigurationHandlerV2_1[[IConfigurationHandlerV2< TConfigurationType >]]
  class SharedLibraryCore.Interfaces.IConfigurationHandlerV2_1 interfaceStyle;

  end
SharedLibraryCore.Interfaces.IConfigurationHandlerV2_1 --> IW4MAdmin.Application.IO.BaseConfigurationHandlerV2_1
```

## Members
### Methods
#### Protected  methods
| Returns | Name |
| --- | --- |
| `void` | [`Finalize`](#finalize)() |

#### Public  methods
| Returns | Name |
| --- | --- |
| `Task`&lt;`TConfigurationType`&gt; | [`Get`](#get)(`string` configurationName, `TConfigurationType` defaultConfiguration) |
| `Task` | [`Set`](#set-12)(`...`) |

## Details
### Inheritance
 - [`IConfigurationHandlerV2`](./sharedlibrarycoreinterfaces-IConfigurationHandlerV2T)&lt;`TConfigurationType`&gt;

### Constructors
#### BaseConfigurationHandlerV2
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IO/BaseConfigurationHandlerV2.cs#L21)
```csharp
public BaseConfigurationHandlerV2(ILogger<BaseConfigurationHandlerV2<TConfigurationType>> logger, ConfigurationWatcher watcher)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ILogger`&lt;[`BaseConfigurationHandlerV2`](iw4madminapplicationio-BaseConfigurationHandlerV2T)&lt;`TConfigurationType`&gt;&gt; | logger |   |
| [`ConfigurationWatcher`](./iw4madminapplicationio-ConfigurationWatcher) | watcher |   |

### Methods
#### Finalize
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/IO/BaseConfigurationHandlerV2.cs#L45)
```csharp
protected override void Finalize()
```

#### Get
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Vector3.cs#L11)
```csharp
public virtual async Task<TConfigurationType> Get(string configurationName, TConfigurationType defaultConfiguration)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | configurationName |   |
| `TConfigurationType` | defaultConfiguration |   |

#### Set [1/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Vector3.cs#L11)
```csharp
public virtual async Task Set(TConfigurationType configuration)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `TConfigurationType` | configuration |   |

#### Set [2/2]
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Vector3.cs#L12)
```csharp
public virtual async Task Set()
```

### Events
#### FileUpdated
```csharp
private event Action<string> FileUpdated
```

#### Updated
```csharp
public event Action<TConfigurationType> Updated
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
