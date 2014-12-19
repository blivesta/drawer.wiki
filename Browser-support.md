(draft v2.2.0)

Drawer is designed to support the cross-browser. Compatible with IE7+ including old mobile browsers.
Global Web Browser stats by [Browser market share](http://www.netmarketshare.com/browser-market-share.aspx?qprid=2&qpcustomd=0).

- Chrome
- Firefox
- Safari
- Opera
- IE

 > - mode: navbar IE7+
 > - mode: responsive IE7+
 > - mode: default IE9+

### Conditional comment

``` javascript
<!--[if lt IE 9]>
<script async src="//cdn.jsdelivr.net/html5shiv/3.7.2/html5shiv.min.js"></script>
<script src="//cdn.jsdelivr.net/respond/1.4.2/respond.min.js"></script>
<![endif]-->
```

To consider [screen readers don’t use JavaScript](http://a11yproject.com/posts/myth-screen-readers-dont-use-javascript/). You can add the CSS, modernizr.js for dropdown menu.

**drawer-navbar.less**
``` css
.no-js .drawer-navbar-default ul li:hover .dropdown-menu {
  display: block;
}
```

If you want touch event on mobile browsers. You can add the mordernizr.js.

**footer.html**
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



