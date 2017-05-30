The TabManager class can be used to handle navigation between tabs in a page. It's documentation page is [here](http://bibliofile.github.io/Blockheads-MessageBot/classes/tabmanager.html).

For those who learn best through examples, here is a quick demo of how to use it, if you are using it in an extension you should use appropriately namespaced selectors: 

Structure:
```html
<nav></nav>
<main></main>
```

Styles:
```css
main > div:not(.visible) {
    display: none;
}
nav span.is-active {
    color: red;
}
```

Initialization: 
```javascript
let tabs = new TabManager(document.querySelector('nav'), document.querySelector('main'));
let content = tabs.addTab('Something');
content.innerHTML = 'Hi';
```

The class creates `<span>` elements for each nav item, and `<details>` elements for tab groups. 