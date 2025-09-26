# Theme CSS Developer Documentation

This documentation provides a comprehensive guide to the reusable CSS classes, components, and design tokens available in the theme for building custom sections.

## Table of Contents

1. [CSS Custom Properties (Design Tokens)](#css-custom-properties-design-tokens)
2. [Layout System](#layout-system)
3. [Typography Classes](#typography-classes)
4. [Spacing Utilities](#spacing-utilities)
5. [Component Classes](#component-classes)
6. [Responsive Utilities](#responsive-utilities)
7. [Color and Theming](#color-and-theming)
8. [Animation and Effects](#animation-and-effects)

---

## CSS Custom Properties (Design Tokens)

### Spacing Variables
```css
/* Gutters - Responsive spacing values */
--gutter-small: 15px      /* Mobile: 9px, Tablet: 12px */
--gutter-regular: 30px    /* Mobile: 15px, Tablet: 20px */
--gutter-large: 60px      /* Mobile: 25px, Tablet: 35px */
--gutter-xlarge: 90px     /* Mobile: 40px, Tablet: 60px */
--gutter-container: 40px  /* Mobile: 15px, Tablet: 30px */

/* Grid and Layout */
--grid-padding: var(--grid-padding-base)  /* Responsive grid padding */
--grid-gap: 0px
--page-padding-horizontal: var(--page-padding-base-horizontal)
--page-padding-vertical: var(--page-padding-base-vertical)
```

### Component Sizing
```css
/* Buttons */
--button-padding-horizontal: 1.25rem  /* Mobile: 1.125rem */
--button-padding-vertical: 0.625rem   /* Mobile: 0.5rem */
--button-min-height: 3.125rem         /* Mobile: 2.5rem */

/* Forms */
--input-padding: 0.75rem              /* Mobile: 0.625rem */

/* Header */
--header-min-height: 70px             /* Mobile: 50px */
--header-vertical-space: 30px         /* Mobile: 15px */
--header-extra-height: 0px

/* Sidebar */
--sidebar-width: 540px                /* Mobile: 100vw */
--sidebar-gutter: 20px                /* Mobile: 15px */
```

### Typography Scaling
```css
--font-mobile-corrector: 1
--mobile-text-size-small: .75
--mobile-text-size-medium: .9
--mobile-text-size-large: 1.2
```

---

## Layout System

### Grid System
The theme uses CSS Grid with a flexible column system:

#### Basic Grid Classes
```css
.grid           /* Base grid container */
.grid-1         /* 1-column grid */
.grid-2         /* 2-column grid */
.grid-3         /* 3-column grid */
.grid-4         /* 4-column grid */
.grid-5         /* 5-column grid */
.grid-6         /* 6-column grid */
```

#### Grid Modifiers
```css
.grid--justify-center       /* Center grid items */
.grid--justify-space-between /* Space items evenly */
.grid--align-items-start    /* Align items to start */
.grid--align-items-center   /* Center align items */
.grid--align-items-stretch  /* Stretch items to fill */
.grid--gap-gutter          /* Add gutter gaps */
.grid--gap-bottom          /* Add bottom gaps only */
.grid--no-stretch          /* Prevent stretching */
```

#### Grid Layout Utilities
```css
.grid--layout              /* Special layout grid */
.grid--slider              /* Slider grid configuration */
.grid--layout-items        /* Grid for layout components */
```

#### Grid Offsets
```css
.grid-offset-1 through .grid-offset-6  /* Column offsets */
```

### Container Classes
```css
.align-content                    /* Base content alignment */
.align-content--horizontal-left   /* Left align content */
.align-content--horizontal-center /* Center align content */
.align-content--horizontal-right  /* Right align content */
.align-content--vertical-top      /* Top align content */
.align-content--vertical-middle   /* Middle align content */
.align-content--vertical-bottom   /* Bottom align content */
.align-content--absolute          /* Absolute positioning */
```

---

## Typography Classes

### Font Families
```css
.text-font--body      /* Apply body font family */
.text-font--headings  /* Apply heading font family */
.text-font-buttons    /* Apply button font styling */
```

### Text Sizes
Responsive text sizing with mobile-first approach:
```css
.text-size--14    /* 13px mobile, 14px desktop */
.text-size--16    /* 15px mobile, 16px desktop */
.text-size--18    /* 17px mobile, 18px desktop */
.text-size--20    /* 18px mobile, 20px desktop */
.text-size--24    /* 18px mobile, 24px desktop */
.text-size--30    /* 20px mobile, 30px desktop */
.text-size--40    /* Mobile responsive, 40px desktop */
.text-size--60    /* Mobile responsive, 60px desktop */
.text-size--80    /* Mobile responsive, 80px desktop */
.text-size--100   /* Mobile responsive, 100px desktop */
.text-size--200   /* Mobile responsive, 200px desktop */
```

### Text Styling
```css
.text-weight--bold               /* Bold text */
.text-color--opacity             /* Reduced opacity text */
.text-decoration--underline      /* Underlined text */
.text-decoration--line-through   /* Strikethrough text */
.text-transform--uppercase       /* Uppercase text */
.text-transform--none           /* Remove text transform */
.text-style--italic             /* Italic text */
.text-style--normal             /* Normal text style */
```

### Text Alignment
```css
.text-align--left    /* Left align (RTL aware) */
.text-align--right   /* Right align (RTL aware) */
.text-align--center  /* Center align */
```

### Line Heights
```css
.text-line-height--small          /* Small line height */
.text-line-height--medium         /* Medium line height */
.text-line-height--custom-small   /* Custom small line height */
.text-line-height--custom-medium  /* Custom medium line height */
.text-line-height--custom-large   /* Custom large line height */
```

### Text Animations
```css
.text-animation--underline       /* Animated underline */
.text-animation--underline-small /* Small animated underline */
.text-animation--underline-huge  /* Large animated underline */
.text-underline-animation--accent-color  /* Accent color underline */
.text-underline-animation--text-color    /* Text color underline */
.text-underline-animation--italic-color  /* Italic color underline */
```

---

## Spacing Utilities

### Gutter Classes
All gutter classes are responsive and adjust automatically:

#### All-around Gutters
```css
.gutter--none      /* No padding */
.gutter--small     /* Small padding */
.gutter--regular   /* Regular padding */
.gutter--large     /* Large padding */
.gutter--xlarge    /* Extra large padding */
.gutter--grid-padding  /* Grid-based padding */
```

#### Top Gutters
```css
.gutter-top--none      /* No top padding */
.gutter-top--small     /* Small top padding */
.gutter-top--regular   /* Regular top padding */
.gutter-top--large     /* Large top padding */
.gutter-top--xlarge    /* Extra large top padding */
.gutter-top--grid-padding  /* Grid-based top padding */
```

#### Bottom Gutters
```css
.gutter-bottom--none      /* No bottom padding */
.gutter-bottom--small     /* Small bottom padding */
.gutter-bottom--regular   /* Regular bottom padding */
.gutter-bottom--large     /* Large bottom padding */
.gutter-bottom--xlarge    /* Extra large bottom padding */
.gutter-bottom--grid-padding  /* Grid-based bottom padding */
```

#### Special Spacing
```css
.gutter-bottom--page       /* Page bottom spacing */
.gutter-horiz--regular     /* Horizontal spacing */
.margin-bottom--regular    /* Regular bottom margin */
.margin-bottom--large      /* Large bottom margin */
.margin-top--regular       /* Regular top margin */
```

### Content Spacing
```css
.spacing--xsmall    /* Extra small spacing between children */
.spacing--small     /* Small spacing between children */
.spacing--large     /* Large spacing between children */
.spacing--xlarge    /* Extra large spacing between children */

/* Increased spacing modifier */
.increased-spacing  /* Use with spacing classes for larger gaps */
```

---

## Component Classes

### Buttons

#### Button Base
```css
.button  /* Base button class with all default styling */
```

#### Button Sizes
```css
.button--small   /* Small button variant */
.button--medium  /* Medium button variant */
.button--large   /* Large button variant */
.button--huge    /* Huge button variant */
```

#### Button Styles
```css
.button--weight-bold              /* Bold button text */
.button--outline--hover-arrow     /* Outline with arrow on hover */
.button--solid--hover-arrow       /* Solid with arrow on hover */
.button--solid--hover-accent      /* Solid with accent hover */
.button--outline--hover-accent    /* Outline with accent hover */
.button--hover-accent-arrow       /* Accent hover with arrow */
.button--solid-accent-scheme      /* Accent scheme solid button */
```

#### Button States
```css
.button--loader     /* Button with loading state */
.button--selected   /* Selected button state */
.button--hover-invert  /* Invert colors on hover */
```

#### Button Elements
```css
.button__text      /* Button text wrapper */
.button__arrow     /* Button arrow icon */
.button__loader    /* Button loading spinner */
```

### Cards

#### Card Base
```css
.card              /* Base card component */
.card__content     /* Card content wrapper */
.card__text        /* Card text content */
.card__image       /* Card image wrapper */
.card__whole-link  /* Clickable card area */
.card__hover       /* Hover overlay */
```

#### Card Modifiers
```css
.card--animation   /* Card with hover animation */
.card--hover       /* Card with hover effects */
```

#### Promo Cards
```css
.promo-card           /* Promotional card component */
.promo-card__overlay  /* Card overlay */
.promo-card__image    /* Card background image */
.promo-card__text     /* Card text overlay */
```

### Forms

#### Form Structure
```css
.form-field        /* Form field wrapper */
.form-field label  /* Form labels */
```

#### Input Styling
```css
input, textarea, select  /* Base form elements */
.styled-checkbox         /* Custom checkbox styling */
.styled-radio           /* Custom radio styling */
```

### Pills/Tags
```css
.pill                /* Base pill/tag component */
.pill--large         /* Large pill variant */
.pill--medium        /* Medium pill variant */
.pill--has-icon      /* Pill with icon */
.pill--has-close     /* Pill with close button */
.pill--no-bg         /* Transparent pill */
.pill--opacity       /* Semi-transparent pill */
.pill--outline       /* Outlined pill */
.pill--solid         /* Solid pill */

.pill-container          /* Pills container */
.pill-container--columns /* Vertical pill layout */
.pill__icon              /* Pill icon element */
```

### Navigation Elements
```css
.breadcrumb           /* Breadcrumb navigation */
.breadcrumb__link     /* Breadcrumb links */

.link-arrow           /* Arrow link component */
.link-arrow__text     /* Arrow link text */
.link-arrow__icon     /* Arrow link icon */

.text-link            /* Text link styling */
.text-link--has-icon  /* Text link with icon */
```

---

## Responsive Utilities

### Visibility Classes
```css
.element--hide-on-small        /* Hide on mobile */
.element--hide-on-portable     /* Hide on tablet */
.element--hide-on-portable-plus /* Hide on tablet+ */
.element--show-on-portable-plus /* Show on tablet+ */
.element--hide-on-desk         /* Hide on desktop */
```

### Responsive Grid Offsets
```css
/* Tiny screens (max-width: 374px) */
.grid-offset-tiny-1 through .grid-offset-tiny-6

/* Small screens (375px - 767px) */
.grid-offset-small-1 through .grid-offset-small-6

/* Medium screens (768px - 1023px) */
.grid-offset-medium-1 through .grid-offset-medium-6

/* Large screens (1024px - 1280px) */
.grid-offset-large-1 through .grid-offset-large-6

/* XLarge screens (1281px+) */
.grid-offset-xlarge-1 through .grid-offset-xlarge-6
```

---

## Color and Theming

### Theme Variables
The theme uses CSS custom properties for colors that are defined in the theme settings:

```css
var(--color-scheme-background)      /* Main background color */
var(--color-scheme-text)            /* Main text color */
var(--color-scheme-text-foreground) /* Text on colored backgrounds */
var(--color-scheme-accent)          /* Accent color */
var(--color-scheme-accent-foreground) /* Text on accent backgrounds */
var(--color-borders-main)           /* Main border color */
var(--color-borders-forms-secondary) /* Secondary form borders */
```

### Utility Classes
```css
.element--body-bgc       /* Apply body background color */
.element--no-bg          /* Remove background */
.element--opacity-30     /* 30% opacity */
.element--opacity-1      /* Full opacity */
```

---

## Animation and Effects

### Hover Effects
```css
.no-touchevents  /* Prefix for hover effects (desktop only) */
```

### Parallax and Scroll
```css
.grid-animation--scroll                     /* Scroll-based animations */
.grid-animation--scroll-disable-parallax    /* Disable parallax */
.grid-animation--scroll-disable-zoom        /* Disable zoom effects */

[data-js-prlx-children]  /* Parallax children elements */
[data-js-prlx-media]     /* Parallax media elements */
```

### Keyframe Animations
```css
@keyframes dash  /* SVG stroke animation */
```

---

## Utility Classes

### Layout Utilities
```css
.element--layout-flex        /* Flexbox layout */
.element--is-inline-block    /* Inline block display */
.element--display-none       /* Hide element */
.element--overflow-hidden    /* Hide overflow */
.element--cursor-pointer     /* Pointer cursor */
.element--white-space-nowrap /* Prevent text wrapping */
```

### Positioning
```css
.element--is-sticky          /* Sticky positioning */
.element--align-self-center  /* Align self center */
.element--justify-content-center /* Justify content center */
.element--z-1               /* Z-index layer 1 */
```

### Borders and Styling
```css
.element--has-border--body      /* Body-colored border */
.element--has-border-thin       /* Thin border */
.element--no-border            /* Remove borders */
.element--border-radius        /* Apply border radius */
.element--no-radius           /* Remove border radius */
.element--has-section-borders  /* Section borders */
.element--has-grid-borders     /* Grid borders */
.element--hide-inner-borders   /* Hide inner borders */
.element--no-border-difference /* Remove border differences */
```

### Height Utilities
```css
.element--height-small    /* Small height */
.element--height-regular  /* Regular height */
.element--height-large    /* Large height */
```

---

## Usage Examples

### Creating a Custom Section Header
```html
<div class="section-heading gutter-bottom--regular">
  <h2 class="section-heading__title text-size--40 text-font--headings">
    Section Title
  </h2>
  <div class="section-heading__actions">
    <a href="#" class="button button--outline--hover-accent">
      <span class="button__text">View All</span>
    </a>
  </div>
</div>
```

### Building a Product Grid
```html
<div class="grid grid-4 grid--gap-gutter">
  <div class="card card--hover">
    <div class="card__image">
      <!-- Image content -->
    </div>
    <div class="card__text gutter--small">
      <h3 class="text-size--18">Product Title</h3>
      <p class="text-size--14 text-color--opacity">Product description</p>
    </div>
  </div>
  <!-- More cards... -->
</div>
```

### Responsive Text Block
```html
<div class="spacing--large gutter--regular">
  <h2 class="text-size--60 text-font--headings text-align--center gutter-bottom--small">
    Main Heading
  </h2>
  <p class="text-size--18 text-align--center text-color--opacity">
    Descriptive text content that responds to screen size.
  </p>
</div>
```

### Form Section
```html
<div class="spacing--regular gutter--regular">
  <div class="form-field">
    <label class="text-size--16 text-weight--bold">Email Address</label>
    <input type="email" placeholder="Enter your email">
  </div>
  <button class="button button--solid--hover-accent gutter-top--small">
    <span class="button__text">Subscribe</span>
  </button>
</div>
```

---

## Best Practices

1. **Use Responsive Classes**: Most spacing and typography classes are automatically responsive
2. **Combine Utilities**: Mix layout, spacing, and typography classes for custom designs
3. **Leverage CSS Variables**: Use the design tokens for consistent spacing and sizing
4. **Follow BEM Methodology**: Component classes follow BEM naming conventions
5. **Test Across Breakpoints**: Always verify designs work on mobile, tablet, and desktop
6. **Use Semantic HTML**: Combine utility classes with proper HTML semantics

---

## Breakpoints

The theme uses the following responsive breakpoints:

- **Mobile**: max-width: 767px
- **Tablet**: 768px - 1023px  
- **Small Desktop**: 1024px - 1280px
- **Large Desktop**: 1281px+
- **Tiny Mobile**: max-width: 374px (special cases)
- **Small Mobile**: max-width: 474px (special cases)
- **Medium Mobile**: max-width: 540px (special cases)

All spacing, typography, and component classes automatically adapt to these breakpoints.
