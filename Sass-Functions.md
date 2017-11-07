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
.example {
  border-radius: br('2');
}
```

### Output
```css
.example {
  border-radius: 5px;
}
```

***

## Box Shadow
### Dependencies
* [Box Shadow Settings](sass-settings#box-shadow)

### Function
```scss
/*
 |--------------------------------------------------------------------------
 |  Box Shadow
 |--------------------------------------------------------------------------
 */

@function boxshadow($key) {
  @if map-has-key($bk-boxshadows, $key) {
    @return map-get($bk-boxshadows, $key);
  }

  @warn "Unknown '#{$key}' in #{map-keys($bk-boxshadows)}";
  @return null;
}

// Shorthand Version
@function bs($key) {
  @return boxshadow($key);
}
```
### Usage
```scss
.example {
  box-shadow: bs('2');
}
```

### Output
```css
.example {
  box-shadow: 0 3px 6px rgba(0, 0, 0, 0.08), 0 3px 6px rgba(0, 0, 0, 0.12);
}
```

***

## Calc EM

### Function
```scss
/*
 |--------------------------------------------------------------------------
 |  Calc EM
 |--------------------------------------------------------------------------
 */

$bk-browserContext: 16;

@function calc-em($pixels, $context: $bk-browserContext) {
  @if (unitless($pixels)) {
    $pixels: $pixels * 1px;
  }

  @if (unitless($context)) {
    $context: $context * 1px;
  }

  @return $pixels / $context * 1em;
}
```

### Usage
```scss
.example {
  font-size: calc-em(32px);
}
```

### Output
```css
.example {
  font-size: 2em;
}
```

***

## Calc REM

### Function
```scss
/*
 |--------------------------------------------------------------------------
 |  Calc REM
 |--------------------------------------------------------------------------
 */

$bk-browserContext: 16;

@function calc-rem($pixels, $context: $bk-browserContext) {
  @if (unitless($pixels)) {
    $pixels: $pixels * 1px;
  }

  @if (unitless($context)) {
    $context: $context * 1px;
  }

  @return $pixels / $context * 1rem;
}

```

### Usage
```scss
.example {
  font-size: calc-rem(32px);
}
```

### Output
```css
.example {
  font-size: 2rem;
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
.example {
  foo: br('2');
}
```

### Output
```css
.example {
  border-radius: 5px;
}
```
