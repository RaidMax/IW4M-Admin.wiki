# JS SCRIPTING IS BEING DEPRECATED.
# Use the new scripting functionality: ["C# 'Scripting'"](https://github.com/RaidMax/IW4M-Admin/wiki/C%23-Script-Plugin-Development-Guide) 


You can extend the functionality of IW4MAdmin by writing your own plugins.

### NuGet Package
The NuGet package for **IW4MAdmin's** "Shared Library" can be obtained from the [NuGet Gallery](https://www.nuget.org/packages/RaidMax.IW4MAdmin.SharedLibraryCore)
Referencing this package will give you the ability to write plugins against **IW4MAdmin's** core library.
### Code
**IW4MAdmin's** functionality can be extended by writing additional plugins in C#.  
Each class library must implement the [IPluginV2](sharedlibrarycoreinterfaces-IPluginV2) interface.   
See the existing [plugins](https://github.com/RaidMax/IW4M-Admin/tree/release/pre/Plugins) for examples.
### JavaScript
**IW4MAdmin** functionality can also be extended using JavaScript.
The JavaScript parser supports these [ECMA Features](https://github.com/sebastienros/jint#supported-features).
JavaScript plugins use C# classes behind the scenes and as such there is interop between the C# backing.
### Plugin Object Template
In order to be properly parsed by the JavaScript engine, every plugin must conform to the following template.

```js
const init = (registerNotify, serviceResolver, config) => {
    return plugin;
};

const plugin = {
    author: 'Author',
    version: '1.0',
    name: 'PluginName'
}

const commands = [];
```

### Template Example/Breakdown
```javascript
const init = (registerNotify, serviceResolver, config) => {
    registerNotify('IManagementEventSubscriptions.ClientStateInitialized', (clientEvent, _) => plugin.onClientEnteredMatch(clientEvent));
    plugin.onLoad(serviceResolver, config);
    return plugin;
};
```
##### Arguments
| Name | Description |
| --- | --- |
| registerNotify | Helper to subscribe to events  |
| serviceResolver | [IScriptPluginServiceResolver](sharedlibrarycoreinterfaces-IScriptPluginServiceResolver) |
| config | [ScriptPluginConfigurationWrapper](iw4madminapplicationpluginscript-ScriptPluginConfigurationWrapper) |

##### `registerNotify` event sources
[IManagementEventSubscriptions](sharedlibrarycoreinterfacesevents-IManagementEventSubscriptions)  
[IGameServerEventSubscriptions](sharedlibrarycoreinterfacesevents-IGameServerEventSubscriptions)  
[IGameEventSubscriptions](sharedlibrarycoreinterfacesevents-IGameEventSubscriptions)  

---

```javascript
const plugin = {
    author: 'Raidmax',
    version: '1.0',
    name: 'Example PLugin',
    eventManager: null,
    onLoad: function(serviceResolver, config) {
        // use pseudo dependency injection to get IManager
	    this.eventManager = serviceResolver.resolveService('IManager');
    },
    requestExecuteCommand: function(command, server) {
	    const serverEvents = importNamespace('SharedLibraryCore.Events.Server');
        const requestEvent = new serverEvents.ServerCommandExecuteRequested(command, server);
        requestEvent.timeoutMs = 2000;
        requestEvent.source = this.name;

        // queue our request on the event manager
	    this.eventManager.queueEvent(requestEvent);
    }
}
```
[IManager](sharedlibrarycoreinterfaces-IManager)  
[ServerCommandExecuteRequested](sharedlibrarycoreeventsserver-ServerCommandRequestExecuteEvent)  
[IPluginV2](sharedlibrarycoreinterfaces-IPluginV2)

---
```javascript
const commands = [{
    name: 'example',
    description: 'executes example command',
    alias: 'ex',
    permission: 'User',
    targetRequired: false,
    arguments: [],
    execute: (gameEvent) => {
        plugin.requestExecuteCommand('example', gameEvent.owner);
    }
}];
```
[IManagerCommand](sharedlibrarycoreinterfaces-IManagerCommand)  
[Permission](datamodelsclientefclient-Permission)  
[GameEvent](sharedlibrarycore-GameEvent)

---

### Live Reloading
Thanks to JavaScript's flexibility and parsability, the plugin importer scans the plugins folder and reloads the JavaScript plugins on demand as they're modified. This allows faster development/testing/debugging.

## [Additional Examples](https://github.com/RaidMax/IW4M-Admin/tree/release/pre/Plugins/ScriptPlugins)