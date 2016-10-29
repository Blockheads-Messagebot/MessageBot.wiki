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
