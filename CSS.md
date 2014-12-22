(draft v2.2.0)

## CSS

Drawer uses only fixed position. Not used absolute.
 
- Theme

``` css
.drawer-defult
.drawer-navbar-default
```

## LESS

drawer uses [grunt-autoprefixer](https://github.com/nDmitry/grunt-autoprefixer). 

> [Autoprefixer](https://github.com/postcss/autoprefixer) parses CSS and adds vendor-prefixed CSS properties using the Can I Use database.

## Deprecated off screen

If you want 'Off Screen(or Off Canvas)', Do not use left position. You need to be very careful with { left: -000px } in safari on iOS 8 only. 

