---
name: Heritage Broth & Grain
colors:
  surface: '#fbf9f5'
  surface-dim: '#dbdad6'
  surface-bright: '#fbf9f5'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f5f3ef'
  surface-container: '#efeeea'
  surface-container-high: '#eae8e4'
  surface-container-highest: '#e4e2de'
  on-surface: '#1b1c1a'
  on-surface-variant: '#504442'
  inverse-surface: '#30312e'
  inverse-on-surface: '#f2f0ed'
  outline: '#827471'
  outline-variant: '#d4c3bf'
  surface-tint: '#755750'
  primary: '#361f1a'
  on-primary: '#ffffff'
  primary-container: '#4e342e'
  on-primary-container: '#c19c94'
  inverse-primary: '#e5beb5'
  secondary: '#636037'
  on-secondary: '#ffffff'
  secondary-container: '#e7e1ae'
  on-secondary-container: '#67643b'
  tertiary: '#530005'
  on-tertiary: '#ffffff'
  tertiary-container: '#7c000b'
  on-tertiary-container: '#ff7e74'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdad2'
  primary-fixed-dim: '#e5beb5'
  on-primary-fixed: '#2b1611'
  on-primary-fixed-variant: '#5c403a'
  secondary-fixed: '#eae4b1'
  secondary-fixed-dim: '#cdc897'
  on-secondary-fixed: '#1e1c00'
  on-secondary-fixed-variant: '#4b4822'
  tertiary-fixed: '#ffdad6'
  tertiary-fixed-dim: '#ffb3ac'
  on-tertiary-fixed: '#410003'
  on-tertiary-fixed-variant: '#930010'
  background: '#fbf9f5'
  on-background: '#1b1c1a'
  surface-variant: '#e4e2de'
typography:
  headline-xl:
    fontFamily: Noto Serif TC
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Noto Serif TC
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  headline-md:
    fontFamily: Noto Serif TC
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1'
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
  gutter: 24px
  margin: 32px
---

## Brand & Style

This design system centers on the concept of "The Art of the Slow Simmer." It balances the rustic, artisanal nature of traditional Taiwanese noodle making with a refined, modern dining experience. The visual language is designed to be appetizing and tactile, evoking the sensory experience of a warm bowl of noodles.

The style is a hybrid of **Minimalism and Tactile Design**. It utilizes generous whitespace and clean structural layouts to ensure modern usability, while incorporating subtle physical metaphors—paper-like backgrounds, wood-grain dividers, and ink-bleed effects—to maintain a connection to Hsinchu's culinary heritage. The interface should feel like a well-curated, high-end physical menu.

## Colors

The color palette is derived directly from the dish's ingredients. 

- **Primary (Broth Brown):** Used for typography, primary navigation, and structural borders. It provides a grounded, stable foundation.
- **Secondary (Noodle Cream):** Used for large surface areas and containers. It softens the interface and makes the experience feel warm and inviting rather than clinical.
- **Tertiary (Chili Red):** Used sparingly for high-priority calls to action, price highlights, and "Chef’s Recommendation" tags.
- **Neutral (Rice Paper):** A near-white off-cream used for page backgrounds to provide a clean canvas that supports subtle textures.

## Typography

The typography system relies on the contrast between the authoritative, literary feel of **Noto Serif TC** and the friendly, open proportions of **Plus Jakarta Sans**. 

Headlines should be treated with an editorial mindset, often center-aligned to mimic traditional signage. Body text is prioritized for readability with generous line heights to ensure a relaxed browsing pace. All Traditional Chinese characters should utilize the Serif face to honor the calligraphic history of the region.

## Layout & Spacing

The design system utilizes a **Fixed Grid** model for desktop to maintain a boutique, menu-like feel, and a fluid 4-column grid for mobile devices. 

Spacing is intentionally generous (the "Breathe" principle). Large margins (XL) are used between major sections to prevent the UI from feeling "fast-food" or cluttered. Components follow an 8px rhythmic scale, ensuring that even within tight lists, there is enough "air" to allow the typography to stand out.

## Elevation & Depth

Depth is achieved through **Tonal Layering** rather than aggressive shadows. 

- **Surface Level 0 (Background):** Neutral Rice Paper (#FDFBF7) with a subtle grain texture overlay.
- **Surface Level 1 (Cards/Containers):** Noodle Cream (#FFF9C4) with a very soft, low-opacity brown tint shadow (4px blur) to suggest the element is resting on the paper.
- **Dividers:** Instead of solid lines, use thin 1px lines in Broth Brown (#4E342E) at 20% opacity, or "stamped" dashed lines.
- **Interactive States:** On hover, elements should slightly shift upwards (2px) or deepen their cream tone, mimicking the way physical paper reacts to touch.

## Shapes

The shape language is **Soft (0.25rem - 0.75rem)**. 

Completely sharp corners are avoided to keep the brand approachable, but high roundedness (pills) is avoided to prevent the design from looking too much like a modern tech startup. The subtle rounding reflects the organic nature of noodles and handmade ceramics. Image containers for food photography should use the `rounded-lg` (0.5rem) token to feel like framed photographs or menu inserts.

## Components

- **Buttons:** Primary buttons are solid Broth Brown (#4E342E) with Noodle Cream text. Secondary buttons are outlined in Brown with a transparent background. Action buttons should feel "heavy" and meaningful.
- **Chips (Dietary Tags):** Small, low-contrast labels with Chili Red (#D32F2F) text for spicy levels. Use a background of 10% opacity Red to keep them legible but secondary.
- **Menu Lists:** Use a clean vertical stack with the price floated to the right in Noto Serif. Use a thin Wood-grain or brown divider between items.
- **Cards:** Food items are presented in cards with a soft cream background. The image should be at the top, followed by the Noto Serif title.
- **Input Fields:** Minimalist design with only a bottom border in Primary Brown. Focus states highlight the border and add a very faint cream glow.
- **Signature Component - "The Chef's Stamp":** A circular or square badge in Chili Red with a slight "distressed ink" texture used to highlight heritage dishes or special promotions.