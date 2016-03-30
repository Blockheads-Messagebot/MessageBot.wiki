### Advanced Options

This page covers the advanced options on the general settings tab. 

#### Parse Triggers as RegEx

This lets you use regex in your triggers instead of a simple text/wildcard system. As the bot is built in JavaScript, the [MDN RegExp documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp#Special_characters_meaning_in_regular_expressions) is worth reviewing.

A few examples:
te[0-9]st <--- this will match "te0st" or "te7st" but not "teZst"
noob|newb <--- this will match "noob" or "newb", but not "nooooob"

Do not include the starting or ending / commonly used in RegEx. If you do it will be treated literally.

The bot will automatically add the "i" flag. 

[This page is invaluable](http://regexr.com/).

#### Disable Whitespace Trimming

By default, triggers are modified to remove likely typos. If you put "hello " as a trigger, you likely meant "hello". If you enable this, "hello " will be parsed as "hello ".