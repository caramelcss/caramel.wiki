# Navigation

## Usage:
##### Nav Bar — 
```html
<div class="nav bar">
  <ul>
    <li class="collapse"><i class="fa fa-bars"></i></li>
    <li><a href="#">Link</a></li>
    <li><a href="#">Link</a></li>
    <li class="dropdown-hover">
      <a href="#" class="dropdown">Dropdown <i class="fa fa-angle-down"></i></a>
      <ul>
        <li><a href="#">Link</a></li>
        <li><a href="#">Link</a></li>
      </ul>
    </li>
  </ul>
</div>
```

##### Pagination —
```html
<div class="nav page">
  <ul>
    <li><a href="#"> &lt; </a></li>
    <li><a href="#"> 1 </a></li>
    <li><a href="#"> 2 </a></li>
    <li><a href="#"> 3 </a></li>
    <li><a href="#"> &gt; </a></li>
  </ul>
</div>
```

##### Breadcrumbs —
```html
<div class="breadcrumbs">
  Link / Link / <a href="#">Link</a>
</div>
```

## Examples:
##### Scenarios on how this code may be used —
```html
<div class="nav bar">
  <ul>
    <li class="collapse"><i class="fa fa-bars"></i></li>
    <li><a href="index.html">Home</a></li>
    <li class="dropdown-hover">
      <a href="#" class="dropdown">About <i class="fa fa-angle-down"></i></a>
      <ul>
        <li><a href="staff.html">Team</a></li>
        <li><a href="faq.html">FAQ</a></li>
      </ul>
    </li>
    <li><a href="#">Contact</a></li>
  </ul>
</div>
```