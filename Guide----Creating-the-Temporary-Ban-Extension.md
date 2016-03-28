This guide uses the 5.1 version of the bot, which has not yet been released. To make it work on older versions of the bot, simply add `new` before the MessageBotExtension statement. 

**Review needed. This page may contain errors.**

## Creating the Temporary Ban Extension
#### Goals 
- Create a command which will ban a user for a certain amount of time and then unban them. 
- Create a command which clears the temporary blacklist
- Create a settings tab which lets the world owner change how long users are banned when using the temporary ban command.

Begin by creating an new extension object. Note that the parameter passed to the function is the same as the name of our variable. This is important for reasons explained later.

```JavaScript
var biblio_tempban = MessageBotExtension('biblio_tempban');
```

In order to reduce the typing needed and remove the need to worry about global variables, it is easiest to do all other initialization within an IIFE. If you are unfamiliar with these, I advise reading [this](https://github.com/getify/You-Dont-Know-JS/blob/master/scope%20&%20closures/ch3.md#invoking-function-expressions-immediately) first.

All further code can be assumed to exist within this function.
```JavaScript
(function() {
    //Code here
}.bind(biblio_tempban)());
```

First, let's ensure that the extension is launched every time the bot is launched. 

```JavaScript
this.setAutoLaunch(true);
```

Now, let's add a settings tab to provide helpful information about the extension and a place to change values.

First, add the settings tab. The parameter passed is the title of the tab which will be displayed to the user.

```JavaScript
this.addSettingsTab('Temporary Bans');
```

Next, add a HTML string to the innerHTML of the tab, `this.settingsTab` refers to the `<div>` element which contains the page.

```JavaScript
this.settingsTab.innerHTML = '<h3>Info</h3><p>All staff can use this command to temporarily ban players. If the bot is taken offline before the player is due to be unbanned, they will be unbanned when the bot is next launched. Staff cannot be banned using this command.</p><p>The following commands have been added:</p><h3>Commands</h3><ul style="margin-left: 20px;"><li>/TEMP-BAN player_name_or_ip - Bans the player for X minutes (defined below).</li><li>/CLEAR-TEMP-BANLIST - (admin only) Clears the temporary banlist and unbans everyone who is temporarily banned.</li></ul><h3>Options</h3><p>Ban time (minutes): <input type="number" min="1" max="999"/></p>';
```

Next, let's fetch our stored configuration (if any) and fill a default value for the ban time. Note that the localStorage item is postfixed with the `worldId` variable so that bans are unique to this server. 

```JavaScript
var config = localStorage.getItem('biblio_tempban_preferences' + window.worldId);
config = (config === null) ? {time: 10, bans: {}} : JSON.parse(config);
this.banTime = config.time;
this.bans = config.bans;
this.settingsTab.querySelector('input[type="number"]').value = this.banTime;
```

While we are here, let's define a function to save our current configuration to the browser. 

```JavaScript
this.saveConfig = function saveConfig() {
    localStorage.setItem('biblio_tempban_preferences' + window.worldId, 
                         JSON.stringify({time: this.banTime, bans: this.bans}));
};
```

And also a function that will be called whenever the user changes the configuration. This could be combined with the above function, but for the sake of performance, it is better to leave them as two functions. 

```JavaScript
this.configChanged = function() {
    var banTime = Number(this.settingsTab.querySelector('input[type="number"]').value);
    this.banTime = (isNaN(banTime)) ? 10 : banTime;
    this.saveConfig();
};
```

Now, let's define a function which will watch for new chat and apply bans as needed.

```JavaScript
this.checkTempBan = function(data) {
    //Note: data will resemble this: {name: "SERVER", message"Hi there!", safe: true}
    if (this.bot.checkGroup('Staff', data.name)) { //Only bother checking commands if the message sender is staff
        if (data.message.toLocaleUpperCase().indexOf('/TEMP-BAN') === 0) {
            var name = data.message.split(' ').splice(1).join(' ');
            if (!this.bot.checkGroup('Staff', name)) { //Make sure we don't try to ban a staff member as the command is executed with admin privileges and mods can use it.
                this.bans[name] = Date.now() + 60000 * this.banTime; //Once we have passed this time in the future, we can unban "name"
                this.bot.core.send('/ban ' + name); //Actually do the ban
                this.saveConfig();
            }
        } else if (data.message.toLocaleUpperCase().indexOf('/CLEAR-TEMP-BLACKLIST') === 0) {
            if (this.bot.checkGroup('Admin', data.name)) {
                this.unbanAll();
            }
        }
    }
};

this.unbanAll = function unbanAll() {
    Object.keys(this.bans).forEach(function(key) {
        this.bot.core.send('/unban ' + key); //There are better ways to do this, but this is the easiest way.
    }.bind(this));
    this.bans = {};
    this.saveConfig();
}
```

Now let's create a check which will automatically unban people who have served their time. It will run once per 30 seconds after being called for the first time. 

The initial check that `biblio_tempban` exists is worth noting. If the user uninstalls the extension, we need to detect that and automatically stop checking for bans. Rather than muddling through whether or not this will still be defined, we also just use the `biblio_tempban` variable here instead of `this`

```JavaScript
this.unbanChecker = function() {
    if (typeof biblio_tempban == 'object') {
        Object.keys(biblio_tempban.bans).forEach(function(key) {
            if (biblio_tempban.bans[key] < Date.now()) {
                biblio_tempban.bot.core.send('/unban ' + key);
                delete biblio_tempban.bans[key];
                biblio_tempban.saveToBrowser();
            }
        });
        setTimeout(biblio_tempban.unbanChecker, 30000);
    }
};
```

Now that we have defined almost everything, let's add our event listeners, chat listeners, and start checking for bans that have expired. 

The `addTriggerListener` function will let us automatically call the `checkTempBan` function whenever someone says something in chat. We do the same thing for messages by the server by adding the same function by using addServerListener. These accept two arguments, the first is a unique identifier for the listening function, the second is the function that should be called whenever that event occurs. This format is followed in all add[something]Listener functions in the bot.

```JavaScript
this.settingsTab.addEventListener('change', this.configChanged.bind(this), false);
this.addTriggerListener('checkTempBan', this.checkTempBan.bind(this));
this.unbanChecker();
```

But what if the user decides to uninstall this extension? We don't want to leave data in the user's browser, taking up space. We can define an `uninstall` function which the bot will call if the user decides to uninstall our extension. Note that we can't use `this` within this function as we have no guarantee that it will refer to the extension. 

```JavaScript
this.uninstall = function() {
    biblio_tempban.removeTriggerListener('checkTempBan');
    biblio_tempban.unbanAll(); //This isn't perfect, it only unbans those on our list for this server, but it's better than nothing... 
    Object.keys(localStorage).forEach(function(key) { 
        if (key.indexOf('biblio_tempban_preferences') === 0) {
            localStorage.removeItem(key);
        }
    });
};
```

We are finished! If you have followed everything up there, and not just copied and pasted, then you should have a fairly solid understanding of how to create an extension and listen to chat. Below is the extension with all of the code combined. 


```JavaScript
var biblio_tempban = MessageBotExtension('biblio_tempban');

(function() {
    this.setAutoLaunch(true);
    
    this.addSettingsTab('Temporary Bans');
    this.settingsTab.innerHTML = '<h3>Info</h3><p>All staff can use this command to temporarily ban players. If the bot is taken offline before the player is due to be unbanned, they will be unbanned when the bot is next launched. Staff cannot be banned using this command.</p><p>The following commands have been added:</p><h3>Commands</h3><ul style="margin-left: 20px;"><li>/TEMP-BAN player_name_or_ip - Bans the player for X minutes (defined below).</li><li>/CLEAR-TEMP-BANLIST - (admin only) Clears the temporary banlist and unbans everyone who is temporarily banned.</li></ul><h3>Options</h3><p>Ban time (minutes): <input type="number" min="1" max="999"/></p>';
    
    var config = localStorage.getItem('biblio_tempban_preferences' + window.worldId);
    config = (config === null) ? {time: 10, bans: {}} : JSON.parse(config);
    this.banTime = config.time;
    this.bans = config.bans;
    this.settingsTab.querySelector('input[type="number"]').value = this.banTime;
    
    this.saveConfig = function saveConfig() {
    localStorage.setItem('biblio_tempban_preferences' + window.worldId, 
                         JSON.stringify({time: this.banTime, bans: this.bans}));
    };
    
    this.configChanged = function() {
        var banTime = Number(this.settingsTab.querySelector('input[type="number"]').value);
        this.banTime = (isNaN(banTime)) ? 10 : banTime;
        this.saveConfig();
    };
    
    this.checkTempBan = function(data) {
        //Note: data will resemble this: {name: "SERVER", message"Hi there!", safe: true}
        if (this.bot.checkGroup('Staff', data.name)) { //Only bother checking commands if the message sender is staff
            if (data.message.toLocaleUpperCase().indexOf('/TEMP-BAN') === 0) {
                var name = data.message.split(' ').splice(1).join(' ');
                if (!this.bot.checkGroup('Staff', name)) { //Make sure we don't try to ban a staff member as the command is executed with admin privileges and mods can use it.
                    this.bans[name] = Date.now() + 60000 * this.banTime; //Once we have passed this time in the future, we can unban "name"
                    this.bot.core.send('/ban ' + name); //Actually do the ban
                    this.saveConfig();
                }
            } else if (data.message.toLocaleUpperCase().indexOf('/CLEAR-TEMP-BLACKLIST') === 0) {
                if (this.bot.checkGroup('Admin', data.name)) {
                    this.unbanAll(); //Also called by the uninstall function later so pulled out into a separate function.
                }
            }
        }
    };

    this.unbanAll = function unbanAll() {
        Object.keys(this.bans).forEach(function(key) {
            this.bot.core.send('/unban ' + key); //There are better ways to do this, but this is the easiest way.
        }.bind(this));
        this.bans = {};
        this.saveConfig();
    }
    
    this.unbanChecker = function() {
        if (typeof biblio_tempban == 'object') {
            Object.keys(biblio_tempban.bans).forEach(function(key) {
                if (biblio_tempban.bans[key] < Date.now()) {
                    biblio_tempban.bot.core.send('/unban ' + key);
                    delete biblio_tempban.bans[key];
                    biblio_tempban.saveToBrowser();
                }
            });
            setTimeout(biblio_tempban.unbanChecker, 30000);
        }
    };
    
    this.settingsTab.addEventListener('change', this.configChanged.bind(this), false);
    this.addTriggerListener('checkTempBan', this.checkTempBan.bind(this));
    this.unbanChecker();
    
    this.uninstall = function() {
        biblio_tempban.removeTriggerListener('checkTempBan');
        biblio_tempban.unbanAll(); //This isn't perfect, it only unbans those on our list for this server, but it's better than nothing... 
        Object.keys(localStorage).forEach(function(key) { 
            if (key.indexOf('biblio_tempban_preferences') === 0) {
                localStorage.removeItem(key);
            }
        });
    };
}.bind(biblio_tempban)());
```