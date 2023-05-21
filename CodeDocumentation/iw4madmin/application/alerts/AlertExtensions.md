# AlertExtensions `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application.Alerts
  IW4MAdmin.Application.Alerts.AlertExtensions[[AlertExtensions]]
  end
```

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `AlertState` | [`BuildAlert`](#buildalert)([`EFClient`](../../../sharedlibrarycore/database/models/EFClient.md) client, `Nullable`&lt;`AlertCategory`&gt; type) |
| `AlertState` | [`ExpiresIn`](#expiresin)(`AlertState` state, `TimeSpan` expiration) |
| `AlertState` | [`FromClient`](#fromclient)(`AlertState` state, [`EFClient`](../../../sharedlibrarycore/database/models/EFClient.md) client) |
| `AlertState` | [`FromSource`](#fromsource)(`AlertState` state, `string` source) |
| `AlertState` | [`OfType`](#oftype)(`AlertState` state, `string` type) |
| `AlertState` | [`WithCategory`](#withcategory)(`AlertState` state, `AlertCategory` category) |
| `AlertState` | [`WithMessage`](#withmessage)(`AlertState` state, `string` message) |

## Details
### Methods
#### BuildAlert
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Alerts/AlertExtensions.cs#L11)
```csharp
public static AlertState BuildAlert(EFClient client, Nullable<AlertCategory> type)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`EFClient`](../../../sharedlibrarycore/database/models/EFClient.md) | client |   |
| `Nullable`&lt;`AlertCategory`&gt; | type |   |

#### WithCategory
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Alerts/AlertExtensions.cs#L20)
```csharp
public static AlertState WithCategory(AlertState state, AlertCategory category)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `AlertState` | state |   |
| `AlertCategory` | category |   |

#### OfType
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Alerts/AlertExtensions.cs#L26)
```csharp
public static AlertState OfType(AlertState state, string type)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `AlertState` | state |   |
| `string` | type |   |

#### WithMessage
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Interfaces/Events/IGameEventSubscriptions.cs#L90)
```csharp
public static AlertState WithMessage(AlertState state, string message)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `AlertState` | state |   |
| `string` | message |   |

#### ExpiresIn
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Interfaces/Events/IGameEventSubscriptions.cs#L108)
```csharp
public static AlertState ExpiresIn(AlertState state, TimeSpan expiration)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `AlertState` | state |   |
| `TimeSpan` | expiration |   |

#### FromSource
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Alerts/AlertExtensions.cs#L44)
```csharp
public static AlertState FromSource(AlertState state, string source)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `AlertState` | state |   |
| `string` | source |   |

#### FromClient
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Alerts/AlertExtensions.cs#L50)
```csharp
public static AlertState FromClient(AlertState state, EFClient client)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `AlertState` | state |   |
| [`EFClient`](../../../sharedlibrarycore/database/models/EFClient.md) | client |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
