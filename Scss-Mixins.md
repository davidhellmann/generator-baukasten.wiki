# Table of contents
* [Center](#center)
* [Clearfix](#clearfix)
* [Filter](#filter)
* [Fluid](#fluid)
* [Grid](#grid)
* [Offset](#offset)
* [Pull](#pull)
* [Push](#push)
* [Vertical Align](#vertical-align)
* [Vertical Horizontal Align](#vertical-horizontal-align)
* [Visually Hidden](#visually-hidden)
* [Webfont loaded](#wfloaded)

***

## Center
### Mixin

```scss
/*
 |--------------------------------------------------------------------------
 |  Center
 |--------------------------------------------------------------------------
 */

@mixin center {
  float: none;
  margin-left: auto;
  margin-right: auto;
}

```

### Usage
```scss
.example {
  @include center();
}
```

### Output
```css
.example {
  float: none;
  margin-left: auto;
  margin-right: auto;
}
```

***

## Clearfix
### Mixin
```scss
/*
 |--------------------------------------------------------------------------
 |  Clearfix
 |--------------------------------------------------------------------------
 */

@mixin clearfix {
  &:after {
    content: '' !important;
    display: block !important;
    clear: both !important;
  }
}
```

### Usage
```scss
.example {
  @include clearfix();
}
```

### Output
```css
.example {
  &:after {
    content: '' !important;
    display: block !important;
    clear: both !important;
  }
}
```

***

## Filter
### Mixin
```scss
/*
 |--------------------------------------------------------------------------
 |  FILTER
 |  https://dvcs.w3.org/hg/FXTF/raw-file/tip/filters/index.html
 |  grayscale      ex: filter: grayscale(100%);
 |  sepia          ex: filter: sepia(100%);
 |  saturate       ex: filter: saturate(0%);
 |  hue-rotate     ex: filter: hue-rotate(45deg);
 |  invert         ex: filter: invert(100%);
 |  brightness     ex: filter: brightness(15%);
 |  contrast       ex: filter: contrast(200%);
 |  blur           ex: filter: blur(2px);
 |--------------------------------------------------------------------------
 */

@mixin filter($filter-type, $filter-amount) {
  filter: $filter-type+unquote('(#{$filter-amount})');
}
```

### Usage
```scss
.example {
  @include filter(grayscale, 100%);
}
```

### Output
```css
.example {
  filter: filter: grayscale(100%);
}
```

***

## Fluid
### Mixin
```scss
/*
 |--------------------------------------------------------------------------
 |  Fluid Type
 |--------------------------------------------------------------------------
 */
/**
    More Infos: http://madebymike.com.au/writing/fluid-type-calc-examples/

    Single property
    html {
      @include fluid(14px, 18px, font-size);
    }

    Multiple properties with same values
    h1 {
      @include fluid(20px, 100px, padding-bottom padding-top);
    }
 */

@function strip-unit($value) {
  @return $value / ($value * 0 + 1);
}

@mixin fluid($min-value, $max-value, $properties: null, $min-vw: $bk-minWidth, $max-vw: $bk-maxWidth) {
  @if ($properties != null) {
    @each $property in $properties {
      #{$property}: $min-value;
    }

    @media screen and (min-width: $min-vw) {
      @each $property in $properties {
        #{$property}: calc(#{$min-value} + #{strip-unit($max-value - $min-value)} * (100vw - #{$min-vw}) / (#{strip-unit($max-vw - $min-vw)}));
      }
    }

    @media screen and (min-width: $max-vw) {
      @each $property in $properties {
        #{$property}: $max-value;
      }
    }
  }
}

// Shorthand Version
@mixin f($args...) {
  @include fluid($args...);
}
```

### Usage
```scss
.example {
  @include f(s(1), s(2), padding-left padding-right);
}
```

### Output
```css
.example {
    padding-left: 8px;
    padding-right: 8px;

    @media screen and (min-width: 320px) {
      @each $property in $properties {
        #{$property}: calc(8px + 8 * (100vw - 320px) / (1440 - 320));
      }
    }

    @media screen and (min-width: 1440px) {
      padding-left: 16px;
      padding-right: 16px;
    }
}
```

***

## Grid
### Dependencies
* [Grid Settings](scss-settings#grid)
* [Calc REM Function](scss-functions#calc-rem)

### Mixin
```scss
/*
 |--------------------------------------------------------------------------
 |  Space
 |--------------------------------------------------------------------------
 */
// Dependencies
@import 'tools.function.calc-rem';

@function space($key) {
  @return (calc-rem($bk-gutterWidth) * $key);
}

// Shorthand Version
@function s($key) {
  @return space($key);
}
```

### Usage
```scss
.example {
  padding: s('2');
}
```

### Output
```css
.example {
  padding: 16px;
}
```

***

## Offset
### Mixin
```scss
/* -------------------------------------------------- */
/*    Offset
/* -------------------------------------------------- */

@mixin offset($columns, $context: $bk-columns) {
  @if $columns > 0 {
    margin-left: calc(#{$columns} / #{$context} * 100%);
  } @else {
    margin-left: 0;
  }
}
```

### Usage
```scss
.example {
  @include offset(2);
}


.example2 {
  @include offset(2, 8);
}
```

### Output
```css
.example {
  margin-left: calc(2 / 12 * 100%);
}

.example2 {
  margin-left: calc(2 / 8 * 100%);
}
```

***

## Pull
### Mixin
```scss
/*
 |--------------------------------------------------------------------------
 |  Pull
 |--------------------------------------------------------------------------
 */

@mixin pull($columns, $context: $bk-columns) {
  position: relative;
  @if $columns == 0 {
    right: auto;
  } @else {
    right: calc(#{$columns} / #{$context} * 100%);
  }
}
```

### Usage
```scss
.example {
  @include pull(2);
}


.example2 {
  @include pull(2, 8);
}
```

### Output
```css
.example {
  right: calc(2 / 12 * 100%);
}

.example2 {
  right: calc(2 / 8 * 100%);
}
```

***

## Push
### Mixin
```scss
/*
 |--------------------------------------------------------------------------
 |  Push
 |--------------------------------------------------------------------------
 */

@mixin push($columns, $context: $bk-columns) {
  position: relative;
  @if $columns == 0 {
    left: auto;
  } @else {
    left: calc(#{$columns} / #{$context} * 100%);
  }
}
```

### Usage
```scss
.example {
  @include push(2);
}


.example2 {
  @include push(2, 8);
}
```

### Output
```css
.example {
  left: calc(2 / 12 * 100%);
}

.example2 {
  left: calc(2 / 8 * 100%);
}
```

***

## Vertical Align
### Mixin
```scss
/*
 |--------------------------------------------------------------------------
 |  Vertical Align
 |--------------------------------------------------------------------------
 */

@mixin valign {
  position: relative;
  top: 50%;
  transform: translateY(-50%);
}
```

### Usage
```scss
.example {
  @include valign();
}
```

### Output
```css
.example {
  position: relative;
  top: 50%;
  transform: translateY(-50%);
}
```

***

## Vertical Horizontal Center
### Mixin
```scss
/*
 |--------------------------------------------------------------------------
 |  Vertical Horizontal Center
 |--------------------------------------------------------------------------
 */

@mixin vhc {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
}
```

### Usage
```scss
.example {
  @include @include();
}
```

### Output
```css
.example {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
}
```

***

## Visually Hidden
### Mixin
```scss
/*
 |--------------------------------------------------------------------------
 |  Visually Hidden
 |--------------------------------------------------------------------------
 */

@mixin visuallyhidden() {
  border: 0 !important;
  clip: rect(0 0 0 0) !important;
  height: 1px !important;
  margin: -1px !important;
  overflow: hidden !important;
  padding: 0 !important;
  position: absolute !important;
  width: 1px !important;
}

// Shorthand Version
@mixin vh($args...) {
  @include visuallyhidden($args...);
}
```

### Usage
```scss
.example {
  @include visuallyhidden();
}
```

### Output
```css
.example {
  border: 0 !important;
  clip: rect(0 0 0 0) !important;
  height: 1px !important;
  margin: -1px !important;
  overflow: hidden !important;
  padding: 0 !important;
  position: absolute !important;
  width: 1px !important;
}
```

***

## Webfont loaded
### Mixin
```scss
/* -------------------------------------------------- */
/*    Web Font Loaded
/* -------------------------------------------------- */

@mixin webfontloaded($font) {
  .wf-loaded & {
    font-family: ff($font);
  }
}

// Shorthand Version
@mixin wf($args...) {
  @include webfontloaded($args...);
}
```

### Usage
```scss
.example {
  @include wf('base');
}
```

### Output
```css
.example {
  font-family: Arial, sans-serif;
}
```