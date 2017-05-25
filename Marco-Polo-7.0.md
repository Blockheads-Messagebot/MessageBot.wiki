### Goals
0. Create an extension
0. Listen to chat in the server
0. Send chat messages

### Distribution note
Extensions can be loaded from anywhere, so long as you know the URL. However, to create an extension which can automatically launch when the bot is loaded, you need an account on GitHub. Once you have an account on GitHub you can log in to [http://blockheadsfans.com/messagebot](http://blockheadsfans.com/messagebot) with it. This tutorial will assume you have a github account.

### Tutorial
This tutorial assumes you have a working knowledge of JavaScript. If you do not, much of the code found here will be confusing.

The first step when creating an extension should be to decide what you want to do, in this case, given our goals, we will be creating an extension that acts much like a simplified version of the bot's built in triggers. 

**When someone says `/marco` in chat, our extension should respond with `polo`.**

Simple enough, let's start by creating a new extension. `MessageBot` is in the global scope when your extension is loaded. Your extension ID should be in the form of `<github name>/<extension name>`. Case does not matter and will be normalized to lowercase by the bot. 

```JavaScript
MessageBot.registerExtension('Bibliofile/marcopolo', function(ex, world) {
    //Todo
});
```
All of your extension's functionality should go inside the callback function passed to `MessageBot.registerExtension`. 

Let's start with listening to chat. To do this we need to decide what type of chat we want to listen to. The bot separates chat into five different categories. 

- Commands - Messages that start with `/` (and not with `/(space)`)
- Joins - When players join the server.
- Leaves - When players leave the server.
- Messages - Any and all chat from both the server and from players. (Including commands)
- Other - Everything else. 

In this case since we want to look for `/marco` we could use either the command listener or the messages listener. For this tutorial and in general when adding a command it is better to use a command listener. Begin by checking [the World class docs](http://bibliofile.github.io/Blockheads-MessageBot/classes/world.html) for the listener. We see that the world class has a property called `onCommand` with the following signature:

`onCommand: SimpleEvent<object> = new SimpleEvent<{player: Player, command: string, args: string}>()`

`SimpleEvent` is an event manager class that is similar to Node.JS's built in [EventEmitter](https://nodejs.org/api/events.html#events_class_eventemitter). The class has two methods that we are interested in, [subscribe](http://bibliofile.github.io/Blockheads-MessageBot/classes/simpleevent.html#subscribe), and [unsubscribe](http://bibliofile.github.io/Blockheads-MessageBot/classes/simpleevent.html#unsubscribe). (Shortcuts: `sub`, `unsub`). The `<{player: Player, command: string, args: string}>` part of the definition means that the callback that we pass to the `subscribe` method will be called with an object that will have a `player` property, a `command` property, and an `args` property. The `player` property will be an instance of the [Player](http://bibliofile.github.io/Blockheads-MessageBot/classes/player.html) class but we won't need it for this extension.

Let's add a listener function to the extension.

```JavaScript
MessageBot.registerExtension('Bibliofile/marcopolo', function(ex, world) {
    function marcoChecker({command}) {
        //Todo
    }
});
```

In the above function I've used destructuring to just grab what we are interested in, the command. Destructuring isn't supported by all browsers yet so if you use it the extension needs to be run through [Babel](https://babeljs.io) to transform the code for older browsers. Below is an alternative which doesn't need to be run through Babel.

```JavaScript
MessageBot.registerExtension('Bibliofile/marcopolo', function(ex, world) {
    function marcoChecker(event) {
        var command = event.command;
        //Todo
    }
});
```

Now let's subscribe to the event that we are interested in so that the `marcoChecker` function will be called whenever someone uses a command in chat. 

```JavaScript
MessageBot.registerExtension('Bibliofile/marcopolo', function(ex, world) {
    function marcoChecker(event) {
        var command = event.command;
        //Todo
    }
    
    world.onCommand.subscribe(marcoChecker);
});
```

Okay, now that that's done, let's respond to /marco. To do this we call the `ex.bot.send(message)` function. 

Note: Alternatively, we could have called `world.send`, but this is generally a bad idea for extensions to do since it prevents messages from being split if the user has enabled splitting messages. Additionally, if you want to replace variables in the message easily, the bot's send function can make this easier.

```JavaScript
MessageBot.registerExtension('Bibliofile/marcopolo', function(ex, world) {
    function marcoChecker({command}) {
        if (command.toLocaleLowerCase() == 'marco') {
            ex.bot.send('Polo!');
        }
    }
    
    world.onCommand.subscribe(marcoChecker);
});
```

At this point, you have code which will run. Go give it a shot! Start the bot, open your developer tools (Try pressing F12), and paste the above code into the console tab. Then type `/marco` in chat. If all went well, you will get "Polo!" as a response.

---

Though the extension works right now, it is not complete. No one but you can use it! To publish it so others can install it, just a few more things need to be added. First, let's add an uninstall function. This function should remove any listeners, remove any tabs added to the bot, and remove any stored data from the browser's storage. In this extension, we just need to remove the listener. 

```JavaScript
MessageBot.registerExtension('Bibliofile/marcopolo', function(ex, world) {
    function marcoChecker({command}) {
        if (command.toLocaleLowerCase() == 'marco') {
            ex.bot.send('Polo!');
        }
    }
    
    world.onCommand.subscribe(marcoChecker);

    ex.uninstall = function() {
        world.onCommand.unsubscribe(marcoChecker);
    }
});
```

Congratulations! You have now created a basic extension which can be published. To publish an extension go to [blockheadsfans.com/messagebot](http://blockheadsfans.com/messagebot/) and log in. Now go to the Dashboard page and click New Extension. Enter a name and description of your choice. The extension ID should be the same as the ID specified in your extension code. If it is different than any exports from your extension will be harder to use for other developers. In this example your ID should be `marcopolo`, your github name will automatically be added to the beginning on the site.

Once you create an extension you can load it into your bot by going to the extensions page, clicking on "Load By ID/URL", and entering `<your name>/<extension id>`. If you want the extension to be listed, please contact me through the Blockheads Forums [here](http://forums.theblockheads.net/new-message?username=Bibliophile&title=MessageBot%20Extension).