# Alerts

## Usage:
##### Alert — 
```html
<div class="alert $color">
  <b>Title</b>
  <p>Content</p>
</div>
```

##### Notice —
```html
<div class="notice $color">
  <b>Title</b> 
  <p>Content</p>
</div>
```

##### Dismissable — 
```html
<div class="notice $color" id="note">
  <div class="dismiss"> X </div>
    <b>Title</b> 
    <p>Content</p>
</div>
```

## Examples:
##### Scenarios on how this code may be used —
```html
<div class="alert error" id="note">
  <div class="dismiss">×</div>
    <b>Error:</b> 
    <p>Compile failed. Check error_log for details.</p>
</div>
```