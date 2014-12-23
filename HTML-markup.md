(draft v2.2.0)

## Your navigation menu markup

Drawer markup can be used in various ways such as lovely sites: 

- [Awwwards](http://www.awwwards.com/)
- [HTML5 Doctor](http://html5doctor.com/)
- [A List Apart](http://alistapart.com/) 


## Step 1: Link required files

``` html
<!-- drawer css -->
<link rel="stylesheet" href="../css/drawer.min.css">

<!-- jquery & iscroll & dropdown -->
<script src="//ajax.googleapis.com/ajax/libs/jquery/1.11.0/jquery.min.js"></script>
<script src="//cdnjs.cloudflare.com/ajax/libs/iScroll/5.1.1/iscroll-min.js"></script>
<script src="//cdn.rawgit.com/ungki/bootstrap.dropdown/3.3.1/dropdown.min.js"></script>

<!-- drawer js -->
<script src="../dist/js/jquery.drawer.min.js"></script>
```

## Step 2: HTML markup

``` html
<body class="drawer drawer-right">

  <header role="banner">
  <div class="drawer-header">
    <button type="botton" class="drawer-toggle drawer-hamberger">
      <span class="sr-only">toggle navigation</span> 
      <span class="hamberger"></span>
    </button>
  </div>

  <div class="drawer-main drawer-default">
    <nav class="drawer-nav" role="navigation">
      <div class="drawer-brand"><a href="./">drawer</a></div>

      <ul>
        <li><a href="./base">base</a></li>
      </ul>

      <div class="drawer-footer"><span></span></div>
    </nav>
  </div>
  </header>

  <div class="drawer-overlay">
  <!-- content -->
  </div>

</body>
```

**Responsive markup**
- Left position

  ``` html
  <body class="drawer drawer-left drawer-responsive">
  ...
  </body>
  ```

- Right position

  ``` html
  <body class="drawer drawer-right drawer-responsive">
  ...
  </body>
  ```

**Navbar markup**
- basic

  ``` html
  <!-- relative navbar -->
  <body class="drawer drawer-left drawer-navbar">

  <!-- static navbar -->
  <body class="drawer drawer-left drawer-navbar drawer-static">

  <!-- fixed navbar -->
  <body class="drawer drawer-left drawer-navbar drawer-fixed">
  ```

## Example 

Fixed navbar & dropdown menu

``` html
<body class="drawer drawer-left drawer-navbar drawer-fixed">

  <header role="banner">
  <div class="drawer-header">
    ...
  </div>
  <div class="drawer-main drawer-navbar-default">
    <nav class="drawer-nav" role="navigation">
      <div class="drawer-brand"><a href="./">drawer</a></div>

      <ul>
        <li class="dropdown drawer-dropdown">
          <a href="#" data-toggle="dropdown" role="button" aria-expanded="false">Demo <span class="caret"></span></a>
          <ul class="dropdown-menu" role="menu">
          <li><a href="./">About</a></li>
        </ul>
        </li>
        <li class="dropdown drawer-dropdown-hover">
          ...
      </ul>

    ...
</body>
```

## Step 3: Call the Drawer

``` javascript
$(document).ready(function() {
  $(".drawer").drawer();
});
```