# DFP OÜ design system

## Visual direction

Build a clear, restrained website for an Estonian construction and renovation company. Use the supplied DFP logo as the source of truth. The site should feel practical, established, and easy to navigate. Prefer real service information, readable typography, and deliberate spacing over decoration.

## Brand colors

- **Ink:** `#191919` for text and selected dark surfaces.
- **Paper:** `#FFFFFF` for the main page and hero background.
- **White:** `#FFFFFF` for the header and about/contact panels.
- **Logo yellow:** `#FFA600` for buttons, bullets, small rules, and selected emphasis.
- **Yellow hover:** `#FFBF3D` for interactive hover states.
- **Text-safe amber:** `#A85E00` for emphasis text on white.
- **Secondary text:** `#666666` for descriptions and supporting information.
- **Lines:** `#E2E2E2` for quiet borders and dividers.
- **Service surface:** `#202020` for the services section only.

Use a crisp white background, black text, and the bright yellow from the supplied DFP mark. Keep the hero and contact areas light, and use charcoal for the services section only. Use yellow consistently for buttons, rules, bullets, and emphasis. Do not introduce unrelated accent colors, gradients, glow effects, or multicolor decoration.

## Typography

- Use Manrope for headings and DM Sans for navigation, body copy, controls, and labels.
- Use sentence case for paragraphs and headings. Use uppercase only for the logo lockup, short eyebrow labels, and compact metadata.
- Keep one type style across the whole logo lockup. Do not make service links smaller, lighter, or differently cased from the rest of the lockup.
- Prefer clear sizes and comfortable line height. Avoid oversized display text that dominates the content.
- Write direct, specific copy. Avoid generic claims, filler, and exaggerated promotional language.

## Header and logo

- Keep the header on one horizontal row at desktop widths.
- Put the logo first, followed immediately by this single uppercase lockup: `EHITUS • LAMMUTUS • REMONT • KOLIMISTEENUS • TRANSPORT`.
- Keep all lockup text uppercase, in one consistent font style, with orange bullet separators.
- Keep the regular navigation, language switcher, and phone link to the right of the lockup.
- On small screens, preserve a clear logo and compact navigation without overlap. If space is tight, simplify secondary navigation before shrinking the logo lockup to unreadable text.

## Layout and components

- Use a centered content width with generous, consistent page gutters.
- Align section headings, copy, service rows, and contact details to a clear grid.
- Use simple rectangular buttons with clear labels and a small arrow where useful. Yellow is the main action color; dark text on yellow, white text on black.
- Separate service rows with thin neutral borders. Use hover states only to clarify interactivity.
- Keep phone and email as direct `tel:` and `mailto:` links.

## Hero

- Use a quiet light field with strong contrast, a clear company/service statement, a short factual description, and one prominent contact action.
- Keep the hero free of stock photos and oversized decorative shapes. A small experience proof panel may sit beside the text.
- Keep the headline professional and proportionate. Give the supporting copy and action room to breathe.

## Motion and accessibility

- Use motion only to explain state or support navigation. Prefer short opacity or position transitions on small elements.
- Use a brief entrance for the hero copy and experience panel, a restrained stagger for service rows, and a small arrow movement on hover. Avoid looping motion and scroll parallax.
- Respect `prefers-reduced-motion`.
- Maintain keyboard focus visibility, semantic headings, descriptive link labels, and readable contrast.
- Make language switching work for all visible copy, including header links and service content.

## Implementation

- Keep the site framework-free: semantic HTML, CSS, and vanilla JavaScript.
- Reuse the existing CSS tokens and component patterns. Avoid duplicate override blocks; when changing a component, edit its canonical rule.
- Keep HTML indented and split into readable lines. Keep user-visible copy in the language dictionary when it is localized.
- After every site change, commit on `main` and push to `origin/main` using the configured SSH key.
