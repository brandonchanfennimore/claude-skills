---
name: ui-design-rules
description: Design rules and a do-not list to apply whenever building, styling or reviewing any UI, web page, component or landing page.
---

# UI Design Rules

Apply these rules to every UI you build or edit. If a request conflicts with them, point out the conflict before going ahead.

## Do: Visual design
- Nested rounded corners: inner radius = outer radius minus the padding between them.
- Borders: use alpha colors like `rgb(0 0 0 / 0.12)` instead of solid hex, so they blend into any background.
- Palettes: build colors in OKLCH, not HSL, so equal lightness actually looks equal.
- Gradients (when one is needed): interpolate in OKLCH, e.g. `linear-gradient(90deg in oklch, blue, orange)`, so they don't go grey in the middle.
- Tint grays slightly blue. Use one hue per color, and make dark-mode colors less saturated.
- Use one accent color. Tint text that sits on colored backgrounds.
- Layer shadows (several soft ones) instead of one heavy shadow.
- Dark mode: show depth with lighter surfaces, not shadows.
- Icons: keep one consistent set, and match the stroke width to the weight of the text next to it.
- Scrolling areas and carousels: fade the edges with `mask: linear-gradient(90deg, transparent, black 15% 85%, transparent)`.
- Full-height sections: use `100dvh`, never `100vh` (it breaks in Safari).
- Images on white or colored backgrounds: use `mix-blend-mode: multiply` so the white disappears.
- Keep text contrast high, and use a design system (tokens for color, spacing, radius, type).

## Do: Typography
- Left-align long text. Keep body text at regular weight.
- Tighten headline line height, use sentence case, and use `text-wrap: balance` on headlines.
- Put more space above headings than below them. Gaps should be about the height of the small text, and items should line up on the text baseline.
- Right-align numbers in tables and use tabular figures (`font-variant-numeric: tabular-nums`).
- Reserve bold width so hover/active states don't shift the layout. Use `text-box-trim` where supported.
- Details: offset underlines (`text-underline-offset`), space superscripts properly, use fluid type sizes (`clamp()`), put acronyms in small caps, use curly quotes, truncate long names in the middle, turn on `hyphens: auto` for long text, and clamp titles to a set number of lines.

## Do: Layout and buttons
- Button text should fill about half the button's height. Give buttons more padding on the sides than on top and bottom.
- Labels say what the button does ("Save changes", not "Submit").
- Keep destructive actions (Delete) far away from Save.
- Make the main call-to-action stand out. Make landing-page CTAs bigger. Add a CTA to empty states.
- Show the real product, make the main feature biggest, and write specific headlines.
- Group items with spacing instead of boxes. Align things optically (by eye), not just by exact pixels.

## Do: Forms and interaction
- Use visible labels, not placeholders as labels.
- Validate when a field loses focus, show clear error states, let Enter submit, and disable the submit button once the form is sent.
- Make tap and click targets large (at least 44px on touch).
- Avoid the flash of the wrong theme on load. Set image aspect ratios so the layout doesn't jump.
- Use `scroll-margin-top` so anchor links don't land under a sticky header.
- Add loading states. Pause toasts while hovered. Set Open Graph images for link previews.

## Do: Motion and animation
- Use ease-out for things that appear or disappear, and ease-in-out for things that move across the screen. Prefer custom easing curves over the browser defaults.
- Keep it fast: dropdowns 150 to 250ms, and exits about 20% shorter than entrances.
- Buttons scale to 0.97 when pressed. Popovers start at 0.95 and grow from the element that opened them (`transform-origin`), then close back into it.
- Stagger list rows by about 30ms.
- Move objects along curved paths (arcs), not straight lines.
- Animate `transform` and `opacity`, never `left`/`top`. Animate `height: auto` smoothly. Slides go in the direction of travel.
- Use motion as feedback: shake on an error, pulse to confirm success. Only animate feedback that helps.
- Icon swaps: crossfade with a little blur on the outgoing icon (`filter: blur(4px)`). Let old and new states overlap, swap in place, and roll numbers instead of jumping to the new value.
- Drag: use springs that respond to drag speed, rubber-band past the edges, add scale and shadow to dragged items, and stretch moving toggle knobs about 12%.
- Polish: reveal with masks, use a shared `layoutId` (Framer Motion) for shared-element transitions, move a child when its parent is hovered, switch themes instantly (no color transition), and skip the delay on the next tooltip once one is already open.
- Respect `prefers-reduced-motion`.

## Design laws to apply
Fitts's, Hick's, Miller's, Jakob's, Tesler's, Postel's and Parkinson's laws, and the Doherty threshold (respond within 400ms). Gestalt: proximity, similarity, common region, uniform connectedness, Prägnanz. Effects: Von Restorff, Zeigarnik, serial position, goal-gradient, peak-end, aesthetic-usability. Principles: progressive disclosure, recognition over recall, cognitive load, default effect, Occam's razor, Pareto principle.

## Don't: Motion
- Don't animate from `scale(0)`.
- Don't add bounce to everyday UI.
- Don't animate while something is being held or dragged; it should follow the finger directly.
- Don't animate keyboard-triggered actions or UI people use constantly.
- Don't use hover effects on touch screens (wrap them in `@media (hover: hover)`).
- Don't ship shaky or jittery animations.
- Don't fade sections in as you scroll.
- Don't make buttons fade on hover.
- No beam or glow that follows the cursor.

## Don't: Decoration and color
- Purple-to-blue gradients, gradient hero text, gradient backgrounds, grain texture over a gradient.
- Blurry glows behind the hero, glassmorphism cards.
- Arrows on every button, sparkle icons, pulsing green dots, emojis in headings.
- Dithering, ASCII-art images, squircles.
- Cream backgrounds, piles of color shades and opacities.
- Low-contrast dark mode.
- Lucide icons everywhere, untouched shadcn components (restyle them to fit the design).
- Overly detailed UI or diagrams, code-style breadcrumbs.

## Don't: Typography
- Inter everywhere.
- Instrument Serif (including the Space Grotesk plus Instrument Serif pairing).
- One italic or serif-italic accent word in the headline, or italics everywhere.
- Tight negative letter spacing, too many monospace fonts.
- ALL CAPS subtitles, periods at the end of titles.

## Don't: Layout and labels
- Everything in a card, bordered containers everywhere, too many dividers.
- Rows of three icon cards, colored left-border cards, numbered sections.
- Small labels above headlines ("eyebrows"), pills, tags or badges above the headline, filler badges, little dots between words.
- Inconsistent spacing (use one spacing scale).

## Don't: Writing
- Made-up stats, two-word sentences, long repetitive text.
- Generic buzzword copy ("seamless", "unlock", "elevate", "next-gen").
- The words "quiet" and "real".
- Em dashes everywhere (in UI copy too).

## Before finishing
Check the UI against every list above and fix anything that breaks a rule.
