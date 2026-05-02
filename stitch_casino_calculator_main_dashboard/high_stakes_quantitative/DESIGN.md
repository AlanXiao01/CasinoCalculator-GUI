---
name: High-Stakes Quantitative
colors:
  surface: '#111319'
  surface-dim: '#111319'
  surface-bright: '#36393f'
  surface-container-lowest: '#0b0e13'
  surface-container-low: '#191c21'
  surface-container: '#1d2025'
  surface-container-high: '#272a30'
  surface-container-highest: '#32353b'
  on-surface: '#e1e2ea'
  on-surface-variant: '#d1c5b0'
  inverse-surface: '#e1e2ea'
  inverse-on-surface: '#2e3036'
  outline: '#9a8f7c'
  outline-variant: '#4e4636'
  surface-tint: '#edc152'
  primary: '#ffd675'
  on-primary: '#3f2e00'
  primary-container: '#e5b94b'
  on-primary-container: '#624a00'
  inverse-primary: '#775a00'
  secondary: '#4edea3'
  on-secondary: '#003824'
  secondary-container: '#00a572'
  on-secondary-container: '#00311f'
  tertiary: '#fed76a'
  on-tertiary: '#3d2e00'
  tertiary-container: '#e1bb51'
  on-tertiary-container: '#604b00'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffdf99'
  primary-fixed-dim: '#edc152'
  on-primary-fixed: '#251a00'
  on-primary-fixed-variant: '#5a4300'
  secondary-fixed: '#6ffbbe'
  secondary-fixed-dim: '#4edea3'
  on-secondary-fixed: '#002113'
  on-secondary-fixed-variant: '#005236'
  tertiary-fixed: '#ffdf90'
  tertiary-fixed-dim: '#e9c258'
  on-tertiary-fixed: '#241a00'
  on-tertiary-fixed-variant: '#584400'
  background: '#111319'
  on-background: '#e1e2ea'
  surface-variant: '#32353b'
typography:
  display-lg:
    fontFamily: Cormorant Garamond
    fontSize: 48px
    fontWeight: '600'
    lineHeight: '1.1'
  headline-md:
    fontFamily: Cormorant Garamond
    fontSize: 24px
    fontWeight: '500'
    lineHeight: '1.2'
  data-lg:
    fontFamily: JetBrains Mono
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.0'
    letterSpacing: -0.02em
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1.0'
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 4px
  xs: 8px
  sm: 16px
  md: 24px
  lg: 40px
  xl: 64px
  gutter: 20px
  margin: 32px
---

## Brand & Style

The design system is engineered to evoke the atmosphere of an exclusive, high-limit casino lounge, blended with the clinical precision of a financial trading floor. It targets sophisticated users who view gaming through the lens of mathematics, probability, and risk management. The aesthetic is "Elite Precision"—a mix of **Minimalism** for clarity, **Glassmorphism** for depth, and **Tactile** accents to ground the experience in physical reality.

The emotional response should be one of "calm authority." By using dark, expansive backgrounds and luminous gold accents, the UI signals premium value and serious intent. Interactive elements use subtle glows to represent "active stakes," ensuring the user feels in control of a high-performance analytical engine.

## Colors

The palette is rooted in a "Midnight Casino" theme. The primary foundation is a duo of deep blacks and navies, providing a high-contrast stage for mathematical data. 

- **Primary Gold (#e5b94b):** Reserved for core brand elements, primary actions, and "winning" states.
- **Vibrant Felt (#10b981):** Used for "The Table" areas, positive probability indicators, and success metrics.
- **Deep Felt (#0f5d32):** Used for large surface areas to provide the textural feel of a physical card table without being distracting.
- **Mathematical Amber (#ffd76a):** A secondary gold used specifically for highlighting numerical changes and active data points.
- **Functional Grays:** A range of desaturated navies are used for borders and inactive states to maintain the cool, dark atmosphere.

## Typography

This design system employs a tri-font strategy to separate brand identity, UI control, and analytical data:

1.  **Cormorant Garamond (Headline):** Used for section titles and brand moments. It brings an air of heritage and "old-world" prestige. Use it sparingly and in large sizes for maximum impact.
2.  **Inter (UI/Control):** The workhorse for all interface controls, descriptions, and labels. It ensures legibility in dense layouts.
3.  **JetBrains Mono (Mathematical):** Specifically for values that change frequently—odds, counts, bankroll, and percentages. The monospaced nature prevents "layout jump" as numbers tick up or down and reinforces the technical, strategy-focused nature of the app.

## Layout & Spacing

The design system utilizes a **12-column fixed grid** for desktop dashboards and a fluid single-column for mobile. Given the high data density, the spacing rhythm follows a strict 4px baseline.

Layouts are divided into "Command Modules" (sidebar navigation and setup) and "The Arena" (central game board or chart). Margins are generous (32px) to prevent the dark interface from feeling cramped, while internal card padding is tighter (16px) to allow for the display of complex data tables and charts without excessive scrolling.

## Elevation & Depth

Hierarchy is established through **Tonal Layers** and **Glassmorphism**, rather than traditional heavy shadows.

- **Level 0 (Base):** Deep Charcoal (#0a0d12).
- **Level 1 (Cards/Modules):** Deep Navy (#12161e) with a 1px gold or subtle navy border.
- **Level 2 (Active Overlays):** Semi-transparent surfaces with a 20px backdrop blur (Glassmorphism). 
- **The "Glow":** High-priority elements (like a "Double Down" recommendation) use an outer glow matched to the element's primary color (Gold or Green) to simulate light reflecting off a luxury surface.

## Shapes

The shape language is **Soft (0.25rem)**. This provides a professional, architectural feel that avoids the "playfulness" of highly rounded corners. 

- **Containers:** Standard cards use `rounded-md` (4px).
- **Interactive Surfaces:** Buttons and input fields use `rounded-md` to maintain consistency.
- **The Game Board:** Specific "Felt" areas may use larger radii (16px+) to mimic the curved edges of physical casino tables.
- **Cards:** Playing card visualizations should have a standard 8px radius to feel familiar and tactile.

## Components

- **Buttons:** 
    - *Primary:* Solid gold gradient (#e5b94b to #ffd76a) with dark text. 
    - *Secondary:* Ghost style with 1px gold border and gold text.
- **Inputs:** Darker than the surface (#0a0d12), using 1px gold borders on focus. Labels should use Inter (Semi-bold) for clarity.
- **Charts:** Use "Felt Green" gradients for fill areas and Gold lines for data paths. Points should have a subtle outer glow.
- **The "Recommendation" Banner:** A prominent, glassmorphic card with a thick gold left-border, using Cormorant Garamond for the action name (e.g., "STAND") and JetBrains Mono for the supporting probability.
- **Toggles:** Use a physical "switch" aesthetic, with the "on" state glowing in Felt Green.
- **Data Tiles:** Small, high-density blocks showing specific metrics (e.g., True Count). Values are displayed in JetBrains Mono at a larger scale than their Inter labels.