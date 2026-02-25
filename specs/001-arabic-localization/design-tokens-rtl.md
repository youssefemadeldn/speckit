# RTL Design Token Specifications

**Purpose**: Define RTL-specific design tokens for Arabic language support

## Direction-Aware Tokens

### Logical Property Mappings
Physical CSS properties should be replaced with logical properties for RTL support:

| Physical Property | Logical Property (LTR/RTL) |
|-------------------|----------------------------|
| `margin-left` | `margin-inline-start` |
| `margin-right` | `margin-inline-end` |
| `padding-left` | `padding-inline-start` |
| `padding-right` | `padding-inline-end` |
| `border-left` | `border-inline-start` |
| `border-right` | `border-inline-end` |
| `left` | `inset-inline-start` |
| `right` | `inset-inline-end` |
| `text-align: left` | `text-align: start` |
| `text-align: right` | `text-align: end` |

### RTL Spacing Multipliers
When using `dir="rtl"`, spacing values may need adjustment for visual balance:

```scss
// Base spacing values
$spacing-xs: 0.25rem;   // 4px
$spacing-sm: 0.5rem;    // 8px
$spacing-md: 1rem;      // 16px
$spacing-lg: 1.5rem;    // 24px
$spacing-xl: 2rem;      // 32px
$spacing-2xl: 2.5rem;   // 40px

// RTL-specific adjustments (if needed for visual balance)
// Arabic typography may benefit from slightly different spacing
```

### Icon Mirror Transform Values
Directional icons should be mirrored horizontally in RTL mode:

```scss
// Transform for RTL icon mirroring
$rtl-icon-transform: scaleX(-1);

// Icons that require mirroring in RTL:
// - Arrow icons pointing left/right
// - Chevron icons
// - Navigation arrows
// - Back/forward icons
// - Icons with directional meaning

// Icons that should NOT be mirrored:
// - Upload/download icons (vertical direction)
// - Clock/refresh icons (circular motion)
// - Logos and brand icons
// - Icons with text embedded
```

### Direction-Aware Tokens

```scss
// Text direction
--dir: ltr; // Default, changes to rtl in Arabic mode

// RTL-aware cursor positions
--cursor-start: left;  // Becomes 'right' in RTL
--cursor-end: right;   // Becomes 'left' in RTL

// RTL-aware flex directions
--flex-start: flex-start; // Stays same, but visual position flips
--flex-end: flex-end;     // Stays same, but visual position flips
```

### Font Considerations for Arabic
```scss
// Arabic font stack
--font-arabic: 'Cairo', 'Tajawal', 'Almarai', 'Arial', sans-serif;

// Arabic font weights (may need different curves)
--font-arabic-light: 300;
--font-arabic-regular: 400;
--font-arabic-medium: 500;
--font-arabic-bold: 700;
```

## RTL Mixin Specifications

### RTL Flip Mixin
```scss
@mixin rtl-flip($property, $ltr-value, $rtl-value) {
  #{$property}: $ltr-value;
  [dir="rtl"] & {
    #{$property}: $rtl-value;
  }
}
```

### RTL Spacing Mixin
```scss
@mixin rtl-spacing($property, $start-value, $end-value) {
  #{$property}-inline-start: $start-value;
  #{$property}-inline-end: $end-value;
}
```

### RTL Icon Mixin
```scss
@mixin rtl-icon-mirror {
  [dir="rtl"] & {
    transform: scaleX(-1);
  }
}
```

## Implementation Notes

1. Always use logical properties (`margin-inline-start` instead of `margin-left`)
2. The `dir="rtl"` attribute should be set on the document element when Arabic is selected
3. Icon mirroring should be applied selectively via the `rtl-icon-mirror` class
4. Test RTL layout at each breakpoint (mobile, tablet, desktop)
5. Ensure mixed LTR/RTL content (like numbers, code, English terms) displays correctly
