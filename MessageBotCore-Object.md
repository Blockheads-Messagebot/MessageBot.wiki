This page describes each function and property available in the bot's core. All listed functions and properties can be accessed by extensions through `extension.core.property` or `extension.core.function`. If a mutator function is provided for a property, it should be used instead of changing the property directly. 

### Properties By Type
##### String
- `version` - Generally the same as `MessageBot.version`
- `worldName` - The name of the world the bot is running on.
- `ownerName` - The currently logged in portal user. 

##### Number
- `checkOnlineWait` - How long to wait in seconds before checking if the server is online if it goes offline.
- `chatMsgMaxCount` - Maximum number of messages to keep on the page. 
- `chatId` - ID used when fetching new messages to avoid redundant messages. Internally managed. 
- `postMessageReference` - Interval reference which is used to send at most one message per second.

##### Boolean
- `listening` - Whether or not the bot is polling for new chat.
- `_shouldListen` - Set by the listening control functions to signal the whether the bot should stop listening. 

##### Array
- `online` - The names of all online players, includes SERVER.
- `logs` - The lines in the log at time of launch. 
- `modList` - The names of the server's mods. Does not include mods who are also admins.
- `adminList` - The names of the server's admins. 
- `staffList` - A combination of `adminList` and `modList`
- `toSend` - Queued messages to send. 

##### Object
- `players` - All players who have joined the server. Format: `{NAME: {joins: 1, ip: '0.0.0.0', ips: ['0.0.0.0']}`
- `joinFuncs` - Listening functions for player joins. Format: `{listenerId: function(){}}`
- `leaveFuncs` - Listening functions for players leaving the server. Format: `{listenerId: function(){}}`
- `triggerFuncs` - Listening functions for chat from players. Format: `{listenerId: function(){}}`
- `serverFuncs` - Listening functions for chat from the portal. Format: `{listenerId: function(){}}`
- `otherFuncs` - Listening functions for unidentified message types. Format: `{listenerId: function(){}}`
- `sendChecks` - Listening functions to be called before sending anything. Format: `{listenerId: function(){}}`

### Functions

These are listed within groups according to their use.

##### Sending Chat
- `send(message)` - Adds `message` to the `toSend` array where it will automatically be passed through all `sendChecks` and then sent if it passes the checks. 
- `userSend(core)` - Attached to the send button on the page to let the user send messages. `core` is a reference to this object.
- `enterCheck(event, core)` - Attached to the input element on the page to let the user send messages, sends messages if they press return or enter. 

##### Receiving and Parsing Chat
- `pollChat(core)` - Checks for new chat messages using `chatId` and automatically calls `parseMessage` for each new message received. If it receives an error that the server is offline, it will delay calling itself according to the time specified in `checkOnlineWait`. If the server is online, and `_shouldListen` is true, then it will call itself 5 seconds later. `core` is a reference to this object.
- `checkOnline(core)` - Checks if the server is online, if it is, calls `startListening`. Otherwise, calls itself again according to the time specified in `checkOnlineWait`. `core` is a reference to this object.
- `parseMessage(message)` - Parses a string chat message and extracts the sender and the message if possible. It then calls the appropriate methods within the `joinFuncs`, `leaveFuncs`, `triggerFuncs`, `serverFuncs`, and `otherFuncs` objects. 

##### DOM Modification
- `addMsgToPage(msg)` - Accepts either a string or an object containing the properties `name` and `message`. Adds the message to the page either as a simple string, or with a potentially colored name based on the user group of `name`. 

##### Accessing Player Data
- `getIP(name)` - Returns `name`'s most recently used IP or false if `name` has never joined the server.
- `getJoins(name)` - Returns the number of times `name` has joined the server according to the server logs. 

##### Controlling the Core
- `startListening()` - If the core is not listening to chat, tells it to start listening, using the global `chatId` as a starting point. 
- `stopListening()` - Signals that the core should no longer listen to chat. 

##### Adding and Removing Listeners

All of these functions follow the same general pattern. 

If a listener is being added, then the function accepts two parameters. First, a string `uniqueId`. This will be used to identify the listener and can later be used to remove it. Second, a function `listener`. This must be a function which will be called whenever a message of the attached type is received. The function will return true if the listener has been successfully attached, or false if it fails. The listener function will be passed a single parameter following the pattern `{name: "SERVER", message: "Hello", safe: true}`. UniqueIds are not shared between listener types. 

- `addJoinListener(uniqueId, listener)` - When a player joins
- `addLeaveListener(uniqueId, listener)` - When a player leaves
- `addTriggerListener(uniqueId, listener)` - When a player says something
- `addServerListener(uniqueId, listener)` - When the server says something (contains messages sent from the portal)

There are two special listener cases. These listeners can be added in the same way as the other listeners, but will be passed a string rather than an object. **BeforeSendListeners must return a string to be sent or the message will not be sent.**

- `addOtherListener(uniqueId, listener)` - Called when the bot fails to parse the message.
- `addBeforeSendListener(uniqueId, listener)` - Called before anything is sent either through the console, by the bot, or by an extension. 

Removing listeners is easily done. Simply pass the `uniqueId` of the listener the appropriate function.  

- `removeJoinListener(uniqueId)`
- `removeLeaveListener(uniqueId)`
- `removeTriggerListener(uniqueId)`
- `removeServerListener(uniqueId)`
- `removeOtherListener(uniqueId)`
- `removeBeforeSendListener(uniqueId)`