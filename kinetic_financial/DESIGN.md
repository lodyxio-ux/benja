---
name: Kinetic Financial
colors:
  surface: '#fdf8f8'
  surface-dim: '#ddd9d8'
  surface-bright: '#fdf8f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f7f3f2'
  surface-container: '#f1edec'
  surface-container-high: '#ebe7e6'
  surface-container-highest: '#e5e2e1'
  on-surface: '#1c1b1b'
  on-surface-variant: '#444748'
  inverse-surface: '#313030'
  inverse-on-surface: '#f4f0ef'
  outline: '#747878'
  outline-variant: '#c4c7c7'
  surface-tint: '#5f5e5e'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#1c1b1b'
  on-primary-container: '#858383'
  inverse-primary: '#c8c6c5'
  secondary: '#7d525d'
  on-secondary: '#ffffff'
  secondary-container: '#fec6d2'
  on-secondary-container: '#7a505a'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#061e25'
  on-tertiary-container: '#708890'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e5e2e1'
  primary-fixed-dim: '#c8c6c5'
  on-primary-fixed: '#1c1b1b'
  on-primary-fixed-variant: '#474646'
  secondary-fixed: '#ffd9e0'
  secondary-fixed-dim: '#efb8c4'
  on-secondary-fixed: '#31111b'
  on-secondary-fixed-variant: '#633b45'
  tertiary-fixed: '#cee7f0'
  tertiary-fixed-dim: '#b2cad3'
  on-tertiary-fixed: '#061e25'
  on-tertiary-fixed-variant: '#344a52'
  background: '#fdf8f8'
  on-background: '#1c1b1b'
  surface-variant: '#e5e2e1'
typography:
  display-lg:
    fontFamily: Hanken Grotesk
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 52px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Hanken Grotesk
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Hanken Grotesk
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 34px
  headline-md:
    fontFamily: Hanken Grotesk
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Hanken Grotesk
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Hanken Grotesk
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-lg:
    fontFamily: Hanken Grotesk
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.01em
  label-sm:
    fontFamily: Hanken Grotesk
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  gutter: 16px
  margin-mobile: 20px
  margin-desktop: 40px
---

## Brand & Style
The design system adopts a **Modern Corporate** aesthetic with a **High-Contrast / Bold** layout, heavily inspired by contemporary health and lifestyle applications. The goal is to humanize financial and task management by using a warm, paper-like foundation contrasted against stark, utilitarian navigation and vibrant accent blocks.

The interface prioritizes clarity and approachability, utilizing "airy" whitespace and high-impact functional blocks. It removes the clinical coldness typically associated with finance, replacing it with a tactile, editorial feel that encourages daily engagement and task completion.

## Colors
This design system uses a sophisticated, five-color palette to create clear information hierarchies. 

- **Primary Background (#F4EFE6):** A warm, off-white "bone" tone that serves as the canvas for the entire application, reducing eye strain and providing a premium feel.
- **Primary Text & Navigation (#121212):** Used for deep-black navigation bars, primary buttons, and heavy headings to provide maximum contrast.
- **Accent Palette:** 
    - **Pink (#F3BCC8):** Used for high-priority alerts, primary action containers, or hero data points.
    - **Blue (#AEC6CF):** Used for secondary information, informational cards, or progress tracking.
    - **Green (#B0E57C):** Specifically reserved for positive financial growth, task completion, and success states.

## Typography
The system utilizes **Hanken Grotesk** across all roles to maintain a clean, modernist look. The typographic hierarchy relies on significant weight variations—using Bold and Semi-Bold for data visualization and headlines to create a rhythmic, structured flow. Body text remains light and spacious to ensure legibility against the tinted background. Numbers in financial contexts should use the 'tabular lining' OpenType feature where possible to ensure columns of figures align perfectly.

## Layout & Spacing
The layout follows a **Fluid Grid** model with an emphasis on vertical rhythm. 

- **Containers:** Content is housed in distinct cards or full-bleed vertical sections.
- **Margins:** A generous 20px side margin on mobile creates a centered, focused column of information.
- **Grids:** For data-heavy dashboards, use a 12-column grid on desktop and a 4-column grid on mobile. 
- **Grouping:** Related financial items (e.g., individual transactions) use small spacing (8px), while distinct modules (e.g., Spending Graph vs. Task List) use large spacing (32px) to provide clear visual separation without the need for horizontal rules.

## Elevation & Depth
Depth is created through **Tonal Layering** rather than traditional shadows. 

1.  **Level 0 (Base):** The #F4EFE6 canvas.
2.  **Level 1 (Cards):** White (#FFFFFF) or tinted accent cards (#F3BCC8, #AEC6CF) sit flat on the base.
3.  **Level 2 (Navigation):** The primary navigation bar is #121212, appearing as a "floating" or anchored high-contrast element that visually dominates the lower third of the screen.

**Shadows:** Shadows are almost entirely avoided. If necessary for extreme focus (e.g., a modal), use a very soft, diffused ambient shadow: `0 20px 40px rgba(18, 18, 18, 0.05)`.

## Shapes
The shape language is defined by significant, friendly roundedness. 
- **Standard Cards/Buttons:** 16px (1rem) corner radius.
- **Large Hero Elements:** 24px (1.5rem) corner radius.
- **Inner Elements:** Nested items within cards should have a slightly reduced radius (12px) to maintain visual nesting harmony.
- **Icons:** Use thin-stroke (1.5px) geometric icons with rounded terminals to match the font's softened corners.

## Components

### Buttons
- **Primary:** Solid #121212 background with white text. Fully rounded (pill) or 16px radius.
- **Secondary:** Solid #F3BCC8 (Pink) or #AEC6CF (Blue) background with #121212 text.
- **Ghost:** No background, #121212 thin border (1px).

### Cards
Cards are the primary vehicle for data. They should never have shadows; instead, use background color fills to differentiate sections. Headers within cards should be bold and concise.

### Navigation Bars
Navigation bars are solid #121212. Icons within should be white or high-contrast pink for the active state. The center action (e.g., "Add Transaction") should be a floating circle with a distinct accent color.

### Inputs & Selectors
Fields should use a subtle background tint (5% opacity of #121212) or a simple 1px bottom border. Labels are always positioned above the input in `label-sm` style.

### Data Visualization
Charts should use the Secondary Accent Blue (#AEC6CF) for "neutral" data and Green (#B0E57C) for "positive" data. Lines should be smooth and rounded, avoiding sharp angles.