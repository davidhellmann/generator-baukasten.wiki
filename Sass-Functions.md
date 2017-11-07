# Table of contents
* [Border Radius](#border-radius)

***

## Border Radius
### Dependencies
* [Border Radius Settings](sass-settings#border-radius)

### Mixin
```scss
/* -------------------------------------------------- */
/*    Border Radius
/* -------------------------------------------------- */

@function borderradius($key) {
  @if map-has-key($dh-borderradius, $key) {
    @return map-get($dh-borderradius, $key);
  }

  @warn "Unknown '#{$key}' in #{map-keys($dh-borderradius)}";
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
