- Chrome
- Firefox
- Safari 
- Opera 
- IE 

> **note**
> - drawer mode: navbar IE7+
> - drawer mode: responsive IE7+
> - drawer mode: default IE9+

Global Web Browser stats by [w3counter](http://www.w3counter.com/globalstats.php).

## To consider [screen readers don’t use JavaScript](http://a11yproject.com/posts/myth-screen-readers-dont-use-javascript/). You can add the CSS and mordernizr.

**drawer-navbar.less**
``` css
.no-js .drawer-navbar-default ul li:hover .dropdown-menu {
  display: block;
}
```

** footer.html **
``` html
<script src="//cdnjs.cloudflare.com/ajax/libs/modernizr/2.8.3/modernizr.min.js"></script>

<script>
$(document).ready(function(){
  if( !modernizr.touch){
    $('.drawer-dropdown-hover').hover(function(){ 
      $('[data-toggle="dropdown"]', this).trigger('click'); 
    });
  };
});     
</script> 
```



