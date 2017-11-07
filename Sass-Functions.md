# Table of contents
* [Border Radius](#border-radius)
* [Box Shadow](#box-shadow)
* [Calc EM](#calc-em)
* [Calc REM](#calc-rem)
* [Color](#color)
* [Ease](#ease)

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

## Color
### Dependencies
* [Color Settings](sass-settings#colors)

### Function
```scss
/*
 |--------------------------------------------------------------------------
 |  Colors
 |--------------------------------------------------------------------------
 */

@function color($key, $tone: base) {
  @if map-has-key($bk-colors, $key) {
    $getTone: map-get(map-get($bk-colors, $key), $tone);

    @if ($getTone != null) {
      @return map-get(map-get($bk-colors, $key), $tone);
    } @else {
      @warn "'#{$tone}' is not a valid tone in: '#{$key}'";
      @return null;
    }
  }

  @warn "'#{$key}' is not a valid color in: '$bk-colors'";
  @return null;
}

// Shorthand Version
@function c($key, $tone: base) {
  @return color($key, $tone);
}
```

### Usage
```scss
.example {
  color: c('red');

  &:hover {
    color: c('red', 'dark');
  }
}
```

### Output
```css
.example {
  color: #F44336;
}

.example:hover {
  color: #DB3C30
}
```

***

## Ease
### Dependencies
* [Ease Settings](sass-settings#Easings)

### Function
```scss
/*
 |--------------------------------------------------------------------------
 |  Easings
 |--------------------------------------------------------------------------
 */

@function ease($key) {
  @if map-has-key($bk-easings, $key) {
    @return map-get($bk-easings, $key);
  }

  @warn "Unknown '#{$key}' in #{map-keys($bk-easings)}";
  @return null;
}

// Shorthand Version
@function e($key) {
  @return ease($key);
}
```

### Usage
```scss
.example {
  transiton: all 1s ease('out-cubic');
}
```

### Output
```css
.example {
  transiton: all 1s cubic-bezier(0.215, 0.610, 0.355, 1.000);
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
