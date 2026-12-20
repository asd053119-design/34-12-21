---
name: Bauhaus
colors:
  surface: '#131314'
  surface-dim: '#131314'
  surface-bright: '#393939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1b1c1c'
  surface-container: '#1f2020'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#343535'
  on-surface: '#e4e2e2'
  on-surface-variant: '#c4c7c7'
  inverse-surface: '#e4e2e2'
  inverse-on-surface: '#303030'
  outline: '#8e9192'
  outline-variant: '#444748'
  surface-tint: '#c8c6c5'
  primary: '#c8c6c5'
  on-primary: '#313030'
  primary-container: '#1a1a1a'
  on-primary-container: '#848282'
  inverse-primary: '#5f5e5e'
  secondary: '#ffb4a9'
  on-secondary: '#690002'
  secondary-container: '#a50005'
  on-secondary-container: '#ffaea3'
  tertiary: '#b6c4ff'
  on-tertiary: '#002780'
  tertiary-container: '#00144d'
  on-tertiary-container: '#5179ff'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e5e2e1'
  primary-fixed-dim: '#c8c6c5'
  on-primary-fixed: '#1c1b1b'
  on-primary-fixed-variant: '#474746'
  secondary-fixed: '#ffdad5'
  secondary-fixed-dim: '#ffb4a9'
  on-secondary-fixed: '#410001'
  on-secondary-fixed-variant: '#930004'
  tertiary-fixed: '#dce1ff'
  tertiary-fixed-dim: '#b6c4ff'
  on-tertiary-fixed: '#001551'
  on-tertiary-fixed-variant: '#0039b3'
  background: '#131314'
  on-background: '#e4e2e2'
  surface-variant: '#343535'
typography:
  headline-lg:
    fontFamily: Space Grotesk
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Space Grotesk
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  gutter: 1rem
  margin: 1.5rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 2rem
---

# Design System

## Brand & Style
The design system embraces a **Neutral / Modern** aesthetic, prioritizing clarity, high readability, and a sophisticated, unpretentious visual tone. The approach relies on robust structural layouts, strong typography pairing using **Space Grotesk** and **Inter**, and an intentional use of restrained color to let content take center stage.

## Colors
The color palette is anchored by a deep neutral primary (`#1a1a1a`) that establishes high contrast for text and primary interactive surfaces in a sophisticated dark mode environment. The secondary accent (`#e63b2e`) provides deliberate, striking visual punctuation for critical actions or highlights, while the tertiary color (`#0055ff`) supports modern digital interactions. Neutrals are balanced around `#4a4a4a` to ensure comfortable legibility.

## Typography
Typography relies on a clean dual-font architecture. **Space Grotesk** is utilized for headlines and labels, delivering a geometric, contemporary edge, while **Inter** is deployed for body text to ensure optimal readability across dense information layouts and variable screen sizes.

## Layout & Spacing
The layout is structured on a responsive grid system utilizing consistent 1rem gutters and 1.5rem margins. A predictable scaling factor ensures rhythm and whitespace balance across mobile, tablet, and desktop viewports, preventing visual clutter while maintaining strong spatial relationships.

## Elevation & Depth
Elevation is primarily communicated through subtle tonal layers and clean, low-contrast outlines rather than heavy drop shadows. This maintains a flat, modern architectural feel while preserving clear visual hierarchy between overlapping containers, cards, and floating elements.

## Shapes
The design system adopts a **Soft** roundedness level. UI elements feature subtle, refined corners (0.25rem base radius), avoiding overly aggressive pill shapes or harsh 0px square corners to strike a balance between professional restraint and modern design.

## Components
Components are built to reflect the system's neutral, high-contrast personality in a dark mode context:
- **Buttons:** Solid primary buttons use `#1a1a1a` backgrounds with typography, featuring soft rounded corners.
- **Inputs:** Clean borders utilizing neutral tones with clear focus states.
- **Cards & Containers:** Flat surfaces defined by clean outlines and subtle tonal separation.