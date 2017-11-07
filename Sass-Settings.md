# Table of contents
* [Border Radius](#border-radius)
* [Box Shadows](#box-shadows)
* [Breakpoints](#breakpoints)
* [Colors](#colors)
* [Easings](#easings)
* [Font Families](#font-families)
* [Fonts](#fonts)
* [Grid](#grid)

***

## Border Radius
### Dependencies
* [Border Radius Function](sass-functions#border-radius)

```scss
/* -------------------------------------------------- */
/*    Border Radius
/* -------------------------------------------------- */

$border-radius-level-0: 0px;
$border-radius-level-1: 2px;
$border-radius-level-2: 5px;
$border-radius-level-3: 10px;
$border-radius-level-4: 25px;
$border-radius-level-5: 50px;

$dh-borderradius: (
  '0':      $border-radius-level-0,
  '1':      $border-radius-level-1,
  '2':      $border-radius-level-2,
  '3':      $border-radius-level-3,
  '4':      $border-radius-level-4,
  '5':      $border-radius-level-5,
);
```

***

## Box Shadows
### Dependencies
* [Box Shadow Function](sass-functions#box-shadow)
```scss
/* -------------------------------------------------- */
/*    Box Shadow
/* -------------------------------------------------- */

$box-shadow-level-0: none;
$box-shadow-level-1: 0 1px 3px rgba(0,0,0,0.06), 0 1px 2px rgba(0,0,0,0.12);
$box-shadow-level-2: 0 3px 6px rgba(0,0,0,0.08), 0 3px 6px rgba(0,0,0,0.12);
$box-shadow-level-3: 0 10px 20px rgba(0,0,0,0.10), 0 6px 6px rgba(0,0,0,0.12);
$box-shadow-level-4: 0 14px 28px rgba(0,0,0,0.12), 0 10px 10px rgba(0,0,0,0.11);
$box-shadow-level-5: 0 19px 38px rgba(0,0,0,0.15), 0 15px 12px rgba(0,0,0,0.11);

$dh-boxshadows: (
  '0':      $box-shadow-level-0,
  '1':      $box-shadow-level-1,
  '2':      $box-shadow-level-2,
  '3':      $box-shadow-level-3,
  '4':      $box-shadow-level-4,
  '5':      $box-shadow-level-5,
);
```

***

## Breakpoints
### Dependencies
* [Include Media](http://include-media.com/)

```scss
/*
 |--------------------------------------------------------------------------
 |  Breakpoints
 |--------------------------------------------------------------------------
 */
// Vendors
// Include Media Breakpoint Mixin
// URL: http://include-media.com/
@import '~include-media/dist/include-media';
@import 'settings.grid';

// Breakpoints
$bk-breakpoint-0: 0px;
$bk-breakpoint-minWidth: $bk-minWidth;
$bk-breakpoint-xs: 480px;
$bk-breakpoint-s: 720px;
$bk-breakpoint-m: 1020px;
$bk-breakpoint-l: 1280px;
$bk-breakpoint-maxWidth: $bk-maxWidth;
$bk-breakpoint-xl: 1680px;

// Breakpoints Map
$bk-breakpoints: (
  '0': $bk-breakpoint-0,
  'min': $bk-breakpoint-minWidth,
  'xs': $bk-breakpoint-xs,
  's': $bk-breakpoint-s,
  'm': $bk-breakpoint-m,
  'l': $bk-breakpoint-l,
  'max': $bk-breakpoint-maxWidth,
  'xl': $bk-breakpoint-xl
);

// Include Media Breakpoints Map
$breakpoints: $bk-breakpoints;

```

***

## Colors
### Dependencies
* [Colors Function](sass-functions#color)
```scss
/*
 |--------------------------------------------------------------------------
 |  Colors
 |--------------------------------------------------------------------------
 */

// Shades of Gray
$color__white: #fff;
$color__black: #000;

// Colored
$color__red: #F44336;
$color__green: #4CAF50;
$color__blue: #2196F3;

$bk-grayShades: (
        'white': (
                'base': $color__white,
                'dark': mix(black, $color__white, 10%),
                'trans': rgba($color__white, 0.5),
        ),
        'black': (
                'base': $color__black,
                '05': mix(black, $color__white, 5%),
                '10': mix(black, $color__white, 10%),
                '15': mix(black, $color__white, 15%),
                '20': mix(black, $color__white, 20%),
                '25': mix(black, $color__white, 25%),
                '30': mix(black, $color__white, 30%),
                '35': mix(black, $color__white, 35%),
                '40': mix(black, $color__white, 40%),
                '45': mix(black, $color__white, 45%),
                '50': mix(black, $color__white, 50%),
                '55': mix(black, $color__white, 55%),
                '60': mix(black, $color__white, 60%),
                '65': mix(black, $color__white, 65%),
                '70': mix(black, $color__white, 70%),
                '75': mix(black, $color__white, 75%),
                '80': mix(black, $color__white, 80%),
                '85': mix(black, $color__white, 85%),
                '90': mix(black, $color__white, 90%),
                '95': mix(black, $color__white, 95%),
                'trans': rgba($color__black, 0.5),
        )
);

$bk-colored: (
        'red': (
                'base': $color__red,
                'dark': mix(black, $color__red, 10%),
                'light': mix(white, $color__red, 10%),
                'trans': rgba($color__red, 0.5),
        ),
        'green': (
                'base': $color__green,
                'dark': mix(black, $color__green, 10%),
                'light': mix(white, $color__green, 10%),
                'trans': rgba($color__green, 0.5),
        ),
        'blue': (
                'base': $color__blue,
                'dark': mix(black, $color__blue, 10%),
                'light': mix(white, $color__blue, 10%),
                'trans': rgba($color__blue, 0.5),
        ),
);

// Merge Gray Shades and Colored Map
$bk-colors: map-merge($bk-colored, $bk-grayShades);

```

***

## Easings
### Dependencies
* [Ease Function](sass-functions#ease)

```scss
/*
 |--------------------------------------------------------------------------
 |  EASINGs
 |  URL: https://css-tricks.com/snippets/sass/easing-map-get-function/
 |--------------------------------------------------------------------------
 */

$ease-in-quad: cubic-bezier(0.550, 0.085, 0.680, 0.530);
$ease-in-cubic: cubic-bezier(0.550, 0.055, 0.675, 0.190);
$ease-in-quart: cubic-bezier(0.895, 0.030, 0.685, 0.220);
$ease-in-quint: cubic-bezier(0.755, 0.050, 0.855, 0.060);
$ease-in-sine: cubic-bezier(0.470, 0.000, 0.745, 0.715);
$ease-in-expo: cubic-bezier(0.950, 0.050, 0.795, 0.035);
$ease-in-circ: cubic-bezier(0.600, 0.040, 0.980, 0.335);
$ease-in-back: cubic-bezier(0.600, -0.280, 0.735, 0.045);
$ease-out-quad: cubic-bezier(0.250, 0.460, 0.450, 0.940);
$ease-out-cubic: cubic-bezier(0.215, 0.610, 0.355, 1.000);
$ease-out-quart: cubic-bezier(0.165, 0.840, 0.440, 1.000);
$ease-out-quint: cubic-bezier(0.230, 1.000, 0.320, 1.000);
$ease-out-sine: cubic-bezier(0.390, 0.575, 0.565, 1.000);
$ease-out-expo: cubic-bezier(0.190, 1.000, 0.220, 1.000);
$ease-out-circ: cubic-bezier(0.075, 0.820, 0.165, 1.000);
$ease-out-back: cubic-bezier(0.175, 0.885, 0.320, 1.275);
$ease-in-out-quad: cubic-bezier(0.455, 0.030, 0.515, 0.955);
$ease-in-out-cubic: cubic-bezier(0.645, 0.045, 0.355, 1.000);
$ease-in-out-quart: cubic-bezier(0.770, 0.000, 0.175, 1.000);
$ease-in-out-quint: cubic-bezier(0.860, 0.000, 0.070, 1.000);
$ease-in-out-sine: cubic-bezier(0.445, 0.050, 0.550, 0.950);
$ease-in-out-expo: cubic-bezier(1.000, 0.000, 0.000, 1.000);
$ease-in-out-circ: cubic-bezier(0.785, 0.135, 0.150, 0.860);
$ease-in-out-back: cubic-bezier(0.680, -0.550, 0.265, 1.550);

$bk-easings: (
        'in-quad': $ease-in-quad,
        'in-cubic': $ease-in-cubic,
        'in-quart': $ease-in-quart,
        'in-quint': $ease-in-quint,
        'in-sine': $ease-in-sine,
        'in-expo': $ease-in-expo,
        'in-circ': $ease-in-circ,
        'in-back': $ease-in-back,
        'out-quad': $ease-out-quad,
        'out-cubic': $ease-out-cubic,
        'out-quart': $ease-out-quart,
        'out-quint': $ease-out-quint,
        'out-sine': $ease-out-sine,
        'out-expo': $ease-out-expo,
        'out-circ': $ease-out-circ,
        'out-back': $ease-out-back,
        'in-out-quad': $ease-in-out-quad,
        'in-out-cubic': $ease-in-out-cubic,
        'in-out-quart': $ease-in-out-quart,
        'in-out-quint': $ease-in-out-quint,
        'in-out-sine': $ease-in-out-sine,
        'in-out-expo': $ease-in-out-expo,
        'in-out-circ': $ease-in-out-circ,
        'in-out-back': $ease-in-out-back
);
```

***

## Font Families
### Dependencies
* [Font Family Function](sass-functions#font-family)

```scss
/*
 |--------------------------------------------------------------------------
 |  Font Families
 |--------------------------------------------------------------------------
 */

$font-family-serif: Georgia, "Times New Roman", Times, serif;
$font-family-sans-serif: Helvetica, Arial, sans-serif;
$font-family-base: $font-family-sans-serif;
$font-family-headline: $font-family-sans-serif;

$bk-fontfamilies: (
        'serif': $font-family-serif,
        'sans-serif': $font-family-sans-serif,
        'base': $font-family-base,
        'headline': $font-family-headline,
        'bold': $font-family-headline,
);
```

***

## Fonts

```scss
/*
 |--------------------------------------------------------------------------
 |  Fonts
 |--------------------------------------------------------------------------
 */

/*
@font-face {
  font-family: "FONT_NAME";
  src: url("~FONTS/FONT_FILE_NAME.eot?") format("eot"),
  url("~FONTS/FONT_FILE_NAME.woff2") format("woff2"),
  url("~FONTS/FONT_FILE_NAME.woff") format("woff"),
  url("~FONTS/FONT_FILE_NAME.ttf") format("truetype"),
  url("~FONTS/FONT_FILE_NAME.svg#Samplino") format("svg");
}
*/
```

***

## Font Sizes
### Dependencies
* [Modular Scale](https://github.com/modularscale/modularscale-sass)
* [Breakpoint Settings](sass-settings#breakpoints)

```scss
/*
 |--------------------------------------------------------------------------
 |  Font Sizes
 |--------------------------------------------------------------------------
 */
// Dependencies
@import '~modularscale-sass/stylesheets/modularscale';
@import 'settings.breakpoints';

// Settings
$bk-baseFontSizePx: 16px;
$bk-baseFontSizeMaxPx: 19px;
$bk-baseLineHeight: 1.5;

// Modular Scale Settings
$modularscale: (
        base: $bk-baseFontSizePx,
        ratio: $major-second,
        map-get($breakpoints, 'min'): (
                base: $bk-baseFontSizePx,
                ratio: $major-second,
        ),
        map-get($breakpoints, 'm'): (
                base: $bk-baseFontSizeMaxPx,
                ratio: $fourth,
        )
);


```

***

## Grid
### Dependencies
* [Grid Mixin](sass-mixins#grid)
* [Offset Mixin](sass-mixins#offset)
* [Push Mixin](sass-mixins#push)
* [Pull Mixin](sass-mixins#pull)

```scss
/*
 |--------------------------------------------------------------------------
 |  Grid
 |--------------------------------------------------------------------------
 */

$bk-columns:              12;                     // Number of Columns
$bk-columnWidth:          120px;                  // Column Width
$bk-gutterWidth:          8px;                    // On each side
$bk-gutterWidthMin:       $bk-gutterWidth;        // Set the minimum horizontal gutter
$bk-gutterWidthMax:       $bk-gutterWidth * 2;    // Set the maximum horizontal gutter
$bk-vrGutterHeightMin:    $bk-gutterWidth;        // Set the minimum vertical gutter
$bk-vrGutterHeightMax:    $bk-gutterWidth * 2;    // Set the maximum horizontal gutter

/*
 |--------------------------------------------------------------------------
 |  Don't edit below here
 |--------------------------------------------------------------------------
 */

// Set Max Width
$bk-minWidth: 320px;
$bk-maxWidth: $bk-columnWidth * $bk-columns;
```

***

## __NAME__
### Dependencies
* [SAMPLE__TEXT](__LINK__)

```scss
  __MISSING__
```