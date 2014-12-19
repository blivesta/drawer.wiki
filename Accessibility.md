## 1st tab + Enter key

**Skip to main content** via [bootstrap](http://getbootstrap.com/getting-started/#accessibility)

``` html
<body class="drawer drawer-right site-home">
  <a class="sr-only sr-only-focusable" href="#content">Skip to main content</a>

  <header>
    <nav>
      navigation
    </nav>
  </header>

  <main id="content" class="masthead" role="main">
    content
  </main>
</body>
```

## 2nd tab + Enter key
**toggle navigation**

``` html
<div class="drawer-header">
  <button type="botton" class="drawer-toggle drawer-hamberger">
    <span class="sr-only">toggle navigation</span> 
    <span class="hamberger"></span>
  </button>
</div>
```

### Toggle dropdown menu
**Enter** or **keyDown**

``` html
<ul>
  <li class="dropdown drawer-dropdown"><a href="#" data-toggle="dropdown" role="button" aria-expanded="false">Demo <span class="caret"></span></a>
    <ul class="dropdown-menu" role="menu">
    <li><a href="./">base</a></li>
    </ul>
  </li>
</ul>
```