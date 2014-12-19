(draft v2.2.0)

## Call the Drawer

``` javascript
$(document).ready(function() {
  $(".drawer").drawer();
});
```

## API Methods

``` javascript
// Open
$('#element').drawer('open');

// close
$('#element').drawer('close');

// toggle
$('#element').drawer('toggle');

// destroy
$('#element').drawer('destroy');
```

## Events

``` javascript
// Opened
$('#element').on('drawer.opened');

// Closed
$('#element').on('drawer.closed');
```

## Dropdown seletor
dropdown.js

``` javascript
var nav = '.drawer-nav'
```

## Dropdown hover
HTML footer

``` javascript
$('.drawer-dropdown-hover').hover(function(){ 
  $('[data-toggle="dropdown"]', this).trigger('click'); 
});
```