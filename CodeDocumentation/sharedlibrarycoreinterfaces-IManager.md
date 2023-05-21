# IManager `Public interface`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IManager[[IManager]]
  class SharedLibraryCore.Interfaces.IManager interfaceStyle;
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `IList`&lt;[`IEventParser`](./sharedlibrarycoreinterfaces-IEventParser)&gt; | [`AdditionalEventParsers`](#additionaleventparsers) | `get` |
| `IList`&lt;[`IRConParser`](./sharedlibrarycoreinterfaces-IRConParser)&gt; | [`AdditionalRConParsers`](#additionalrconparsers) | `get` |
| [`IAlertManager`](./sharedlibrarycoreinterfaces-IAlertManager) | [`AlertManager`](#alertmanager) | `get` |
| `CancellationToken` | [`CancellationToken`](#cancellationtoken) | `get` |
| `IList`&lt;`Func`&lt;[`GameEvent`](./sharedlibrarycore-GameEvent), `bool`&gt;&gt; | [`CommandInterceptors`](#commandinterceptors) | `get` |
| `IReadOnlyList`&lt;[`IManagerCommand`](./sharedlibrarycoreinterfaces-IManagerCommand)&gt; | [`Commands`](#commands) | `get` |
| `string` | [`ExternalIPAddress`](#externalipaddress) | `get` |
| [`IInteractionRegistration`](./sharedlibrarycoreinterfaces-IInteractionRegistration) | [`InteractionRegistration`](#interactionregistration) | `get` |
| `bool` | [`IsRestartRequested`](#isrestartrequested) | `get` |
| `bool` | [`IsRunning`](#isrunning) | `get` |
| [`IMiddlewareActionHandler`](./sharedlibrarycoreinterfaces-IMiddlewareActionHandler) | [`MiddlewareActionHandler`](#middlewareactionhandler) | `get` |
| `IEnumerable`&lt;[`IPlugin`](./sharedlibrarycoreinterfaces-IPlugin)&gt; | [`Plugins`](#plugins)<br>enumerates the registered plugin instances | `get` |
| `ConcurrentDictionary`&lt;`long`, [`GameEvent`](./sharedlibrarycore-GameEvent)&gt; | [`ProcessingEvents`](#processingevents) | `get` |
| [`ITokenAuthentication`](./sharedlibrarycoreinterfaces-ITokenAuthentication) | [`TokenAuthenticator`](#tokenauthenticator) | `get` |
| `string` | [`Version`](#version) | `get` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`AddAdditionalCommand`](#addadditionalcommand)([`IManagerCommand`](./sharedlibrarycoreinterfaces-IManagerCommand) command)<br>adds an additional (script) command to the command list |
| `void` | [`AddEvent`](#addevent)([`GameEvent`](./sharedlibrarycore-GameEvent) gameEvent)<br>queues an event for processing |
| `Task` | [`ExecuteEvent`](#executeevent)([`GameEvent`](./sharedlibrarycore-GameEvent) gameEvent) |
| `Task`&lt;`IList`&lt;`T`&gt;&gt; | [`ExecuteSharedDatabaseOperation`](#executeshareddatabaseoperation)(`string` operationName) |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | [`FindActiveClient`](#findactiveclient)([`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) client) |
| [`IEventParser`](./sharedlibrarycoreinterfaces-IEventParser) | [`GenerateDynamicEventParser`](#generatedynamiceventparser)(`string` name)<br>Generates an event parser that can be configured by script plugins |
| [`IRConParser`](./sharedlibrarycoreinterfaces-IRConParser) | [`GenerateDynamicRConParser`](#generatedynamicrconparser)(`string` name)<br>generates an rcon parser that can be configured by script plugins |
| `IList`&lt;[`EFClient`](./sharedlibrarycoredatabasemodels-EFClient)&gt; | [`GetActiveClients`](#getactiveclients)() |
| [`IConfigurationHandler`](./sharedlibrarycoreinterfaces-IConfigurationHandlerT)&lt;[`ApplicationConfiguration`](./sharedlibrarycoreconfiguration-ApplicationConfiguration)&gt; | [`GetApplicationSettings`](#getapplicationsettings)() |
| [`ClientService`](./sharedlibrarycoreservices-ClientService) | [`GetClientService`](#getclientservice)() |
| `IList`&lt;[`IManagerCommand`](./sharedlibrarycoreinterfaces-IManagerCommand)&gt; | [`GetCommands`](#getcommands)() |
| [`ILogger`](./sharedlibrarycoreinterfaces-ILogger) | [`GetLogger`](#getlogger)(`long` serverId) |
| `IList`&lt;[`MessageToken`](./sharedlibrarycorehelpers-MessageToken)&gt; | [`GetMessageTokens`](#getmessagetokens)() |
| [`IPageList`](./sharedlibrarycoreinterfaces-IPageList) | [`GetPageList`](#getpagelist)()<br>provides a page list to add and remove from |
| [`PenaltyService`](./sharedlibrarycoreservices-PenaltyService) | [`GetPenaltyService`](#getpenaltyservice)() |
| `IList`&lt;[`Server`](./sharedlibrarycore-Server)&gt; | [`GetServers`](#getservers)() |
| `Task` | [`Init`](#init)() |
| `void` | [`QueueEvent`](#queueevent)([`CoreEvent`](./sharedlibrarycoreevents-CoreEvent) coreEvent)<br>queues an event for processing |
| `void` | [`RegisterSharedDatabaseOperation`](#registershareddatabaseoperation)(`Task`&lt;`IList`&gt; operation, `string` operationName) |
| `void` | [`RemoveCommandByName`](#removecommandbyname)(`string` name)<br>removes a command by its name |
| `Task` | [`Restart`](#restart)() |
| `Task` | [`Start`](#start)() |
| `Task` | [`Stop`](#stop)() |

## Details
### Methods
#### Init
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Factories/RConConnectionFactory.cs#L33)
```csharp
public Task Init()
```

#### Start
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Factories/RConConnectionFactory.cs#L19)
```csharp
public Task Start()
```

#### Stop
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Factories/ScriptCommandFactory.cs#L25)
```csharp
public Task Stop()
```

#### Restart
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Factories/ScriptCommandFactory.cs#L35)
```csharp
public Task Restart()
```

#### GetLogger
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Extensions/CommandExtensions.cs#L19)
```csharp
public ILogger GetLogger(long serverId)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `long` | serverId |   |

#### GetServers
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Extensions/CommandExtensions.cs#L16707566)
```csharp
public IList<Server> GetServers()
```

#### GetCommands
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Extensions/CommandExtensions.cs#L16707566)
```csharp
public IList<IManagerCommand> GetCommands()
```

#### GetMessageTokens
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Extensions/ScriptPluginExtensions.cs#L16707566)
```csharp
public IList<MessageToken> GetMessageTokens()
```

#### GetActiveClients
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Extensions/ScriptPluginExtensions.cs#L16707566)
```csharp
public IList<EFClient> GetActiveClients()
```

#### FindActiveClient
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Extensions/StartupExtensions.cs#L24)
```csharp
public EFClient FindActiveClient(EFClient client)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`EFClient`](./sharedlibrarycoredatabasemodels-EFClient) | client |   |

#### GetApplicationSettings
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/Extensions/StartupExtensions.cs#L16707566)
```csharp
public IConfigurationHandler<ApplicationConfiguration> GetApplicationSettings()
```

#### GetClientService
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/BaseEventParser.cs#L129)
```csharp
public ClientService GetClientService()
```

#### GetPenaltyService
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/BaseEventParser.cs#L127)
```csharp
public PenaltyService GetPenaltyService()
```

#### GetPageList
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/BaseEventParser.cs#L127)
```csharp
public IPageList GetPageList()
```
##### Summary
provides a page list to add and remove from

##### Returns


#### ExecuteSharedDatabaseOperation
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/BaseEventParser.cs#L129)
```csharp
public Task<IList<T>> ExecuteSharedDatabaseOperation<T>(string operationName)
where T : 
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | operationName |   |

#### RegisterSharedDatabaseOperation
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/BaseEventParser.cs#L129)
```csharp
public void RegisterSharedDatabaseOperation(Task<IList> operation, string operationName)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Task`&lt;`IList`&gt; | operation |   |
| `string` | operationName |   |

#### GenerateDynamicRConParser
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/BaseEventParser.cs#L131)
```csharp
public IRConParser GenerateDynamicRConParser(string name)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | name | name of the RCon parser |

##### Summary
generates an rcon parser that can be configured by script plugins

##### Returns
new rcon parser instance

#### GenerateDynamicEventParser
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/BaseEventParser.cs#L131)
```csharp
public IEventParser GenerateDynamicEventParser(string name)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | name | name of the event parser |

##### Summary
Generates an event parser that can be configured by script plugins

##### Returns
new event parser instance

#### ExecuteEvent
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/BaseEventParser.cs#L133)
```csharp
public Task ExecuteEvent(GameEvent gameEvent)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`GameEvent`](./sharedlibrarycore-GameEvent) | gameEvent |   |

#### AddEvent
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/BaseEventParser.cs#L133)
```csharp
public void AddEvent(GameEvent gameEvent)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`GameEvent`](./sharedlibrarycore-GameEvent) | gameEvent | event to be processed |

##### Summary
queues an event for processing

#### QueueEvent
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/BaseEventParser.cs#L135)
```csharp
public void QueueEvent(CoreEvent coreEvent)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`CoreEvent`](./sharedlibrarycoreevents-CoreEvent) | coreEvent |   |

##### Summary
queues an event for processing

#### AddAdditionalCommand
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/BaseEventParser.cs#L135)
```csharp
public void AddAdditionalCommand(IManagerCommand command)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IManagerCommand`](./sharedlibrarycoreinterfaces-IManagerCommand) | command |  |

##### Summary
adds an additional (script) command to the command list

#### RemoveCommandByName
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/EventParsers/BaseEventParser.cs#L138)
```csharp
public void RemoveCommandByName(string name)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | name | name of command |

##### Summary
removes a command by its name

### Properties
#### Commands
```csharp
public IReadOnlyList<IManagerCommand> Commands { get; }
```

#### Plugins
```csharp
public IEnumerable<IPlugin> Plugins { get; }
```
##### Summary
enumerates the registered plugin instances

#### AdditionalRConParsers
```csharp
public IList<IRConParser> AdditionalRConParsers { get; }
```

#### AdditionalEventParsers
```csharp
public IList<IEventParser> AdditionalEventParsers { get; }
```

#### MiddlewareActionHandler
```csharp
public IMiddlewareActionHandler MiddlewareActionHandler { get; }
```

#### CommandInterceptors
```csharp
public IList<Func<GameEvent, bool>> CommandInterceptors { get; }
```

#### Version
```csharp
public string Version { get; }
```

#### TokenAuthenticator
```csharp
public ITokenAuthentication TokenAuthenticator { get; }
```

#### ExternalIPAddress
```csharp
public string ExternalIPAddress { get; }
```

#### CancellationToken
```csharp
public CancellationToken CancellationToken { get; }
```

#### IsRestartRequested
```csharp
public bool IsRestartRequested { get; }
```

#### IsRunning
```csharp
public bool IsRunning { get; }
```

#### ProcessingEvents
```csharp
public ConcurrentDictionary<long, GameEvent> ProcessingEvents { get; }
```

#### AlertManager
```csharp
public IAlertManager AlertManager { get; }
```

#### InteractionRegistration
```csharp
public IInteractionRegistration InteractionRegistration { get; }
```

### Events
#### OnGameEventExecuted
```csharp
public event EventHandler<GameEvent> OnGameEventExecuted
```
##### Summary
event executed when event has finished executing

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
