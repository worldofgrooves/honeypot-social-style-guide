---
name: Amber Social Aesthetic
colors:
  surface: '#f9f9f9'
  surface-dim: '#dadada'
  surface-bright: '#f9f9f9'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f3f4'
  surface-container: '#eeeeee'
  surface-container-high: '#e8e8e8'
  surface-container-highest: '#e2e2e2'
  on-surface: '#1a1c1c'
  on-surface-variant: '#4f4633'
  inverse-surface: '#2f3131'
  inverse-on-surface: '#f0f1f1'
  outline: '#817660'
  outline-variant: '#d3c5ac'
  surface-tint: '#795900'
  primary: '#795900'
  on-primary: '#ffffff'
  primary-container: '#ecb200'
  on-primary-container: '#604700'
  inverse-primary: '#f9bd19'
  secondary: '#605e5e'
  on-secondary: '#ffffff'
  secondary-container: '#e6e1e1'
  on-secondary-container: '#666464'
  tertiary: '#5e5e5e'
  on-tertiary: '#ffffff'
  tertiary-container: '#bbbbbb'
  on-tertiary-container: '#4b4b4b'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdf9e'
  primary-fixed-dim: '#f9bd19'
  on-primary-fixed: '#261a00'
  on-primary-fixed-variant: '#5b4300'
  secondary-fixed: '#e6e1e1'
  secondary-fixed-dim: '#c9c6c5'
  on-secondary-fixed: '#1c1b1b'
  on-secondary-fixed-variant: '#484646'
  tertiary-fixed: '#e2e2e2'
  tertiary-fixed-dim: '#c6c6c6'
  on-tertiary-fixed: '#1b1b1b'
  on-tertiary-fixed-variant: '#474747'
  background: '#f9f9f9'
  on-background: '#1a1c1c'
  surface-variant: '#e2e2e2'
  honey-gold: '#ECB200'
  charcoal: '#242323'
  pure-black: '#000000'
typography:
  display-lg:
    fontFamily: Montserrat
    fontSize: 64px
    fontWeight: '700'
    lineHeight: 72px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Montserrat
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
  headline-lg-mobile:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
  headline-md:
    fontFamily: Montserrat
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Noto Serif
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Noto Serif
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Work Sans
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Work Sans
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 8px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 64px
  max-width: 1280px
---

## Brand & Style

The design system is built upon a foundation of energetic warmth and professional sophistication. It targets a community-driven audience that values both social connection and high-quality curation. The brand personality is "Vibrant Editorial"—mixing the high-impact, bold nature of modern social media with the trustworthy, structured feel of a premium publication.

The chosen design style is **Modern Editorial**. This approach utilizes heavy whitespace, intentional high-contrast pairings, and a mix of geometric sans-serifs with classic serifs. The visual language should feel "sweet but sharp," using the honey-gold primary color to draw focus while maintaining a clean, structured layout that prevents the interface from feeling cluttered or overwhelming.

## Colors

The palette is driven by "Honey Gold," a high-saturation primary color that evokes energy and warmth. This is grounded by a heavy use of "Charcoal" and "Pure Black" to establish authority and modern contrast. 

The default mode is **Light**. In this mode, backgrounds remain predominantly white to allow the gold accents and dark typography to pop. Gold should be used purposefully for calls to action, active states, and highlights, while the secondary charcoal color is used for secondary buttons and structural elements like footers or navigation bars to provide visual weight.

## Typography

This design system employs a tiered typographic strategy to achieve an editorial feel. **Montserrat** is the primary voice for headlines and branding, providing a geometric, modern, and confident tone. For long-form reading and body content, **Noto Serif** offers a classic, literary contrast that enhances readability and adds a layer of premium sophistication. 

**Work Sans** is utilized for functional labels, buttons, and micro-copy, ensuring clarity and a neutral, systematic feel where instructions are required. Use uppercase styling for `label-sm` to create a "tag" or "category" appearance, which assists in content organization.

## Layout & Spacing

The layout follows a **Fixed Grid** model on desktop, centering content within a 1280px container to maintain an editorial, magazine-like structure. On mobile and tablet, the system transitions to a fluid 4-column and 8-column grid respectively.

A strict 8px spacing scale (Base 8) governs all padding and margins. Larger gaps (48px to 80px) should be used between major sections to emphasize the "Minimalist" influence and allow the "Honey Gold" highlights to breathe. Gutters are kept wide at 24px to ensure that even dense information layouts feel accessible.

## Elevation & Depth

Visual hierarchy is primarily achieved through **Tonal Layers** and **Low-Contrast Outlines** rather than heavy shadows. The background is `#FFFFFF`, and elevated elements like cards use a very subtle `#242323` border at 5-10% opacity or a slightly off-white background to indicate depth.

Where depth is required for interactive elements (like modals), use **Ambient Shadows**: extra-diffused, low-opacity shadows with a slight warm tint to match the gold primary color. This keeps the interface feeling "light" and modern without the "heavy" feel of traditional skeuomorphism.

## Shapes

The shape language is **Soft** (0.25rem/4px radius). This slight rounding removes the harshness of sharp corners—making the UI feel approachable—while maintaining enough structure to appear professional and aligned with the geometric nature of the Montserrat typeface. 

Buttons and input fields should strictly adhere to this radius. Larger components like containers or hero images may scale up to `rounded-lg` (8px) to soften the overall visual impact of large blocks of color.

## Components

### Buttons
Primary buttons use the `Honey Gold` background with `Pure Black` text for maximum impact. They should have no border. Secondary buttons use a `Charcoal` outline with `Charcoal` text. All buttons use the `Work Sans` font in a bold weight to ensure legibility.

### Input Fields
Fields are styled with a minimal 1px border in a lightened version of `Charcoal`. Upon focus, the border transitions to `Honey Gold`. Labels use `Work Sans` in `label-sm` style, positioned above the field.

### Cards
Cards are clean containers with `rounded-lg` corners. They use a 1px border (`#EEEEEE`) rather than a shadow. Headlines within cards should use `Montserrat` at the `headline-md` size.

### Chips & Tags
Used for categorization, chips should use a very pale tint of the `Honey Gold` with a darker gold text, or a simple `Charcoal` outline with `label-sm` typography.

### Lists
Lists should be separated by thin, light-gray horizontal dividers. Use `Noto Serif` for list items to maintain the editorial feel, particularly if the list contains descriptive text.