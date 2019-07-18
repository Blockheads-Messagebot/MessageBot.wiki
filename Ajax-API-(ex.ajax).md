# Note: This tutorial covers the OLD bot, version 6.x. For the current 7.x bot see [here](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)

Used to make Ajax requests easily. Can be accessed through `extension.ajax.<function>`. All functions here return a promise. 

Note: `paramObj` only accepts shallow objects. 

### xhr(protocol, url = '/', paramObj = {})
The most basic function, resolves with the result of the request. 

### get(url = '/', paramObj = {})
Gets a page and resolves with the result. 

### getJSON(url = '/', paramObj = {})
Gets a page and resolves with the result parsed as JSON. 

### post(url = '/', paramObj = {})
Sends a POST request to `url` and resolves with the result. 

### postJSON(url = '/', paramObj = {})
Sends a POST request to `url` and resolves with the result parsed as JSON.
