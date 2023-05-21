# IManagementEventSubscriptions `Public interface`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces.Events
  SharedLibraryCore.Interfaces.Events.IManagementEventSubscriptions[[IManagementEventSubscriptions]]
  class SharedLibraryCore.Interfaces.Events.IManagementEventSubscriptions interfaceStyle;
  end
```

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `void` | [`ClearEventInvocations`](#cleareventinvocations)() |
| `Task` | [`InvokeEventAsync`](#invokeeventasync)([`CoreEvent`](../../events/CoreEvent.md) coreEvent, `CancellationToken` token) |
| `Task` | [`InvokeLoadAsync`](#invokeloadasync)([`IManager`](../IManager.md) manager, `CancellationToken` token) |
| `Task` | [`InvokeUnloadAsync`](#invokeunloadasync)([`IManager`](../IManager.md) manager, `CancellationToken` token) |

## Details
### Methods
#### InvokeEventAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Interfaces/Events/IManagementEventSubscriptions.cs#L87)
```csharp
public static Task InvokeEventAsync(CoreEvent coreEvent, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`CoreEvent`](../../events/CoreEvent.md) | coreEvent |   |
| `CancellationToken` | token |   |

#### InvokeLoadAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Interfaces/Events/IManagementEventSubscriptions.cs#L112)
```csharp
public static Task InvokeLoadAsync(IManager manager, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IManager`](../IManager.md) | manager |   |
| `CancellationToken` | token |   |

#### InvokeUnloadAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Interfaces/Events/IManagementEventSubscriptions.cs#L113)
```csharp
public static Task InvokeUnloadAsync(IManager manager, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IManager`](../IManager.md) | manager |   |
| `CancellationToken` | token |   |

#### ClearEventInvocations
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Interfaces/Events/IManagementEventSubscriptions.cs#L116)
```csharp
public static void ClearEventInvocations()
```

### Events
#### Load
```csharp
public static event Func<IManager, CancellationToken, Task> Load
```
##### Summary
Raised when [IManager](../IManager.md) is loading

#### Unload
```csharp
public static event Func<IManager, CancellationToken, Task> Unload
```
##### Summary
Raised when [IManager](../IManager.md) is restarting

#### ClientStateInitialized
```csharp
public static event Func<ClientStateInitializeEvent, CancellationToken, Task> ClientStateInitialized
```
##### Summary
Raised when client enters a tracked state At this point, the client is not guaranteed to be allowed to play on the server.
            See ClientStateAuthorized for final state. [ClientStateInitializeEvent](../../events/management/ClientStateInitializeEvent.md)

#### ClientStateAuthorized
```csharp
public static event Func<ClientStateAuthorizeEvent, CancellationToken, Task> ClientStateAuthorized
```
##### Summary
Raised when client enters an authorized state (valid data and no bans) [ClientStateAuthorizeEvent](../../events/management/ClientStateAuthorizeEvent.md)

#### ClientStateDisposed
```csharp
public static event Func<ClientStateDisposeEvent, CancellationToken, Task> ClientStateDisposed
```
##### Summary
Raised when client is no longer tracked (unknown state) At this point any references to the client should be dropped [ClientStateDisposeEvent](../../events/management/ClientStateDisposeEvent.md)

#### ClientPenaltyAdministered
```csharp
public static event Func<ClientPenaltyEvent, CancellationToken, Task> ClientPenaltyAdministered
```
##### Summary
Raised when a client receives a penalty [ClientPenaltyEvent](../../events/management/ClientPenaltyEvent.md)

#### ClientPenaltyRevoked
```csharp
public static event Func<ClientPenaltyRevokeEvent, CancellationToken, Task> ClientPenaltyRevoked
```
##### Summary
Raised when a client penalty is revoked (eg unflag/unban) [ClientPenaltyRevokeEvent](../../events/management/ClientPenaltyRevokeEvent.md)

#### ClientCommandExecuted
```csharp
public static event Func<ClientExecuteCommandEvent, CancellationToken, Task> ClientCommandExecuted
```
##### Summary
Raised when a client command is executed (after completion of the command) [ClientExecuteCommandEvent](../../events/management/ClientExecuteCommandEvent.md)

#### ClientPermissionChanged
```csharp
public static event Func<ClientPermissionChangeEvent, CancellationToken, Task> ClientPermissionChanged
```
##### Summary
Raised when a client's permission level changes [ClientPermissionChangeEvent](../../events/management/ClientPermissionChangeEvent.md)

#### ClientLoggedIn
```csharp
public static event Func<LoginEvent, CancellationToken, Task> ClientLoggedIn
```
##### Summary
Raised when a client logs in to the webfront or ingame [LoginEvent](../../events/management/LoginEvent.md)

#### ClientLoggedOut
```csharp
public static event Func<LogoutEvent, CancellationToken, Task> ClientLoggedOut
```
##### Summary
Raised when a client logs out of the webfront [LogoutEvent](../../events/management/LogoutEvent.md)

#### ClientPersistentIdReceived
```csharp
public static event Func<ClientPersistentIdReceiveEvent, CancellationToken, Task> ClientPersistentIdReceived
```
##### Summary
Raised when a client's persistent id (stats file marker) is received [ClientPersistentIdReceiveEvent](../../events/management/ClientPersistentIdReceiveEvent.md)

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
