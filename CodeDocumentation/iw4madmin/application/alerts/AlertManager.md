# AlertManager `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Alerts
  IW4MAdmin.Application.Alerts.AlertManager[[AlertManager]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IAlertManager[[IAlertManager]]
  class SharedLibraryCore.Interfaces.IAlertManager interfaceStyle;
  end
SharedLibraryCore.Interfaces.IAlertManager --> IW4MAdmin.Application.Alerts.AlertManager
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `EventHandler`&lt;`AlertState`&gt; | [`OnAlertConsumed`](#onalertconsumed) | `get, set` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`AddAlert`](#addalert)(`AlertState` alert) |
| `Task` | [`Initialize`](#initialize)() |
| `void` | [`MarkAlertAsRead`](#markalertasread)(`Guid` alertId) |
| `void` | [`MarkAllAlertsAsRead`](#markallalertsasread)(`int` recipientId) |
| `void` | [`RegisterStaticAlertSource`](#registerstaticalertsource)(`Func`&lt;`Task`&lt;`IEnumerable`&lt;`AlertState`&gt;&gt;&gt; alertSource) |
| `IEnumerable`&lt;`AlertState`&gt; | [`RetrieveAlerts`](#retrievealerts)([`EFClient`](../../../sharedlibrarycore/database/models/EFClient.md) client) |

## Details
### Inheritance
 - [
`IAlertManager`
](../../../sharedlibrarycore/interfaces/IAlertManager.md)

### Constructors
#### AlertManager
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Alerts/AlertManager.cs#L17)
```csharp
public AlertManager(ApplicationConfiguration appConfig)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ApplicationConfiguration`](../../../sharedlibrarycore/configuration/ApplicationConfiguration.md) | appConfig |   |

### Methods
#### Initialize
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/Client/EFClientConnectionHistory.cs#L11)
```csharp
public virtual async Task Initialize()
```

#### RetrieveAlerts
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Alerts/AlertManager.cs#L16707566)
```csharp
public virtual IEnumerable<AlertState> RetrieveAlerts(EFClient client)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`EFClient`](../../../sharedlibrarycore/database/models/EFClient.md) | client |   |

#### MarkAlertAsRead
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Alerts/AlertManager.cs#L16707566)
```csharp
public virtual void MarkAlertAsRead(Guid alertId)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Guid` | alertId |   |

#### MarkAllAlertsAsRead
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Alerts/AlertManager.cs#L16707566)
```csharp
public virtual void MarkAllAlertsAsRead(int recipientId)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | recipientId |   |

#### AddAlert
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Alerts/AlertManager.cs#L125)
```csharp
public virtual void AddAlert(AlertState alert)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `AlertState` | alert |   |

#### RegisterStaticAlertSource
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Alerts/AlertManager.cs#L160)
```csharp
public virtual void RegisterStaticAlertSource(Func<Task<IEnumerable<AlertState>>> alertSource)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Func`&lt;`Task`&lt;`IEnumerable`&lt;`AlertState`&gt;&gt;&gt; | alertSource |   |

### Properties
#### OnAlertConsumed
```csharp
public virtual EventHandler<AlertState> OnAlertConsumed { get; set; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
