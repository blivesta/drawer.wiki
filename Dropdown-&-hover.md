## Dropdown

**Click & Touch**
``` html
<ul>
  <li class="dropdown drawer-dropdown"><a href="#" data-toggle="dropdown" role="button" aria-expanded="false">Title <span class="caret"></span></a>
    <ul class="dropdown-menu" role="menu">
    <li><a href="./">Menu</a></li>
  </ul>
</li>
```

**Click & Touch & hover for desktop**
``` html
<ul>
  <li class="dropdown drawer-dropdown-hover"><a href="#" data-toggle="dropdown" role="button" aria-expanded="false">Title <span class="caret"></span></a>
    <ul class="dropdown-menu" role="menu">
    <li><a href="./">Menu</a></li>
  </ul>
</li>
```

**hover javascript in your html footer**
``` javascript
$('.drawer-dropdown-hover').hover(function(){ 
  $('[data-toggle="dropdown"]', this).trigger('click'); 
});
```

**Seletor**

``` css
.drawer-dropdown
.drawer-dropdown-hover

or custom class of your platform menu
```





