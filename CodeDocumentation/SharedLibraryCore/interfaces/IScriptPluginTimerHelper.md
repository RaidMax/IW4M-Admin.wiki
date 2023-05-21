# IScriptPluginTimerHelper `Public interface`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IScriptPluginTimerHelper[[IScriptPluginTimerHelper]]
  class SharedLibraryCore.Interfaces.IScriptPluginTimerHelper interfaceStyle;
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `bool` | [`IsRunning`](#isrunning) | `get` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`OnTick`](#ontick)(`Delegate` action, `string` actionName) |
| `void` | [`SetDependency`](#setdependency)(`SemaphoreSlim` dependentSemaphore) |
| `void` | [`Start`](#start-13)(`...`) |
| `void` | [`Stop`](#stop)() |

## Details
### Methods
#### Start [1/3]
```csharp
public void Start(int delay, int interval)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | delay |   |
| `int` | interval |   |

#### Start [2/3]
```csharp
public void Start(int interval)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | interval |   |

#### Start [3/3]
```csharp
public void Start()
```

#### Stop
```csharp
public void Stop()
```

#### OnTick
```csharp
public void OnTick(Delegate action, string actionName)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Delegate` | action |   |
| `string` | actionName |   |

#### SetDependency
```csharp
public void SetDependency(SemaphoreSlim dependentSemaphore)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `SemaphoreSlim` | dependentSemaphore |   |

### Properties
#### IsRunning
```csharp
public bool IsRunning { get; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
