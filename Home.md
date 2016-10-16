#That Utility, Though

The utility library is the foundation of the `voli-api` providing these lower level classes: `Util`, `$Util`, `Manager`, `EventSystem`, and `Pool`. 

#Populate All The Things

$Util adds some simple extensions to `jQuery`. One of the most powerful is `$.fn.populate`. It appropriately populates every common HTML element that has a `name` or `data-name` attribute (you should use `data-name` when `name` is improper syntax). 

```html
<input type="text" name="userName"/>
```
```js
$('input[name="userName"]').populate("Kyle");
```

You can go ahead and extend or override `$.fn.populate`'s rules, too.

```js
// you can override default api behaviour
// such as how <select>s are populated
$Util.populate.select = function(data){
   $(this).val(data)
          .prop('disabled', false)
          .addClass('green');	    
};
// or add new behaviours, to <strong> for example
$Util.populate.strong = function(data){
   $(this).html(data)
          .addClass('blink');
};
// or to elements with a data-tag="hidden" attribute
$Util.populate.hidden = function(data){
   $(this).html(data)
          .fadeIn();
};
```

`$.fn.populateChildren` can take an object of data and find each HTML child element to populate automatically. It will match the data object's keys with `name` or `data-name` attributes, and populate those elements with the data object's values. 