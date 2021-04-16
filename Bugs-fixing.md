There were 2 bugs in the code:
* One bug is a simple typo.
* One bug involves an introduction of potential conflict between duplicate IDs.

One of the bugs is severe enough that to-do items can't even be added!
There are also some improvements in the code that were made that aren't necessarily bugs.

The following corrections were made:
## simple typo that to-do items can't even be added.
LOCATION: controller.js line 95
```JavaScript
Controller.prototype.adddItem
```
Changed to
```JavaScript
Controller.prototype.addItem
```
## Bug which involves an introduction of potential conflict between duplicate IDs.
LOCATION: store.js starting from line 84
```JavaScript
var newId = "";
var charset = "0123456789";
for (var i = 0; i < 6; i++) {
  newId += charset.charAt(Math.floor(Math.random() * charset.length));
}
```
Replaced with
```JavaScript
var newId = Date.now();
```
## logging statements that may not be necessary.
LOCATION: controller.js starting from line 165
```JavaScript
items.forEach(function(item) {
  if (item.id === id) {
    console.log("Element with ID: " + id + " has been removed.");
  }
);
```
Was removed

## Missing id in input tag for toggle-all label (label is binded together with an id of HTML element) which prevent toggle all todos to completed works properly.
LOCATION: index.html line 16
```html
<input class="toggle-all" type="checkbox">
```
Changed to
```html
<input id="toggle-all" class="toggle-all" type="checkbox">
```