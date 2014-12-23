## Form tag

![drawer form](https://lh5.googleusercontent.com/-NwCOXQ-8J2A/VJlWPLrPnAI/AAAAAAAABck/D5gAT9lZljs/w714-h397-no/drawer-from.gif)

**Add HTML**

`in .drawer-main`

``` html
<form class="drawer-form drawer-form-right" role="search">
<label class="sr-only">search</label>
  <div class="drawer-input-group">
  <input type="text" class="drawer-input" placeholder="Search">
  </div>
  <button type="submit" class="drawer-form-btn">Submit</button>
 </form>
```

**Add CSS** 

`navbar.less`

``` css
.drawer-navbar-default {

  ... 

  .drawer-form {
    display: inline-block;
    float: none;
    margin: 10px 0;
    padding: 15px;
    border: 0;
    background-color: #ddd;
    &.drawer-form-right {
      float: none;
    }
    .drawer-input-group {
      float: left;
      .drawer-input {
        height:25px;
        width: auto;
        padding: 0 10px;
        border: 0;
      }
    }
    .drawer-form-btn {
      float: left;
      padding: 0 12px;
      height: 25px;
      font-weight: normal;
      text-align: center;
      white-space: nowrap;
      vertical-align: middle;
      -ms-touch-action: manipulation;
      touch-action: manipulation;
      cursor: pointer;
      border: 0;
      background-color: #d5d5d5;
    }
  }
}
```

`responsive.less`

``` css
@media (min-width: 768px) {
  .drawer-navbar-default {

  ...

    .drawer-form {
    float: left;
    margin: 0;
    padding: 10px 15px;
    background-color: #ddd;
      &.drawer-form-right {
        float: right;
      }
      .drawer-input-group {
         .drawer-input {
          height: 30px;
          width: 100px;
        }
      }
      .drawer-form-btn {
        height: 30px;
      }
    }
  }
}
```



