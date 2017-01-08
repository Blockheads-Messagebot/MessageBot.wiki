This document assumes that the variables mentioned are accessed by an extension through `ex.*`. 

### Changes from 6.0.x to 6.1.x

Bot:
- `bot.checkGroup` has been depricated and will be removed in 6.2. Use `world.isAdmin`, `world.isMod`, etc. instead.
- `bot.world` has been depricated and will be removed in 6.2. Use `world` instead.
- `bot.ui`, `bot.hook`, `bot.api`, `bot.storage`, `bot.preferences`, have been removed. These APIs should be accessed by extensions through `ex.*`.

World: 
- Added.
 
UI: 
- `ui.addMessageToConsole` has been depricated and will be removed in 6.2. Use `ex.console.write` instead.

Hook: 
- `hook.on` has been added as an alias of `hook.listen`. 
- `hook.fire` has been added as an alias of `hook.check`. 
- `hook.update` has been depricated and will be removed in 6.2.

Ajax: 
- `ajax.xhr` has been depricated and will be removed in 6.2.

Api: 
- `api.send` will now correctly throw an error when a message fails to send. In most (read all) cases `bot.send` should be used instead. 

MessageBotExtension: 
- `MessageBotExtension.isLoaded` has been added to check if an extension is currently loaded. 
- `MessageBotExtension.install(id)` has been added to install extensions. This should not be used without the user's consent.
- `MessageBotExtension.uninstall(id)` has been added to uninstall extensions. This should not be used without the user's consent. 