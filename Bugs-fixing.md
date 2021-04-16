The following bugs were found in the application code:
## Bug which not allows adding new todos to the list (simple typo bug).
LOCATION: controller.js line 95
```JavaScript
Controller.prototype.adddItem = function (title) {
```
has been changed into
```JavaScript
Controller.prototype.addItem = function (title) {
```
## Bug which may leads to potential conflict between duplicate IDs (ID for new todos has been generated randomly which could leads to create duplicated ID's).
LOCATION: store.js starting from line 84
```JavaScript
var newId = "";
var charset = "0123456789";
for (var i = 0; i < 6; i++) {
  newId += charset.charAt(Math.floor(Math.random() * charset.length));
}
```
has been changed into
```JavaScript
var newId = Date.now();
```
## Console log displayed message when user delete todo (unnessesary code and console log).
LOCATION: controller.js starting from line 165
```JavaScript
items.forEach(function(item) {
  if (item.id === id) {
    console.log("Element with ID: " + id + " has been removed.");
  }
);
```
Peace of code above has been removed

## Missing id in input tag for toggle-all label (label is binded together with an id of HTML element) which prevent toggle all todos to completed works properly.
LOCATION: index.html line 16
```html
<input class="toggle-all" type="checkbox">
```
has been changed into
```html
<input id="toggle-all" class="toggle-all" type="checkbox">
```