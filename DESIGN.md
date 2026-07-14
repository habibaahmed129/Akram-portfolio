---
name: Executive Alpha
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#393939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1b1b1b'
  surface-container: '#1f1f1f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353535'
  on-surface: '#e2e2e2'
  on-surface-variant: '#c5c6cd'
  inverse-surface: '#e2e2e2'
  inverse-on-surface: '#303030'
  outline: '#8f9097'
  outline-variant: '#44474d'
  surface-tint: '#b9c7e4'
  primary: '#b9c7e4'
  on-primary: '#233148'
  primary-container: '#0a192f'
  on-primary-container: '#74829d'
  inverse-primary: '#515f78'
  secondary: '#b6c4ff'
  on-secondary: '#05297a'
  secondary-container: '#264191'
  on-secondary-container: '#9db2ff'
  tertiary: '#d2bbff'
  on-tertiary: '#3f008e'
  tertiary-container: '#220053'
  on-tertiary-container: '#9760ff'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#d6e3ff'
  primary-fixed-dim: '#b9c7e4'
  on-primary-fixed: '#0d1c32'
  on-primary-fixed-variant: '#39475f'
  secondary-fixed: '#dce1ff'
  secondary-fixed-dim: '#b6c4ff'
  on-secondary-fixed: '#00164e'
  on-secondary-fixed-variant: '#264191'
  tertiary-fixed: '#eaddff'
  tertiary-fixed-dim: '#d2bbff'
  on-tertiary-fixed: '#25005a'
  on-tertiary-fixed-variant: '#5a00c6'
  background: '#131313'
  on-background: '#e2e2e2'
  surface-variant: '#353535'
typography:
  display:
    fontFamily: Montserrat
    fontSize: 64px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Montserrat
    fontSize: 40px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-lg-mobile:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Montserrat
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.2'
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  container-max: 1280px
  gutter: 24px
  margin-desktop: 64px
  margin-mobile: 20px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 32px
  section-gap: 120px
---

## Brand & Style
The design system is engineered for an Asset Management Director, blending the traditional stability of high finance with the forward-thinking agility of modern technology. The brand personality is authoritative, precise, and sophisticated. 

The aesthetic follows a **Corporate / Modern** style with subtle **Glassmorphism** influences to prevent the interface from feeling static. It prioritizes clarity and information density, ensuring that the Director's career trajectory and complex financial achievements are immediately legible. The emotional response is one of institutional trust, underpinned by a sharp, contemporary edge that signals digital literacy and innovation.

## Colors
The palette is rooted in "Financial Navy" and Black to establish a foundation of gravitas. 

- **Dark Mode (Default):** Uses a true black (`#000000`) for the base background to provide infinite depth, with Deep Navy (`#0A192F`) used for elevated surfaces like cards and headers. Royal Blue and Purple serve as high-energy accents for call-to-actions and data visualizations.
- **Light Mode:** Shifts to a pristine white background with light slate-grey surfaces. The Deep Navy transitions from a background color to the primary typographic color to maintain high contrast and readability.

In both modes, the Purple (`#7C3AED`) is used sparingly as a "highlight" color to draw attention to key metrics or active states, distinguishing the Director’s profile from more conservative, monochrome competitors.

## Typography
The typographic system uses a pairing of **Montserrat** for impact and **Inter** for utility. 

- **Headlines:** Montserrat’s geometric construction provides a clean, architectural feel. High-level headers should use bold weights with tight letter spacing to convey strength.
- **Body:** Inter is utilized for all long-form content and data descriptions. Its high x-height ensures readability even at smaller sizes in dense experience cards.
- **Scale:** Large display type is reserved for the Hero section. On mobile, headlines scale down aggressively to ensure no more than three words per line, maintaining the "executive" feel without overwhelming the viewport.

## Layout & Spacing
The layout follows a **12-column fluid grid** for desktop, transitioning to a **4-column grid** for mobile. 

The "Executive Alpha" rhythm relies on generous vertical whitespace (`section-gap`) to separate career phases, allowing the user to digest one milestone at a time. Experience cards should be grouped in a 2-column or 3-column layout on desktop but must stack vertically on mobile. 

Horizontal alignment is critical; all text blocks should align to the grid's left edge to create a strong "axis of stability" that guides the eye downward through the portfolio.

## Elevation & Depth
This design system uses **Tonal Layers** combined with **Low-contrast Outlines** to create depth without the "fuzziness" of traditional shadows.

1.  **Level 0 (Base):** Pure Black (Dark) or Pure White (Light).
2.  **Level 1 (Cards/Navigation):** Surface color (`#0A192F` or `#F1F5F9`) with a 1px solid border at 10% opacity.
3.  **Level 2 (Hover/Active):** Surfaces receive a subtle backdrop blur (8px) and a slightly brighter border to simulate the element lifting toward the user.

Shadows, if used, must be "Ambient Shadows": very large blur (32px+), low opacity (15%), and tinted with the Primary Navy color rather than neutral grey.

## Shapes
The shape language is **Soft (0.25rem)**. This slight rounding takes the "edge" off the corporate aesthetic, making the UI feel modern and engineered rather than dated or institutional. 

- **Buttons:** 0.25rem radius for a sharp, professional look.
- **Experience Cards:** 0.5rem (rounded-lg) to distinguish them as primary containers.
- **Skill Tags:** Full pill-shape (rounded-xl) to provide a visual contrast against the rectangular grid elements.

## Components
- **Navigation Header:** Must be persistent (sticky) with a backdrop blur effect. Use `label-md` for links with a Purple underline transition on hover.
- **Hero Section:** Supports a high-resolution professional headshot with a subtle gradient overlay (Black to Transparent) to ensure `display` typography remains legible.
- **Experience Cards:** Use a structured header within the card: Company Name (`headline-md`), Role (`label-md` in Purple), and Date Range (`label-sm`). Content should be bulleted using `body-md`.
- **Skill Tags:** Small, pill-shaped containers with a semi-transparent background of the Secondary or Tertiary color. No borders.
- **Buttons:**
    - *Primary:* Solid Royal Blue with white text.
    - *Secondary:* Ghost style (transparent background) with a 1px Purple border.
- **Input Fields:** Bottom-border only or very light subtle containers. Focus state should trigger a 1px solid Purple border and a subtle glow.
- **Data Visualization (Additional):** Use thin, elegant lines for charts, prioritizing the Purple accent for trend lines to symbolize growth and performance.