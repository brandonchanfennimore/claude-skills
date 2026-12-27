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
- Gradients (when one is needed): interpolate in OKLCH, e.g. `linear-gradient(90deg in oklch, blue, orange)`, so they don't go grey in the middle. Ease fades to transparent with extra color stops, because a straight two-stop fade leaves a visible hard line.
- Tint every gray toward the same hue: the palette's own, or slightly blue if the palette is neutral. Never mix warm and cool grays. Use one hue per color, and make dark-mode colors less saturated.
- Use one accent color. Tint text that sits on colored backgrounds.
- Layer shadows (several soft ones) instead of one heavy shadow.
- On colored backgrounds, tint shadows with the background's hue. Gray shadows look dirty there.
- Dark mode: show depth with lighter surfaces, not shadows.
- Icons: keep one consistent set, and match the stroke width to the weight of the text next to it.
- Scrolling areas and carousels: fade the edges with `mask: linear-gradient(90deg, transparent, black 15% 85%, transparent)`.
- Full-height sections: use `100svh`, so nothing moves when the mobile address bar hides. Use `100dvh` only for app shells that must always fill the visible area. Never use `100vh` (it breaks in Safari).
- Images on white or colored backgrounds: use `mix-blend-mode: multiply` so the white disappears.
- Keep text contrast high, and use a design system (tokens for color, spacing, radius, type). Fit status colors to the palette too: keep the meaning (green, red), change the shade.
- Fade overlapping items (such as avatar stacks) by setting `opacity` on the group, not on each item, or the overlaps show through.

## Do: Typography
- Left-align long text. Keep body text at regular weight. Never use thin or light weights at small sizes.
- Tighten headline line height, use sentence case, and use `text-wrap: balance` on headlines.
- Put more space above headings than below them. Gaps should be about the height of the small text, and items should line up on the text baseline.
- Right-align numbers in tables and use tabular figures (`font-variant-numeric: tabular-nums`).
- Use slashed zeros in codes, IDs and code (`font-variant-numeric: slashed-zero`), so 0 and O can't be confused.
- Hang opening quote marks outside the text edge, so every line of a quote starts on the same edge.
- Reserve bold width so hover/active states don't shift the layout. Use `text-box-trim` where supported.
- Details: offset underlines (`text-underline-offset`), space superscripts properly, use fluid type sizes (`clamp()`), put acronyms in small caps, use curly quotes, truncate long names in the middle, turn on `hyphens: auto` for long text, and clamp titles to a set number of lines.

## Do: Layout and buttons
- Button text should fill about half the button's height. Give buttons more padding on the sides than on top and bottom.
- Labels say what the button does ("Save changes", not "Submit").
- Keep button labels on one line, including on small phones. Shorten the label or stack the buttons if they don't fit.
- Keep destructive actions (Delete) far away from Save.
- Make the main call-to-action stand out. Make landing-page CTAs bigger. Add a CTA to empty states.
- Show the real product, make the main feature biggest, and write specific headlines.
- Group items with spacing instead of boxes. Align things optically (by eye), not just by exact pixels.
- Use as few alignment lines as possible: headings, text, icons and buttons in a block share the same left edge.
- Let the highlight behind an active or hovered row extend past the content, so its icon and label stay aligned with the other rows.
- Nothing scrolls the page sideways on phones. Wrap long URLs and words with `overflow-wrap: anywhere`.

## Do: Forms and interaction
- Use visible labels, not placeholders as labels.
- Accept any reasonable input format (phone numbers, dates, cards) and format it for the user instead of showing a format error.
- Preselect the most common or safest option. Never preselect paid extras or consent.
- Show recent searches and suggestions when a search field gets focus, and update results as the user types.
- Show the few most-used actions first and put the rest behind "More".
- Validate when a field loses focus, show clear error states, let Enter submit, and disable the submit button once the form is sent.
- Make tap and click targets large (at least 44px on touch). Extend small icons with a `::before` hit area.
- Keep a visible focus ring (`:focus-visible`) on everything interactive.
- State urgency and status in words or an icon as well as color ("Past due", not just a red date).
- Avoid the flash of the wrong theme on load. Set image aspect ratios so the layout doesn't jump.
- Use `scroll-margin-top` so anchor links don't land under a sticky header.
- React to every press within 0.1 seconds, even if the work takes longer (the button changes to "Saving" at once).
- Loading states: use skeletons shaped like the content for page loads, and a progress bar with time left for long waits. When a search or job has several steps, show the actual steps as they finish; never fake progress.
- Use optimistic UI for low-risk actions such as sending a message or liking: show the result immediately, then roll back with a clear error if it fails. Don't use it for payments or deletions.
- Pause toasts while hovered.
- Set a specific page title, meta description, favicon and Open Graph image. Never ship framework defaults such as "Create Next App".

## Do: Motion and animation
- Use ease-out for things that appear or disappear, and ease-in-out for things that move across the screen. Never use ease-in for either. Prefer custom easing curves over the browser defaults, e.g. `cubic-bezier(0.645, 0.045, 0.355, 1)` for movement.
- Keep it fast: all UI animation under 300ms, dropdowns 150 to 250ms, and exits about 20% shorter than entrances.
- Buttons scale to 0.97 when pressed. Popovers start at 0.95 and grow from the element that opened them (`transform-origin`), then close back into it.
- Stagger list rows by about 30ms, and small groups of buttons or icons by about 70ms.
- Move objects along curved paths (arcs), not straight lines.
- Animate `transform` and `opacity`, never `left`/`top`. Animate `height: auto` smoothly. Slides go in the direction of travel.
- Use motion as feedback: shake on an error, pulse to confirm success. Only animate feedback that helps.
- Icon swaps: crossfade with a little blur on the outgoing icon (`filter: blur(2px)` to `blur(4px)`). Let old and new states overlap, swap in place (`AnimatePresence mode="popLayout"` in Motion), and roll numbers instead of jumping to the new value.
- Drag: use springs that respond to drag speed, rubber-band past the edges, add scale and shadow to dragged items, and stretch moving toggle knobs about 12%.
- Polish: reveal with masks, use a shared `layoutId` (Framer Motion) for shared-element transitions, move a child when its parent is hovered (moving the hovered element itself makes it flicker), switch themes instantly (no color transition), and skip both the delay and the animation on the next tooltip once one is already open.
- Respect `prefers-reduced-motion`.

## Design laws to apply
Fitts's, Hick's, Miller's, Jakob's, Tesler's, Postel's and Parkinson's laws, and the Doherty threshold (respond within 400ms). Gestalt: proximity, similarity, common region, uniform connectedness, Prägnanz. Effects: Von Restorff, Zeigarnik, serial position, goal-gradient, peak-end, aesthetic-usability. Principles: progressive disclosure, recognition over recall, cognitive load, default effect, Occam's razor, Pareto principle.

## Don't: Motion
- Don't animate from `scale(0)`.
- Don't add bounce to everyday UI.
- Don't animate while something is being held or dragged; it should follow the finger directly.
- Don't animate keyboard-triggered actions or UI people use constantly.
- Don't use hover effects on touch screens (wrap them in `@media (hover: hover) and (pointer: fine)`).
- Don't ship shaky, jittery or choppy animations. Aim for 60fps and never drop below 24fps. If an element jumps by a pixel, add `will-change: transform` to that element only.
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
Check the UI against every list above and fix anything that breaks a rule. The optional list below is not part of this check.

## Optional: only when asked
Never add these by default. Suggest one only if the user wants something showier. If the user asks for one, it overrides the matching "Don't" rule (cursor effects, ASCII art, bounce) for that element only. Use one per page at most, keep text readable and buttons clickable, and provide a still version for touch screens and `prefers-reduced-motion`.

- Lens reveal: a round lens follows the cursor and shows a second image inside the first.
- Tear reveal: the cursor rips the top image open to show another one behind it.
- Heat map: dots or dotted lettering change color like a thermal camera around the cursor.
- ASCII reveal: a background of tiny text characters that only appears near the cursor.
- Following eyes: illustrated characters look at the cursor.
- Video ribbon: videos or images travel through the page along a curved 3D ribbon.
- Halftone particles: a shape made of dots that the cursor pushes aside and that spring back.
- Pixel animals: small pixel-art creatures drift behind the page content.
- Scene swap: a control changes the whole illustrated scene, such as the season, with matching colors and motion.
- Zoom into the screen: clicking a screen in the picture zooms through it into the next version of the page.
- Mid-air lift: an item flying along an arc (such as a product going to the cart) scales up to about 1.3 and gains a larger shadow at the peak.
