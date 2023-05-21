# ApplicationManager `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph IW4MAdmin.Application
  IW4MAdmin.Application.ApplicationManager[[ApplicationManager]]
  end
  subgraph SharedLibraryCore.Interfaces
  SharedLibraryCore.Interfaces.IManager[[IManager]]
  class SharedLibraryCore.Interfaces.IManager interfaceStyle;
  end
SharedLibraryCore.Interfaces.IManager --> IW4MAdmin.Application.ApplicationManager
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `IList`&lt;[`IEventParser`](../../sharedlibrarycore/interfaces/IEventParser.md)&gt; | [`AdditionalEventParsers`](#additionaleventparsers) | `get` |
| `IList`&lt;[`IRConParser`](../../sharedlibrarycore/interfaces/IRConParser.md)&gt; | [`AdditionalRConParsers`](#additionalrconparsers) | `get` |
| [`IAlertManager`](../../sharedlibrarycore/interfaces/IAlertManager.md) | [`AlertManager`](#alertmanager) | `get` |
| `CancellationToken` | [`CancellationToken`](#cancellationtoken) | `get` |
| `IList`&lt;`Func`&lt;[`GameEvent`](../../sharedlibrarycore/GameEvent.md), `bool`&gt;&gt; | [`CommandInterceptors`](#commandinterceptors) | `get, set` |
| `IReadOnlyList`&lt;[`IManagerCommand`](../../sharedlibrarycore/interfaces/IManagerCommand.md)&gt; | [`Commands`](#commands) | `get` |
| `string` | [`ExternalIPAddress`](#externalipaddress) | `get, private set` |
| [`IInteractionRegistration`](../../sharedlibrarycore/interfaces/IInteractionRegistration.md) | [`InteractionRegistration`](#interactionregistration) | `get` |
| `bool` | [`IsInitialized`](#isinitialized) | `get, private set` |
| `bool` | [`IsRestartRequested`](#isrestartrequested) | `get, private set` |
| `bool` | [`IsRunning`](#isrunning) | `get, private set` |
| [`ILogger`](../../sharedlibrarycore/interfaces/ILogger.md) | [`Logger`](#logger) | `get` |
| [`IMiddlewareActionHandler`](../../sharedlibrarycore/interfaces/IMiddlewareActionHandler.md) | [`MiddlewareActionHandler`](#middlewareactionhandler) | `get` |
| `IEnumerable`&lt;[`IPlugin`](../../sharedlibrarycore/interfaces/IPlugin.md)&gt; | [`Plugins`](#plugins) | `get` |
| `ConcurrentDictionary`&lt;`long`, [`GameEvent`](../../sharedlibrarycore/GameEvent.md)&gt; | [`ProcessingEvents`](#processingevents) | `get` |
| `List`&lt;[`Server`](../../sharedlibrarycore/Server.md)&gt; | [`Servers`](#servers) | `get` |
| `DateTime` | [`StartTime`](#starttime) | `get, private set` |
| [`ITokenAuthentication`](../../sharedlibrarycore/interfaces/ITokenAuthentication.md) | [`TokenAuthenticator`](#tokenauthenticator) | `get` |
| `string` | [`Version`](#version) | `get` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`AddAdditionalCommand`](#addadditionalcommand)([`IManagerCommand`](../../sharedlibrarycore/interfaces/IManagerCommand.md) command) |
| `void` | [`AddEvent`](#addevent)([`GameEvent`](../../sharedlibrarycore/GameEvent.md) gameEvent) |
| `Task` | [`ExecuteEvent`](#executeevent)([`GameEvent`](../../sharedlibrarycore/GameEvent.md) newEvent) |
| `Task`&lt;`IList`&lt;`T`&gt;&gt; | [`ExecuteSharedDatabaseOperation`](#executeshareddatabaseoperation)(`string` operationName) |
| [`EFClient`](../../sharedlibrarycore/database/models/EFClient.md) | [`FindActiveClient`](#findactiveclient)([`EFClient`](../../sharedlibrarycore/database/models/EFClient.md) client) |
| [`IEventParser`](../../sharedlibrarycore/interfaces/IEventParser.md) | [`GenerateDynamicEventParser`](#generatedynamiceventparser)(`string` name) |
| [`IRConParser`](../../sharedlibrarycore/interfaces/IRConParser.md) | [`GenerateDynamicRConParser`](#generatedynamicrconparser)(`string` name) |
| `IList`&lt;[`EFClient`](../../sharedlibrarycore/database/models/EFClient.md)&gt; | [`GetActiveClients`](#getactiveclients)() |
| [`IConfigurationHandler`](../../sharedlibrarycore/interfaces/IConfigurationHandlerT.md)&lt;[`ApplicationConfiguration`](../../sharedlibrarycore/configuration/ApplicationConfiguration.md)&gt; | [`GetApplicationSettings`](#getapplicationsettings)() |
| [`ClientService`](../../sharedlibrarycore/services/ClientService.md) | [`GetClientService`](#getclientservice)() |
| `IList`&lt;[`IManagerCommand`](../../sharedlibrarycore/interfaces/IManagerCommand.md)&gt; | [`GetCommands`](#getcommands)() |
| [`ILogger`](../../sharedlibrarycore/interfaces/ILogger.md) | [`GetLogger`](#getlogger)(`long` serverId) |
| `IList`&lt;[`MessageToken`](../../sharedlibrarycore/helpers/MessageToken.md)&gt; | [`GetMessageTokens`](#getmessagetokens)() |
| [`IPageList`](../../sharedlibrarycore/interfaces/IPageList.md) | [`GetPageList`](#getpagelist)() |
| [`PenaltyService`](../../sharedlibrarycore/services/PenaltyService.md) | [`GetPenaltyService`](#getpenaltyservice)() |
| `IList`&lt;[`Server`](../../sharedlibrarycore/Server.md)&gt; | [`GetServers`](#getservers)() |
| `Task` | [`Init`](#init)() |
| `void` | [`QueueEvent`](#queueevent)([`CoreEvent`](../../sharedlibrarycore/events/CoreEvent.md) coreEvent) |
| `void` | [`RegisterSharedDatabaseOperation`](#registershareddatabaseoperation)(`Task`&lt;`IList`&gt; operation, `string` operationName) |
| `void` | [`RemoveCommandByName`](#removecommandbyname)(`string` commandName) |
| `Task` | [`Restart`](#restart)() |
| `Task` | [`Start`](#start)() |
| `Task` | [`Stop`](#stop)() |

## Details
### Inheritance
 - [
`IManager`
](../../sharedlibrarycore/interfaces/IManager.md)

### Constructors
#### ApplicationManager
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/ApplicationManager.cs#L58)
```csharp
public ApplicationManager(ILogger<ApplicationManager> logger, IMiddlewareActionHandler actionHandler, IEnumerable<IManagerCommand> commands, ITranslationLookup translationLookup, IConfigurationHandler<CommandConfiguration> commandConfiguration, IConfigurationHandler<ApplicationConfiguration> appConfigHandler, IGameServerInstanceFactory serverInstanceFactory, IEnumerable<IPlugin> plugins, IParserRegexFactory parserRegexFactory, IEnumerable<IRegisterEvent> customParserEvents, ICoreEventHandler coreEventHandler, IScriptCommandFactory scriptCommandFactory, IDatabaseContextFactory contextFactory, IMetaRegistration metaRegistration, IScriptPluginServiceResolver scriptPluginServiceResolver, ClientService clientService, IServiceProvider serviceProvider, ChangeHistoryService changeHistoryService, ApplicationConfiguration appConfig, PenaltyService penaltyService, IAlertManager alertManager, IInteractionRegistration interactionRegistration, IEnumerable<IPluginV2> v2PLugins)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ILogger`&lt;[`ApplicationManager`](iw4madmin/application/ApplicationManager.md)&gt; | logger |   |
| [`IMiddlewareActionHandler`](../../sharedlibrarycore/interfaces/IMiddlewareActionHandler.md) | actionHandler |   |
| `IEnumerable`&lt;[`IManagerCommand`](../../sharedlibrarycore/interfaces/IManagerCommand.md)&gt; | commands |   |
| [`ITranslationLookup`](../../sharedlibrarycore/interfaces/ITranslationLookup.md) | translationLookup |   |
| [`IConfigurationHandler`](../../sharedlibrarycore/interfaces/IConfigurationHandlerT.md)&lt;[`CommandConfiguration`](../../sharedlibrarycore/configuration/CommandConfiguration.md)&gt; | commandConfiguration |   |
| [`IConfigurationHandler`](../../sharedlibrarycore/interfaces/IConfigurationHandlerT.md)&lt;[`ApplicationConfiguration`](../../sharedlibrarycore/configuration/ApplicationConfiguration.md)&gt; | appConfigHandler |   |
| [`IGameServerInstanceFactory`](../../sharedlibrarycore/interfaces/IGameServerInstanceFactory.md) | serverInstanceFactory |   |
| `IEnumerable`&lt;[`IPlugin`](../../sharedlibrarycore/interfaces/IPlugin.md)&gt; | plugins |   |
| [`IParserRegexFactory`](../../sharedlibrarycore/interfaces/IParserRegexFactory.md) | parserRegexFactory |   |
| `IEnumerable`&lt;[`IRegisterEvent`](../../sharedlibrarycore/interfaces/IRegisterEvent.md)&gt; | customParserEvents |   |
| [`ICoreEventHandler`](../../sharedlibrarycore/interfaces/ICoreEventHandler.md) | coreEventHandler |   |
| [`IScriptCommandFactory`](../../sharedlibrarycore/interfaces/IScriptCommandFactory.md) | scriptCommandFactory |   |
| [`IDatabaseContextFactory`](../../data/abstractions/IDatabaseContextFactory.md) | contextFactory |   |
| [`IMetaRegistration`](../../sharedlibrarycore/interfaces/IMetaRegistration.md) | metaRegistration |   |
| [`IScriptPluginServiceResolver`](../../sharedlibrarycore/interfaces/IScriptPluginServiceResolver.md) | scriptPluginServiceResolver |   |
| [`ClientService`](../../sharedlibrarycore/services/ClientService.md) | clientService |   |
| `IServiceProvider` | serviceProvider |   |
| [`ChangeHistoryService`](../../sharedlibrarycore/services/ChangeHistoryService.md) | changeHistoryService |   |
| [`ApplicationConfiguration`](../../sharedlibrarycore/configuration/ApplicationConfiguration.md) | appConfig |   |
| [`PenaltyService`](../../sharedlibrarycore/services/PenaltyService.md) | penaltyService |   |
| [`IAlertManager`](../../sharedlibrarycore/interfaces/IAlertManager.md) | alertManager |   |
| [`IInteractionRegistration`](../../sharedlibrarycore/interfaces/IInteractionRegistration.md) | interactionRegistration |   |
| `IEnumerable`&lt;[`IPluginV2`](../../sharedlibrarycore/interfaces/IPluginV2.md)&gt; | v2PLugins |   |

### Methods
#### ExecuteEvent
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Server.cs#L106)
```csharp
public virtual async Task ExecuteEvent(GameEvent newEvent)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`GameEvent`](../../sharedlibrarycore/GameEvent.md) | newEvent |   |

#### GetServers
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/ApplicationManager.cs#L230)
```csharp
public virtual IList<Server> GetServers()
```

#### GetCommands
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/ApplicationManager.cs#L235)
```csharp
public virtual IList<IManagerCommand> GetCommands()
```

#### Init
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Server.cs#L110)
```csharp
public virtual async Task Init()
```

#### Start
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Server.cs#L114)
```csharp
public virtual async Task Start()
```

#### Stop
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Server.cs#L115)
```csharp
public virtual async Task Stop()
```

#### Restart
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Server.cs#L118)
```csharp
public virtual async Task Restart()
```

#### GetLogger
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/ApplicationManager.cs#L653)
```csharp
public virtual ILogger GetLogger(long serverId)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `long` | serverId |   |

#### GetMessageTokens
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/ApplicationManager.cs#L658)
```csharp
public virtual IList<MessageToken> GetMessageTokens()
```

#### GetActiveClients
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/ApplicationManager.cs#L663)
```csharp
public virtual IList<EFClient> GetActiveClients()
```

#### FindActiveClient
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/ApplicationManager.cs#L16707566)
```csharp
public virtual EFClient FindActiveClient(EFClient client)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`EFClient`](../../sharedlibrarycore/database/models/EFClient.md) | client |   |

#### GetClientService
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/ApplicationManager.cs#L674)
```csharp
public virtual ClientService GetClientService()
```

#### GetPenaltyService
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/ApplicationManager.cs#L679)
```csharp
public virtual PenaltyService GetPenaltyService()
```

#### GetApplicationSettings
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/ApplicationManager.cs#L684)
```csharp
public virtual IConfigurationHandler<ApplicationConfiguration> GetApplicationSettings()
```

#### AddEvent
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/ApplicationManager.cs#L689)
```csharp
public virtual void AddEvent(GameEvent gameEvent)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`GameEvent`](../../sharedlibrarycore/GameEvent.md) | gameEvent |   |

#### QueueEvent
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/ApplicationManager.cs#L694)
```csharp
public virtual void QueueEvent(CoreEvent coreEvent)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`CoreEvent`](../../sharedlibrarycore/events/CoreEvent.md) | coreEvent |   |

#### GetPageList
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/ApplicationManager.cs#L699)
```csharp
public virtual IPageList GetPageList()
```

#### GenerateDynamicRConParser
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/ApplicationManager.cs#L704)
```csharp
public virtual IRConParser GenerateDynamicRConParser(string name)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | name |   |

#### GenerateDynamicEventParser
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/ApplicationManager.cs#L712)
```csharp
public virtual IEventParser GenerateDynamicEventParser(string name)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | name |   |

#### ExecuteSharedDatabaseOperation
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/SharedLibraryCore/Server.cs#L133)
```csharp
public virtual async Task<IList<T>> ExecuteSharedDatabaseOperation<T>(string operationName)
where T : 
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | operationName |   |

#### RegisterSharedDatabaseOperation
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/ApplicationManager.cs#L726)
```csharp
public virtual void RegisterSharedDatabaseOperation(Task<IList> operation, string operationName)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Task`&lt;`IList`&gt; | operation |   |
| `string` | operationName |   |

#### AddAdditionalCommand
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/ApplicationManager.cs#L16707566)
```csharp
public virtual void AddAdditionalCommand(IManagerCommand command)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IManagerCommand`](../../sharedlibrarycore/interfaces/IManagerCommand.md) | command |   |

#### RemoveCommandByName
[*Source code*](https://github.com/RaidMax/IW4M-Admin/blob/release/pre/Application/ApplicationManager.cs#L16707566)
```csharp
public virtual void RemoveCommandByName(string commandName)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | commandName |   |

### Properties
#### Servers
```csharp
public List<Server> Servers { get; }
```

#### Logger
```csharp
public ILogger Logger { get; }
```

#### IsRunning
```csharp
public virtual bool IsRunning { get; private set; }
```

#### IsInitialized
```csharp
public bool IsInitialized { get; private set; }
```

#### StartTime
```csharp
public DateTime StartTime { get; private set; }
```

#### Version
```csharp
public virtual string Version { get; }
```

#### AdditionalRConParsers
```csharp
public virtual IList<IRConParser> AdditionalRConParsers { get; }
```

#### AdditionalEventParsers
```csharp
public virtual IList<IEventParser> AdditionalEventParsers { get; }
```

#### CommandInterceptors
```csharp
public IList<Func<GameEvent, bool>> CommandInterceptors { get; set; }
```

#### TokenAuthenticator
```csharp
public virtual ITokenAuthentication TokenAuthenticator { get; }
```

#### CancellationToken
```csharp
public virtual CancellationToken CancellationToken { get; }
```

#### ExternalIPAddress
```csharp
public virtual string ExternalIPAddress { get; private set; }
```

#### IsRestartRequested
```csharp
public virtual bool IsRestartRequested { get; private set; }
```

#### MiddlewareActionHandler
```csharp
public virtual IMiddlewareActionHandler MiddlewareActionHandler { get; }
```

#### ProcessingEvents
```csharp
public virtual ConcurrentDictionary<long, GameEvent> ProcessingEvents { get; }
```

#### Plugins
```csharp
public virtual IEnumerable<IPlugin> Plugins { get; }
```

#### InteractionRegistration
```csharp
public virtual IInteractionRegistration InteractionRegistration { get; }
```

#### Commands
```csharp
public virtual IReadOnlyList<IManagerCommand> Commands { get; }
```

#### AlertManager
```csharp
public virtual IAlertManager AlertManager { get; }
```

### Events
#### OnGameEventExecuted
```csharp
public event EventHandler<GameEvent> OnGameEventExecuted
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
