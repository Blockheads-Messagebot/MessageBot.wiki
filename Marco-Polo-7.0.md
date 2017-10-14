### Goals
0. Create an extension
0. Listen to chat in the server
0. Send chat messages

### Distribution note
Extensions can be loaded from anywhere, so long as you know the URL of the repository that lists it. However, to create an extension which can automatically launch when the bot is loaded, you need an account on GitHub. Once you have an account on GitHub, you can submit a pull request to [this repo](https://github.com/Blockheads-Messagebot/Extensions) with your extension info to have it show up in the default bot.

### Tutorial
This tutorial assumes you have a working knowledge of JavaScript. If you do not, much of the code found here will be confusing. I do not assume any knowledge of Typescript (Though it is used, and I will explain the very basics).

The first step when creating an extension should be to decide what you want to do, in this case, given our goals, we will be creating an extension that acts much like a simplified version of the bot's built in triggers. 

**When someone says `/marco` in chat, our extension should respond with `polo`.**

Simple enough, let's start by creating a new extension. For simplicity and compatibility with both the browser bot and any bots loaded through a terminal, it is highly recommended that you support both Node.js require and fall back on globals if it does not exist. This can be done manually by wrapping all code below in the following wrapper, or by using the [BHMB-Starter](https://github.com/bibliofile/BHMB-Starter) repo.

```javascript
(function (global, factory) {
    typeof exports === 'object' && typeof module !== 'undefined' ? factory(require('@bhmb/bot')) :
    typeof define === 'function' && define.amd ? define(['@bhmb/bot'], factory) :
    (factory(global['@bhmb/bot']));
}(this, (function (bot) { 'use strict';
    const MessageBot = bot.MessageBot
    // Your code here
})))
```

For the rest of this tutorial, I'll assume you are using the starter repo.

Open up the `src/index.ts` file, you will see the following, I have added some comments explaining the different parts. 

```typescript
// Import is essentially `require`, but is the ECMAScript standard
import { MessageBot } from '@bhmb/bot'
import { UIExtensionExports } from '@bhmb/ui'

// message is a string, you can also load .css and .html files like this
import message from './message.txt'

// Register an extension, this will not create your extension (unless developer mode is turned on)
// 'bibliofile/starter' is your extension ID - change this to an extension ID of your choice. 
// It is recommended to prefix the ID with your name / Github username, but is not required.
MessageBot.registerExtension('bibliofile/starter', function(ex) {
  // ex.bot.send is used to send chat to the server, it accepts two arguments
  // argument 1: the message to send as a string
  // argument 2: any parameters to replace, for example sending "{{id}}" 
  //   and passing the object { id: 'hi' } will result in "hi" being sent.
  ex.bot.send(message)

  // You can access other extension exports using ex.bot.getExports 
  // and passing in the extension ID.
  // Do not assume that the extension has loaded or your code will likely break.
  // In this case, if the UI extension is not loaded, just return as we can't do any more
  let ui = ex.bot.getExports('ui') as UIExtensionExports | undefined
  if (!ui) return

  // notify creates a notification that will go away after a few seconds without 
  // requiring interaction with the user. 
  // To see what other methods you can use, take a look at the UIExtensionExports interface
  // at https://github.com/Blockheads-Messagebot/UI/blob/master/src/index.ts
  ui.notify('It works!')
})
```

All of your extension's functionality should go inside the callback function passed to `MessageBot.registerExtension`. 

Let's start with listening to chat. To do this we need to decide what type of chat we want to listen to. The bot separates chat into five different categories. 

- Commands - Messages that start with `/` (and not with `/(space)`)
- Joins - When players join the server.
- Leaves - When players leave the server.
- Messages - Any and all chat from both the server and from players. (Including commands)
- Other - Everything else. 

In this case since we want to look for `/marco` we could use either the command helper or the messages listener. For this tutorial and in general when adding a command it is better to use a command helper. Begin by checking [the World class docs](https://blockheads-messagebot.github.io/MessageBot/classes/world.html) we see that there is an `addCommand` method that makes adding a command to the world very simple. It's signature is the following.

`addCommand(command: string, listener: (player: Player, args: string) => void): void`

This means that the `addCommand` function takes two arguments and returns nothing. The first argument is a string, the command to add. The second argument is a listener function that takes two arguments. The first argument of the listener function is a [`Player`](https://blockheads-messagebot.github.io/MessageBot/classes/player.html), and the second is an string containing the arguments sent by a player in game. 

For this extension we won't need either of these, so just ignore them for now. Let's add the listener. I've removed everything that we don't need to keep the code short.

```typescript
import { MessageBot } from '@bhmb/bot'

MessageBot.registerExtension('Bibliofile/marcopolo', function(ex, world) {
    ex.world.addCommand('marco', function(player, args) {
        ex.bot.send('Polo!')
    });
});
```

Note: Alternatively, we could have called `world.send`, but this is generally a bad idea for extensions to do since it prevents messages from being split if the user has enabled splitting messages. Additionally, if you want to replace variables in the message easily, the bot's send function can make this easier.

At this point, you have code which will run. Go give it a shot! Start the bot, open your developer tools (Try pressing F12), and paste the built code (`npm run build`) into the console tab. Then type `/marco` in chat. If all went well, you will get "Polo!" as a response. If you haven't set up a build system yet, here's the full code:

```javascript
(function (global, factory) {
    typeof exports === 'object' && typeof module !== 'undefined' ? factory(require('@bhmb/bot')) :
    typeof define === 'function' && define.amd ? define(['@bhmb/bot'], factory) :
    (factory(global['@bhmb/bot']));
}(this, (function (bot) { 'use strict';
    const MessageBot = bot.MessageBot
    MessageBot.registerExtension('bibliofile/marcopolo', function(ex, world) {
        world.addCommand('marco', function(player, args) {
            ex.bot.send('Polo!')
        })
    })
})))
```

---

Though the extension works right now, it is not complete. No one but you can use it! To publish it so others can install it, just a few more things need to be added. First, let's add a `remove` function. This function should remove any listeners, and remove any tabs added to the bot. In this extension, we just need to remove the listener. 

Note: The `remove` function is new in 7.0. Previously only the `uninstall` function was available. The `uninstall` function still exists, but you should only modify it if you need to remove additional information from the browser. It will already clear any storage.

```JavaScript
import { MessageBot } from '@bhmb/bot'

MessageBot.registerExtension('Bibliofile/marcopolo', function(ex, world) {
    ex.world.addCommand('marco', function(player, args) {
        ex.bot.send('Polo!')
    });

    ex.remove = function() {
        world.removeCommand('marco')
    }
});
```

Getting started challenges:
1. Only reply to `/marco` if the owner types it in chat
2. Only reply if a mod types it in chat
3. Add a second command, `/echo` that lets the player pass an argument to the command which will be sent back to them. For example:
```text
PLAYER: /echo Hello!
SERVER: Player said "Hello!"
```
4. Add a command `/count` that tells a player how many times they have typed the command in, for example:
```text
PLAYER: /count
SERVER: You have typed /count 1 time(s)
PLAYER: /count
SERVER: You have typed /count 2 time(s)
```
5. Store the number of times a player has typed `/count` between bot launches using the `ex.storage` property. The documentation for the class is here: [Storage](https://blockheads-messagebot.github.io/MessageBot/classes/storage.html).