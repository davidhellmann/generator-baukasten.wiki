# Table of contents
* [Border Radius](#border-radius)
* [Box Shadow](#box-shadow)
* [Calc EM](#calc-em)
* [Calc REM](#calc-rem)
* [Color](#color)
* [Ease](#ease)
* [Font Family](#font-family)
* [Power](#power)
* [Space](#space)

***

## Border Radius
### Dependencies
* [Border Radius Settings](scss-settings#border-radius)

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
* [Box Shadow Settings](scss-settings#box-shadow)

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
* [Color Settings](scss-settings#colors)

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
* [Ease Settings](scss-settings#Easings)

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

## Font Family
### Dependencies
* [Font Families Settings](scss-settings#font-families)

### Function
```scss
/*
 |--------------------------------------------------------------------------
 |  Font Families
 |--------------------------------------------------------------------------
 */

@function fontfamily($key) {
  @if map-has-key($bk-fontfamilies, $key) {
    @return map-get($bk-fontfamilies, $key);
  }

  @warn "Unknown '#{$key}' in #{map-keys($bk-fontfamilies)}";
  @return null;
}

// Shorthand Version
@function ff($key) {
  @return fontfamily($key);
}
```

### Usage
```scss
.example {
  font-family: ff('serif');
}
```

### Output
```css
.example {
  font-family: Georgia, "Times New Roman", Times, serif;
}
```

***

## Power

### Function
```scss
/*
 |--------------------------------------------------------------------------
 |  POW
 |--------------------------------------------------------------------------
 */

@function pow($number, $exponent) {
  @if (round($exponent) != $exponent) {
    @return exp($exponent * ln($number));
  }

  $value: 1;

  @if $exponent > 0 {
    @for $i from 1 through $exponent {
      $value: $value * $number;
    }
  } @else if $exponent < 0 {
    @for $i from 1 through -$exponent {
      $value: $value / $number;
    }
  }

  @return $value;
}

@function factorial($value) {
  $result: 1;

  @if $value == 0 {
    @return $result;
  }

  @for $index from 1 through $value {
    $result: $result * $index;
  }

  @return $result;
}

@function summation($iteratee, $input, $initial: 0, $limit: 100) {
  $sum: 0;

  @for $index from $initial to $limit {
    $sum: $sum + call($iteratee, $input, $index);
  }

  @return $sum;
}

@function exp-maclaurin($x, $n) {
  @return (pow($x, $n) / factorial($n));
}

@function exp($value) {
  @return summation('exp-maclaurin', $value, 0, 100);
}

@function ln-maclaurin($x, $n) {
  @return (pow(-1, $n + 1) / $n) * (pow($x - 1, $n));
}

@function ln($value) {
  $ten-exp: 1;
  $ln-ten: 2.30258509;

  @while ($value > pow(10, $ten-exp)) {
    $ten-exp: $ten-exp + 1;
  }

  @return summation(ln-maclaurin, $value / pow(10, $ten-exp), 1, 100) + $ten-exp * $ln-ten;
}
```

***

## Space
### Dependencies
* [Grid Settings](scss-settings#grid)
* [Calc REM Function](scss-functions#calc-rem)

### Function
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
