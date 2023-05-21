# IGameServerEventSubscriptions `Public interface`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces.Events
  SharedLibraryCore.Interfaces.Events.IGameServerEventSubscriptions[[IGameServerEventSubscriptions]]
  class SharedLibraryCore.Interfaces.Events.IGameServerEventSubscriptions interfaceStyle;
  end
```

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `void` | [`ClearEventInvocations`](#cleareventinvocations)() |
| `Task` | [`InvokeEventAsync`](#invokeeventasync)([`CoreEvent`](../../events/CoreEvent.md) coreEvent, `CancellationToken` token) |

## Details
### Methods
#### InvokeEventAsync
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Interfaces/Events/IGameServerEventSubscriptions.cs#L77)
```csharp
public static Task InvokeEventAsync(CoreEvent coreEvent, CancellationToken token)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`CoreEvent`](../../events/CoreEvent.md) | coreEvent |   |
| `CancellationToken` | token |   |

#### ClearEventInvocations
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Interfaces/Events/IGameServerEventSubscriptions.cs#L96)
```csharp
public static void ClearEventInvocations()
```

### Events
#### MonitoringStarted
```csharp
public static event Func<MonitorStartEvent, CancellationToken, Task> MonitoringStarted
```
##### Summary
Raised when IW4MAdmin starts monitoring a game server [MonitorStartEvent](../../events/server/MonitorStartEvent.md)

#### MonitoringStopped
```csharp
public static event Func<MonitorStopEvent, CancellationToken, Task> MonitoringStopped
```
##### Summary
Raised when IW4MAdmin stops monitoring a game server [MonitorStopEvent](../../events/server/MonitorStopEvent.md)

#### ConnectionInterrupted
```csharp
public static event Func<ConnectionInterruptEvent, CancellationToken, Task> ConnectionInterrupted
```
##### Summary
Raised when communication was interrupted with a game server [ConnectionInterruptEvent](../../events/server/ConnectionInterruptEvent.md)

#### ConnectionRestored
```csharp
public static event Func<ConnectionRestoreEvent, CancellationToken, Task> ConnectionRestored
```
##### Summary
Raised when communication was resumed with a game server [ConnectionRestoreEvent](../../events/server/ConnectionRestoreEvent.md)

#### ClientDataUpdated
```csharp
public static event Func<ClientDataUpdateEvent, CancellationToken, Task> ClientDataUpdated
```
##### Summary
Raised when updated client data was received from a game server [ClientDataUpdateEvent](../../events/server/ClientDataUpdateEvent.md)

#### ServerCommandExecuteRequested
```csharp
public static event Func<ServerCommandRequestExecuteEvent, CancellationToken, Task> ServerCommandExecuteRequested
```
##### Summary
Raised when a command is requested to be executed on a game server

#### ServerCommandExecuted
```csharp
public static event Func<ServerCommandExecuteEvent, CancellationToken, Task> ServerCommandExecuted
```
##### Summary
Raised when a command was executed on a game server [ServerCommandExecuteEvent](../../events/server/ServerCommandExecuteEvent.md)

#### ServerValueRequested
```csharp
public static event Func<ServerValueRequestEvent, CancellationToken, Task> ServerValueRequested
```
##### Summary
Raised when a server value is requested for a game server [ServerValueRequestEvent](../../events/server/ServerValueRequestEvent.md)

#### ServerValueReceived
```csharp
public static event Func<ServerValueReceiveEvent, CancellationToken, Task> ServerValueReceived
```
##### Summary
Raised when a server value was received from a game server (success or fail) [ServerValueReceiveEvent](../../events/server/ServerValueReceiveEvent.md)

#### ServerValueSetRequested
```csharp
public static event Func<ServerValueSetRequestEvent, CancellationToken, Task> ServerValueSetRequested
```
##### Summary
Raised when a request to set a server value on a game server is received [ServerValueSetRequestEvent](../../events/server/ServerValueSetRequestEvent.md)

#### ServerValueSetCompleted
```csharp
public static event Func<ServerValueSetCompleteEvent, CancellationToken, Task> ServerValueSetCompleted
```
##### Summary
Raised when a setting server value on a game server is completed (success or fail) [ServerValueSetRequestEvent](../../events/server/ServerValueSetRequestEvent.md)

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
