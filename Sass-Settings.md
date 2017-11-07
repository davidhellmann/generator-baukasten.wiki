# Table of contents
* [Border Radius](#border-radius)
* [Box Shadows](#box-shadows)
* [Breakpoints](#breakpoints)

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
/* -------------------------------------------------- */
/*    Breakpoints
/* -------------------------------------------------- */

// Vendors
// Include Media Breakpoint Mixin
// URL: http://include-media.com/
@import '~include-media/dist/include-media';

@function im-to-em($breakpoints, $base-value: 16px) {
  $new-breakpoints: ();

  @each $name, $value in $breakpoints {
    $em-value: ($value / $base-value) * 1em;
    $new-breakpoints: map-merge($new-breakpoints, ($name: $em-value));
  }

  @return $new-breakpoints;
}

$breakpoint-0:      0px;
$breakpoint-xs:     480px;
$breakpoint-s:      667px;
$breakpoint-m:      1024px;
$breakpoint-l:      1280px;
$breakpoint-xl:     1680px;

$dh-breakpoints: (
        '0':      $breakpoint-0,
        'xs':     $breakpoint-xs,
        's':      $breakpoint-s,
        'm':      $breakpoint-m,
        'l':      $breakpoint-l,
        'xl':     $breakpoint-xl,
);

$breakpoints: im-to-em($dh-breakpoints);
```