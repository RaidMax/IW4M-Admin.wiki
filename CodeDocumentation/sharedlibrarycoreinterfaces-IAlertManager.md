# IAlertManager `Public interface`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IAlertManager[[IAlertManager]]
  class SharedLibraryCore.Interfaces.IAlertManager interfaceStyle;
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `EventHandler`&lt;`AlertState`&gt; | [`OnAlertConsumed`](#onalertconsumed)<br>Fires when an alert has been consumed (dimissed) | `get, set` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`AddAlert`](#addalert)(`AlertState` alert) |
| `Task` | [`Initialize`](#initialize)()<br>Initializes the manager |
| `void` | [`MarkAlertAsRead`](#markalertasread)(`Guid` alertId)<br>Marks an alert as read and removes it from the manager |
| `void` | [`MarkAllAlertsAsRead`](#markallalertsasread)(`int` recipientId)<br>Mark all alerts intended for the given recipientId as read |
| `void` | [`RegisterStaticAlertSource`](#registerstaticalertsource)(`Func`&lt;`Task`&lt;`IEnumerable`&lt;`AlertState`&gt;&gt;&gt; alertSource) |
| `IEnumerable`&lt;`AlertState`&gt; | [`RetrieveAlerts`](#retrievealerts)([`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) client)<br>Get all the alerts for given client |

## Details
### Methods
#### Initialize
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFAlias.cs#L17)
```csharp
public Task Initialize()
```
##### Summary
Initializes the manager

##### Returns


#### RetrieveAlerts
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFAlias.cs#L17)
```csharp
public IEnumerable<AlertState> RetrieveAlerts(EFClient client)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | client | client to retrieve alerts for |

##### Summary
Get all the alerts for given client

##### Returns


#### AddAlert
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/MetaService.cs#L263)
```csharp
public void AddAlert(AlertState alert)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `AlertState` | alert |   |

#### MarkAlertAsRead
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/MetaService.cs#L283)
```csharp
public void MarkAlertAsRead(Guid alertId)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Guid` | alertId | Id of the alert to mark as read |

##### Summary
Marks an alert as read and removes it from the manager

#### MarkAllAlertsAsRead
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Misc/MetaServiceV2.cs#L24)
```csharp
public void MarkAllAlertsAsRead(int recipientId)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | recipientId | Identifier of the recipient |

##### Summary
Mark all alerts intended for the given recipientId as read

#### RegisterStaticAlertSource
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Data/Models/EFAlias.cs#L21)
```csharp
public void RegisterStaticAlertSource(Func<Task<IEnumerable<AlertState>>> alertSource)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Func`&lt;`Task`&lt;`IEnumerable`&lt;`AlertState`&gt;&gt;&gt; | alertSource |   |

### Properties
#### OnAlertConsumed
```csharp
public EventHandler<AlertState> OnAlertConsumed { get; set; }
```
##### Summary
Fires when an alert has been consumed (dimissed)

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
