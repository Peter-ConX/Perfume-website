---
name: Aurum Ethereal
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#393939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1c1b1b'
  surface-container: '#20201f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353535'
  on-surface: '#e5e2e1'
  on-surface-variant: '#d0c5af'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#313030'
  outline: '#99907c'
  outline-variant: '#4d4635'
  surface-tint: '#e9c349'
  primary: '#f2ca50'
  on-primary: '#3c2f00'
  primary-container: '#d4af37'
  on-primary-container: '#554300'
  inverse-primary: '#735c00'
  secondary: '#c6c7c2'
  on-secondary: '#2f312e'
  secondary-container: '#484a46'
  on-secondary-container: '#b8b9b4'
  tertiary: '#d0cecd'
  on-tertiary: '#313030'
  tertiary-container: '#b5b2b2'
  on-tertiary-container: '#464545'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffe088'
  primary-fixed-dim: '#e9c349'
  on-primary-fixed: '#241a00'
  on-primary-fixed-variant: '#574500'
  secondary-fixed: '#e3e3de'
  secondary-fixed-dim: '#c6c7c2'
  on-secondary-fixed: '#1a1c19'
  on-secondary-fixed-variant: '#454744'
  tertiary-fixed: '#e5e2e1'
  tertiary-fixed-dim: '#c9c6c5'
  on-tertiary-fixed: '#1c1b1b'
  on-tertiary-fixed-variant: '#474646'
  background: '#131313'
  on-background: '#e5e2e1'
  surface-variant: '#353535'
typography:
  display-lg:
    fontFamily: Bodoni Moda
    fontSize: 80px
    fontWeight: '400'
    lineHeight: 90px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Bodoni Moda
    fontSize: 48px
    fontWeight: '400'
    lineHeight: 56px
  headline-lg-mobile:
    fontFamily: Bodoni Moda
    fontSize: 32px
    fontWeight: '400'
    lineHeight: 40px
  headline-md:
    fontFamily: Bodoni Moda
    fontSize: 32px
    fontWeight: '400'
    lineHeight: 40px
  body-lg:
    fontFamily: DM Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 32px
    letterSpacing: 0.03em
  body-md:
    fontFamily: DM Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 28px
    letterSpacing: 0.02em
  label-caps:
    fontFamily: DM Sans
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.2em
spacing:
  unit: 8px
  container-max: 1440px
  gutter: 32px
  margin-desktop: 80px
  margin-mobile: 24px
  section-gap: 160px
---

## Brand & Style

This design system embodies the essence of luxury fragrance through a rigorous **Minimalist** aesthetic infused with editorial sophistication. The brand personality is quiet, confident, and exclusive, targeting an audience that appreciates the intersection of traditional craftsmanship and modern art.

The visual language focuses on the concept of "The Void"—using generous negative space to elevate individual elements, much like a curated gallery. The emotional response is one of tranquility and timelessness. By stripping away non-essential UI ornamentation, we allow the olfactory narrative and high-fidelity photography to remain the primary focus.

## Colors

The palette is rooted in a deep, obsidian-like black to create a sense of infinite depth. Soft Ivory serves as the primary canvas for text and structural lines, providing a gentler contrast than pure white. 

Warm Metallic Gold is reserved strictly for high-value moments: brand signatures, active states, and call-to-action highlights. This triad creates a chiaroscuro effect, mirroring the interplay of light and shadow on a glass fragrance bottle.

## Typography

The typographic hierarchy relies on a dramatic contrast between the classical elegance of **Bodoni Moda** and the clinical precision of **DM Sans**. 

Headlines use high-contrast strokes to evoke editorial prestige. For body copy, we employ wide-tracked sans-serifs to maximize legibility and maintain an "airy" feeling. Labels and secondary navigation items are always set in uppercase with significant letter-spacing to reinforce the premium, industrial-design quality of the brand.

## Layout & Spacing

The layout follows a **Fixed Grid** model on desktop to preserve intentional white space at the edges of the viewport. We utilize a 12-column system with wide gutters to allow imagery and text blocks to breathe.

Spacing is aggressive; "Section Gaps" are used to clearly separate different fragrance notes or collections, ensuring the user is never overwhelmed. On mobile, the margins tighten but the vertical rhythm remains expansive. Content should never feel "packed"—if in doubt, increase the padding.

## Elevation & Depth

In line with the minimalist-luxury theme, we avoid traditional drop shadows. Depth is achieved through **Tonal Layering** and **Low-Contrast Outlines**.

- **Surfaces:** Use `#1A1A1A` for elevated cards against the `#0A0A0A` background.
- **Borders:** Hairline borders (0.5pt to 1pt) in Soft Ivory at 15% opacity define interactive areas.
- **Interaction:** Upon hover, elements may transition to a Gold border or subtly increase in opacity. No physical "lift" or heavy shadows are permitted.

## Shapes

This design system utilizes **Sharp** edges (`0px` radius) exclusively. The architectural precision of 90-degree angles reflects the luxury packaging and heavy glass silhouettes of the fragrance industry. Rounding is only permitted for functional elements that are inherently circular, such as radio buttons or specific iconography.

## Components

### Buttons
Primary buttons are outlined in Soft Ivory with a Gold hover state. They use the `label-caps` typography style. Padding is generous on the horizontal axis (e.g., 40px) to create a wide, stable footprint.

### Input Fields
Inputs are minimalist underlines rather than boxes. The label sits above the line in a smaller, wide-tracked font. Upon focus, the underline transitions from Soft Ivory to Gold.

### Cards
Fragrance product cards are borderless, relying on the product photography and centered text alignment. There is no background color change for cards; they sit directly on the primary background to maintain the "infinite" feel.

### Lists & Navigation
Navigation items are understated. The active page is indicated by a simple Gold dot or a slight increase in font weight. Lists (such as ingredients or fragrance notes) use high line-height to ensure every item feels distinct and curated.

### Image Carousels
Carousels should use "ghost" controls (simple arrows without backgrounds) and progress indicators that are thin, horizontal lines rather than dots.