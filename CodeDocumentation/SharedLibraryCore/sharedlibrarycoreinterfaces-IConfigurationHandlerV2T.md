# IConfigurationHandlerV2&lt; TConfigurationType&gt; `Public interface`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IConfigurationHandlerV2_1[[IConfigurationHandlerV2< TConfigurationType >]]
  class SharedLibraryCore.Interfaces.IConfigurationHandlerV2_1 interfaceStyle;

  end
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `Task`&lt;`TConfigurationType`&gt; | [`Get`](#get)(`string` configurationName, `TConfigurationType` defaultConfiguration) |
| `Task` | [`Set`](#set-12)(`...`) |

## Details
### Methods
#### Get
```csharp
public Task<TConfigurationType> Get(string configurationName, TConfigurationType defaultConfiguration)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | configurationName |   |
| `TConfigurationType` | defaultConfiguration |   |

#### Set [1/2]
```csharp
public Task Set(TConfigurationType configuration)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `TConfigurationType` | configuration |   |

#### Set [2/2]
```csharp
public Task Set()
```

### Events
#### Updated
```csharp
public event Action<TConfigurationType> Updated
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
