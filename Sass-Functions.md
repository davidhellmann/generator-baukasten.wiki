# Table of contents
* [Border Radius](#border-radius)

***

## Border Radius
### Dependencies
* [Border Radius Settings](sass-settings#border-radius)

### Function
```scss
/*
 |--------------------------------------------------------------------------
 |  Border Radius
 |--------------------------------------------------------------------------
 */

@function borderradius($key) {
  @if map-has-key($bk-borderradius, $key) {
    @return map-get($bk-borderradius, $key);
  }

  @warn "Unknown '#{$key}' in #{map-keys($bk-borderradius)}";
  @return null;
}

// Shorthand Version
@function br($key) {
  @return borderradius($key);
}
```

### Usage
```scss
.card {
  @include br('2');
}
```

### Output
```css
.card {
  border-radius: 5px;
}
```

***

## __NAME__
### Dependencies
* [SAMPLE__TEXT](__LINK__)

### Function
```scss
  __MISSING__
```
### Usage
```scss
.card {
  @include br('2');
}
```

### Output
```css
.card {
  border-radius: 5px;
}
```

***

## __NAME__
### Dependencies
* [SAMPLE__TEXT](__LINK__)

### Function
```scss
  __MISSING__
```

### Usage
```scss
.card {
  @include br('2');
}
```

### Output
```css
.card {
  border-radius: 5px;
}
```
