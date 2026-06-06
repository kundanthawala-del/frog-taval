---
name: Luxe Bloom
colors:
  surface: '#fff8f8'
  surface-dim: '#edd4d8'
  surface-bright: '#fff8f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#fff0f2'
  surface-container: '#ffe8ec'
  surface-container-high: '#fbe2e6'
  surface-container-highest: '#f5dce1'
  on-surface: '#25181b'
  on-surface-variant: '#584046'
  inverse-surface: '#3c2c30'
  inverse-on-surface: '#ffecef'
  outline: '#8c7076'
  outline-variant: '#dfbec5'
  surface-tint: '#b41b5c'
  primary: '#860040'
  on-primary: '#ffffff'
  primary-container: '#ad1457'
  on-primary-container: '#ffc0cf'
  inverse-primary: '#ffb1c5'
  secondary: '#805062'
  on-secondary: '#ffffff'
  secondary-container: '#fec1d6'
  on-secondary-container: '#7b4c5e'
  tertiary: '#4e3e44'
  on-tertiary: '#ffffff'
  tertiary-container: '#66555c'
  on-tertiary-container: '#e2cbd3'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffd9e1'
  primary-fixed-dim: '#ffb1c5'
  on-primary-fixed: '#3f001a'
  on-primary-fixed-variant: '#8f0045'
  secondary-fixed: '#ffd9e4'
  secondary-fixed-dim: '#f2b6cb'
  on-secondary-fixed: '#330f1f'
  on-secondary-fixed-variant: '#65394b'
  tertiary-fixed: '#f4dce4'
  tertiary-fixed-dim: '#d7c1c8'
  on-tertiary-fixed: '#25181e'
  on-tertiary-fixed-variant: '#524249'
  background: '#fff8f8'
  on-background: '#25181b'
  surface-variant: '#f5dce1'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  headline-md-mobile:
    fontFamily: Playfair Display
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  title-lg:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: '1.5'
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
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 24px
  lg: 48px
  xl: 80px
  container-max: 1280px
  gutter: 24px
  margin-mobile: 16px
---

## Brand & Style
The design system is rooted in a **Minimalist-Elegant** aesthetic, prioritizing clarity, breathability, and a premium editorial feel. It targets a discerning audience that values quality and a gentle user experience. The interface evokes a sense of calm and inclusivity through generous whitespace, high-contrast legibility, and a sophisticated color story.

The visual narrative avoids cluttered layouts, instead using "negative space" as a structural element to draw focus toward high-quality product photography. The interaction model is intentional and soft, ensuring that users of all ages feel a sense of trust and ease as they navigate the shopping journey.

## Colors
This design system utilizes a refined tonal palette of pinks contrasted against a crisp white background. 
- **Deep Rose (#AD1457)**: Used sparingly for high-priority actions, accents, and critical links to maintain a premium feel without overwhelming the eye.
- **Blush Pink (#F8BBD0)**: Acts as a secondary layer for highlights, soft buttons, or categorized backgrounds.
- **Soft Pink (#FCE4EC)**: Reserved for large surface areas, gentle banners, or subtle section separation.
- **Neutrals**: Pure white (#FFFFFF) is the primary canvas. Typography uses a deep charcoal rather than pure black to soften the visual impact while maintaining high contrast for accessibility.

## Typography
The typographic hierarchy relies on the contrast between the traditional elegance of **Playfair Display** and the modern, utilitarian clarity of **Inter**. 

- **Headlines**: Use Playfair Display to establish a premium editorial tone. Tracking should be slightly tightened on larger display sizes.
- **Body Text**: Use Inter for all functional information. A base size of 18px for `body-lg` ensures high legibility for older demographics.
- **Labels**: Small caps or uppercase styling is encouraged for metadata and labels to differentiate them from standard body copy without increasing font size.
- **Accessibility**: Ensure a minimum contrast ratio of 4.5:1 for all text elements against their respective backgrounds.

## Layout & Spacing
The layout follows a **Fixed Grid** philosophy for desktop to maintain the editorial composition, transitioning to a fluid model for mobile devices.

- **Desktop**: 12-column grid with a 1280px max-width. Gutters are kept wide (24px) to emphasize the minimalist aesthetic.
- **Mobile**: Single column with 16px side margins.
- **Rhythm**: Spacing follows an 8px baseline. Use `lg` (48px) or `xl` (80px) vertical spacing between major sections to prevent the UI from feeling cramped.
- **Touch Targets**: All interactive elements (links, buttons, icons) must maintain a minimum hit area of 44x44px.

## Elevation & Depth
Depth is conveyed through **Ambient Shadows** and tonal layering. The design avoids heavy, dark shadows in favor of light, diffused lifts that feel airy and "cloud-like."

- **Level 1 (Surface)**: White background.
- **Level 2 (Cards/Inputs)**: Subtle 1px borders in #F8BBD0 or a very soft shadow (0px 4px 20px rgba(173, 20, 87, 0.05)).
- **Level 3 (Modals/Dropdowns)**: A more pronounced but still soft shadow (0px 12px 40px rgba(0, 0, 0, 0.08)) to indicate significant elevation above the page.

Glassmorphism may be used sparingly for fixed navigation bars (Backdrop blur: 10px, Opacity: 80% White) to maintain context as the user scrolls.

## Shapes
The shape language is **Soft** but structured. 
- **Buttons and Inputs**: Use a 0.25rem (4px) corner radius to maintain a professional, high-end look that is more sophisticated than fully rounded "pill" shapes.
- **Product Cards**: May use a larger `rounded-lg` (8px) radius to feel more approachable and gentle.
- **Imagery**: Product photography should feature consistent aspect ratios (typically 4:5 for fashion/lifestyle) with slightly softened corners to match the UI.

## Components
- **Buttons**:
  - *Primary*: Deep Rose (#AD1457) background, White text. Bold, 18px padding vertical.
  - *Secondary*: Soft Pink (#FCE4EC) background, Deep Rose text.
  - *Ghost*: Transparent with a 1px Blush Pink border.
- **Input Fields**: Large fields (56px height) with 16px internal padding. Labels stay visible above the field. Use a 1px Deep Rose border only on focus.
- **Cards**: Minimalist containers with no border; elevation is defined by a very light shadow on hover to provide tactile feedback.
- **Chips**: Used for size or color selection. Selected state uses a Deep Rose border and light pink background.
- **Lists**: High vertical padding (16px+) between list items to ensure they are easily tappable.
- **Featured Carousel**: Large-scale image headers with Playfair Display overlay text, using Soft Pink as a tinted overlay for legibility.