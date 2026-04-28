---
name: Heritage Hearth
colors:
  surface: '#fff8f3'
  surface-dim: '#e0d9d3'
  surface-bright: '#fff8f3'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#faf2ec'
  surface-container: '#f4ece7'
  surface-container-high: '#eee7e1'
  surface-container-highest: '#e8e1dc'
  on-surface: '#1e1b18'
  on-surface-variant: '#58413d'
  inverse-surface: '#33302c'
  inverse-on-surface: '#f7efea'
  outline: '#8c716c'
  outline-variant: '#e0bfb9'
  surface-tint: '#ab3422'
  primary: '#922212'
  on-primary: '#ffffff'
  primary-container: '#b33a27'
  on-primary-container: '#ffd9d3'
  inverse-primary: '#ffb4a6'
  secondary: '#77574d'
  on-secondary: '#ffffff'
  secondary-container: '#fed3c7'
  on-secondary-container: '#795950'
  tertiary: '#4e4c45'
  on-tertiary: '#ffffff'
  tertiary-container: '#66645c'
  on-tertiary-container: '#e5e1d8'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdad4'
  primary-fixed-dim: '#ffb4a6'
  on-primary-fixed: '#3f0300'
  on-primary-fixed-variant: '#8a1c0d'
  secondary-fixed: '#ffdbd0'
  secondary-fixed-dim: '#e7bdb1'
  on-secondary-fixed: '#2c160e'
  on-secondary-fixed-variant: '#5d4037'
  tertiary-fixed: '#e6e2d8'
  tertiary-fixed-dim: '#cac6bd'
  on-tertiary-fixed: '#1c1c16'
  on-tertiary-fixed-variant: '#484740'
  background: '#fff8f3'
  on-background: '#1e1b18'
  surface-variant: '#e8e1dc'
typography:
  display-lg:
    fontFamily: Noto Serif
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
  headline-md:
    fontFamily: Noto Serif
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-sm:
    fontFamily: Noto Serif
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Be Vietnam Pro
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Be Vietnam Pro
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Be Vietnam Pro
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.02em
  caption:
    fontFamily: Be Vietnam Pro
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 16px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 24px
  lg: 40px
  xl: 64px
  gutter: 16px
  margin: 20px
---

## Brand & Style

This design system centers on the concept of "Modern Nostalgia." It bridges the gap between the bustling atmosphere of a traditional Taiwanese night market and the refined comfort of a modern eatery. The emotional goal is to evoke a sense of "Gǎn qíng" (affectionate connection)—making the user feel like a welcomed guest in a family home.

The visual style leans into **Minimalism** with **Tactile** accents. It prioritizes clarity and whitespace to ensure ease of use for all ages, while using subtle textures and organic layouts to maintain an authentic, hand-crafted feel. The interface avoids cold, clinical perfection in favor of soft edges and human-centric warmth.

## Colors

The palette is inspired by the physical elements of a traditional eatery: weathered wooden tables, steamed buns, and ceremonial lacquerware.

- **Primary (Heritage Red):** A deep, saturated red used for call-to-action elements, branding, and highlighting key information. It represents prosperity and energy.
- **Secondary (Earthy Brown):** A grounded tone used for secondary buttons, borders, and structural accents, mimicking the warmth of dark wood.
- **Tertiary (Steam Cream):** The primary background color. It is softer on the eyes than pure white and provides a paper-like quality to the interface.
- **Neutral (Charcoal Clay):** Used for primary text and iconography to ensure high legibility while maintaining a softer contrast than pure black.

## Typography

The typography strategy employs a pairing of traditional serif and modern sans-serif fonts to tell the story of heritage meeting the present.

- **Headlines:** Use Noto Serif to provide an authoritative, literary feel reminiscent of traditional signage and calligraphy. It should be used for section headers and product names.
- **Body & Labels:** Use Be Vietnam Pro for all functional text. Its contemporary, open terminals and warm proportions ensure readability on mobile devices and menus, maintaining a friendly tone even in dense information environments.

## Layout & Spacing

This design system utilizes a **Fixed Grid** model for desktop and a fluid, 4-column grid for mobile. The spacing rhythm is based on an 8px scale to ensure mathematical harmony across components.

The layout philosophy emphasizes generous internal padding within cards and containers to prevent the UI from feeling cluttered, reflecting the hospitality of the brand. Layouts should utilize "safe zones" of 40px (lg) between major sections to allow the content to breathe. Vertical rhythm is strictly maintained to guide the eye through menus and ordering flows.

## Elevation & Depth

To maintain the "warm and welcoming" requirement, the design system avoids harsh, black shadows. Depth is communicated through **Ambient Shadows** and **Tonal Layers**.

1.  **Surface Tiers:** Backgrounds use the Steam Cream color, while elevated cards use a slightly brighter white or a very subtle 1px border in Earthy Brown at low opacity.
2.  **Shadow Character:** Shadows are soft and diffused, using a hint of the Secondary (Brown) color in the shadow tint rather than pure grey. This creates a "glow" effect that feels more organic and less digital.
3.  **Interactive Depth:** Buttons use a small, 2px vertical offset to appear slightly raised. On press, they should flatten visually to provide tactile feedback.

## Shapes

The shape language is defined by "soft-organic" geometry. Sharp corners are avoided to ensure the UI feels approachable and safe.

- **Standard Elements:** Buttons, input fields, and tags use a 0.5rem radius.
- **Containers:** Large cards and informational blocks use a 1rem radius (rounded-lg) to create a clear visual distinction for grouped content.
- **Imagery:** Food photography should always feature slightly rounded corners to match the UI components, reinforcing the cohesive brand aesthetic.

## Components

### Buttons
Primary buttons are solid Heritage Red with white text, featuring a subtle bottom-heavy shadow. Secondary buttons use an Earthy Brown outline with a Cream fill.

### Cards
Used for menu items. Cards should have a Steam Cream background, a subtle 1px Earthy Brown border (10% opacity), and a soft shadow. Product titles in Noto Serif should be prominent.

### Chips & Tags
Used for dietary labels (e.g., "Vegetarian," "Spicy"). These should be pill-shaped with low-saturation backgrounds derived from the primary red or earthy brown to remain helpful but not distracting.

### Lists
Menu lists should utilize a traditional vertical layout with dashed separators, evoking the feel of a classic hand-written check-list menu found in local eateries.

### Input Fields
Inputs use a soft cream fill and a slightly darker border. On focus, the border transitions to Heritage Red with a soft 4px outer glow in the same color.

### Special Component: The "Signature Seal"
A circular or square badge component that acts as a "Chef's Recommendation" marker, designed to look like a traditional red ink stamp (hanko).