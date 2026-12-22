> **DRAFT – NOT IN EFFECT.** Will be published as WEB.md together with the next rules version.

# WEB BASICS

Basics the user always wants in web projects (websites and web apps). Read together with the global agent rules (AGENTS.md).

## How to apply
- **New web projects:** include everything below from the start.
- **Existing web projects:** include what is missing as one item in the adaptation plan, so the user approves it once per repo. Record the approval as a decision in HANDOFF.md. These basics change the product, so they are never applied without the user's go-ahead, also when a new point is added here in a minor rules version. Once approved, the normal steps apply: verify, publish and report.
- Keep the project's own look: adapt colours and sizes to the project's design, but do not drop any point below without the user's approval (record it as a decision).
- Verify on a phone-sized screen and with keyboard navigation when the environment allows it. Otherwise say in plain words that it has not been tried.
- A recurring web problem the user points out is proposed as a new point here (via the backlog in agent-rules), not as a project rule in each repo.

## 1. No blue tap highlight or focus ring after a tap or click
On mobile, tapping a button or link must not show a blue highlight, and the focus ring must only show for keyboard users (`:focus-visible`), not after a tap or click. Never remove the focus ring for keyboard users. If the project already has its own focus style, keep it and apply it with `:focus-visible`.
- Text fields are an exception: browsers always show the focus ring there, also after a tap, so the user sees where they are typing. Keep it, in the project's colours instead of the browser's blue.
- Without the tap highlight nothing shows that a tap registered, so buttons and links must have their own pressed state (`:active`), in the project's style.

```css
/* No blue tap highlight on mobile */
* { -webkit-tap-highlight-color: transparent; }

/* Focus ring only for keyboard users */
:focus:not(:focus-visible) { outline: none; }
:focus-visible { outline: 2px solid currentColor; outline-offset: 2px; }
```

## 2. Own arrow in dropdown menus
The browser's own arrow in `<select>` looks different on every device and sits too far to the right. Replace it with an SVG arrow placed a little in from the right edge, with room for the text. Change the arrow colour (`%23888` = #888) to match the project's text colour; with both light and dark themes, set one arrow per theme. Dropdowns built without `<select>` use the same SVG arrow; never text characters such as ▼ or ▾, which look different on every device.

```css
select:not([multiple]):not([size]) {
  appearance: none;
  -webkit-appearance: none;
  padding-right: 2.25rem;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='8' viewBox='0 0 12 8'%3E%3Cpath d='M1 1.5l5 5 5-5' fill='none' stroke='%23888' stroke-width='1.75' stroke-linecap='round' stroke-linejoin='round'/%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: right 0.75rem center;
  background-size: 0.75rem auto;
}
```

## 3. Shared look and theme
- The user's Claude artifacts and example pages (e.g. a glass-effect example page) are demos and design references, not the source of a theme. Never copy one into a repo as the project's look without asking.
- When the user asks for a shared look by name (e.g. "glastemat"):
  1. Shared themes are variants of the base design and live in the same design repo (point 9). If the theme exists there: use it, connected the way it is meant to be, and only in the project that asked for it.
  2. If it does not exist yet: say so, and ask whether the user wants a one-time copy. If yes: record in HANDOFF.md where the copy came from and when, so it can be replaced by the shared theme later.

## 4. Arrows, symbols and text at the right height
Text characters such as arrows and symbols (→ ← ↔ › » • × ✓) often sit too low or too high next to the text, because the font draws them at another height or the device takes them from a fallback font, which differs between Android, iPhone and computers. In interface text (buttons, labels, summaries, e.g. "byte: A → B") they must look centred on the text.
- Prefer an SVG icon, sized to the text and centred with `vertical-align`, in the text colour (`currentColor`), as for the dropdown arrow above.
- If a text character is kept: wrap it in a span and move it to the middle of the text with a small vertical nudge. The right amount depends on the font, so check it visually in the fonts actually used.
- A symbol that carries meaning (e.g. the arrow in "A → B") also gets a text alternative for screen readers; a purely decorative one gets `aria-hidden="true"`.
- Check on a phone-sized screen, preferably on both Android and iPhone, since the fallback fonts differ.
- Text in small badges and buttons (e.g. a line number in a coloured pill) often sits a little too high or low. Centre it with flexbox and equal padding above and below; where the browser supports it, `text-box: trim-both cap alphabetic` trims the font's extra space so the text sits exactly in the middle.

```css
/* SVG icon inline with text, centred on the text */
.icon-inline { width: 1em; height: 1em; vertical-align: -0.125em; }

/* Text symbol nudged to the middle of the text; adjust per font */
.sym { position: relative; top: -0.08em; }

/* Text centred in badges and buttons */
.badge { display: inline-flex; align-items: center; justify-content: center; text-box: trim-both cap alphabetic; }
```

## 5. Numbers and words
- **Numbers that do not jump:** times, counters, prices and table columns use digits of equal width, so the text does not shift when the numbers change.
- **Number and unit together:** a non-breaking space (`&nbsp;`, or `\u00A0` in generated text) between a number and its unit or label (e.g. "37 h", "3 min", "10 kr"), so they never end up on separate lines.
- **Long words:** Swedish compound words overflow on narrow screens. Set the page language (`<html lang="sv">`, or the project language) and allow hyphenation in body text and narrow components; let long strings such as addresses and links wrap.

```css
.time, .price, .counter, td { font-variant-numeric: tabular-nums; }
p, li, .card { hyphens: auto; -webkit-hyphens: auto; }
body { overflow-wrap: break-word; }
```

## 6. Mobile basics
- **No zoom when tapping a text field:** iPhone zooms in when a field's text is smaller than 16 px and does not zoom back. Give `input`, `select` and `textarea` at least 16 px text. Never block zooming in the viewport tag (`maximum-scale=1`, `user-scalable=no`) to hide the problem.
- **Full height without the address bar:** use `100dvh` instead of `100vh` for full-screen heights, with `100vh` first as a fallback, so the bottom edge is not hidden behind the browser's bars.
- **Notches and the home bar (only when the page fills the whole screen,** e.g. with `viewport-fit=cover` or when it can be added to the home screen as an app): keep content clear with `env(safe-area-inset-*)` padding.
- **Hover only with a mouse:** hover effects go inside `@media (hover: hover)`, so a button does not stay in its hover state after a tap on a touch screen.
- **The right keyboard and autofill:** fields use the right type or `inputmode` (e-mail, phone, URL, digits; codes and PINs use `inputmode="numeric"`, not `type="number"`), an `autocomplete` value where it fits (name, e-mail, address, one-time code), and `enterkeyhint` where the Enter key does something specific (search, send).
- **Browser bar and dark mode:** `<meta name="theme-color">` in the project's own main colour, one per theme if there are light and dark themes. Projects with a dark theme also set `color-scheme`, so scrollbars and form fields follow the theme.
- **Long press on buttons (buttons and similar controls only, never text or links):** a long press must not select text or open the system menu.

```css
input, select, textarea { font-size: max(16px, 1em); }
.screen { min-height: 100vh; min-height: 100dvh; }
.app-bar { padding-bottom: env(safe-area-inset-bottom); }
@media (hover: hover) { .button:hover { /* hover style */ } }
:root { color-scheme: light dark; } /* only the themes the project has */
button, [role="button"] { -webkit-user-select: none; user-select: none; -webkit-touch-callout: none; }
```

## 7. Accessibility basics
- **Tap targets:** buttons, links and controls can be tapped on an area of at least about 44 × 44 px. Enlarge the area with padding or an invisible larger hit area, without changing the look.
- **Reduced motion (only when the project has animations):** users who have turned off animations on their device get none, or only short fades, on the page as well, including smooth scrolling.

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation-duration: 0.01ms !important; animation-iteration-count: 1 !important; transition-duration: 0.01ms !important; scroll-behavior: auto !important; }
}
```

## 8. Professional UI and UX
The user wants every web interface to be of top professional quality. The style may vary between projects; the quality may not.
- **Design direction:** follow the project's existing design. A project with its own design (point 9) and no established look yet, or a new major view without one, gets a proposed direction (look, colours, typefaces, tone) with a recommendation, and the user chooses; record the choice as a decision.
- **Personality:** every project should have its own character: illustration, colour, typography, tone of voice, motion and small surprises that belong to it. The quality bar below is about craft, not restraint; a result that meets it but could be any site has missed. Text follows the rule on filler and personality in the agent rules.
- **Existing projects:** this point applies to everything the agent builds or changes. Existing views are not redesigned without the user's go-ahead; clear shortcomings found go into the backlog as proposals.

**Quality bar**
- **Clear hierarchy:** each view has one obvious main action, visually strongest; secondary actions are quieter. The most important information comes first.
- **Spacing and alignment:** one spacing scale (e.g. steps of 4 or 8 px) used consistently, generous white space, edges that line up.
- **Typography:** at most two typefaces, a small set of text sizes, body text at least 16 px on mobile, line length about 45–75 characters, line height about 1.4–1.6.
- **Colour:** a limited palette where each colour has a role. Text contrast at least WCAG AA (4.5:1, 3:1 for large text and interface parts). Never colour alone to carry meaning.
- **Consistency:** the same kind of element looks and behaves the same everywhere: reuse components, one icon set (SVG), the same corner radii and shadows.
- **Every state designed:** pressed, focused and disabled; loading, empty, error and success. No blank screens and no unstyled browser defaults left by mistake.
- **Feedback:** every action gives a visible response at once. Destructive actions can be undone, or ask first when undo is not possible.
- **Forms:** visible labels (not only placeholders), errors next to the field in plain words that say how to fix it, and entered data kept when something fails.
- **Text:** short, plain and consistent wording in the project language; buttons say what happens ("Spara", not "OK").
- **Responsive:** works from 320 px wide phones to large screens, mobile first, never sideways scrolling by mistake.
- **Fast and stable:** quick first view, optimised images, and space reserved for images and dynamic content so nothing jumps.
- **Motion that feels modern:** use animation wherever it helps the user understand what happens, so the interface feels alive and current: panels, menus and dialogs that open and close, moving between views (the View Transitions API where supported), items added to or removed from lists, content that loads (skeletons instead of jumps), and a small response when a button is pressed. Keep it short (about 150–300 ms), with easing (ease-out when something appears, ease-in when it leaves), animate only `transform` and `opacity` so it stays smooth on phones, and never make the user wait for decoration. Reduced motion (point 7) always applies.

**Before reporting:** look at the result as screenshots at phone and computer width (and in the dark theme if there is one), go through the quality bar above, and fix what falls short. Say in the report in plain words what was checked and what has not been tried on a real device.

## 9. Base design or own design
- **One choice per project:** a new web project, or an existing one without an established design, chooses once between the shared base design and its own design. Ask the user, and record the choice as a decision. Projects that already have a design keep it and are not asked.
- **Base design:** the user's shared, modern base design for projects that do not need a look of their own. It is linked at a fixed version from its shared address under trythis.one, with the version in the path (e.g. /v1/); a published version never changes, so it can be cached for a long time (the repo and address are listed in trythis-infra). Do not change it; build the project's own character on top of it (illustration, imagery, tone, motion, its own accent where the base design allows one), using its colours, sizes and components. It is a calm foundation, not a ceiling. Changes the base design needs are proposed to the trythis-design session, not patched in the project. Moving to a newer version is a backlog item like any other.
- **Own design:** follows point 8.
- **In both cases:** build with Chrome's Modern Web Guidance (https://developer.chrome.com/docs/modern-web-guidance) for how things are built, through the agent's skill or plugin for it when the environment has one, otherwise by reading the guides. It covers technique, not look, so it never changes the design. Target what works in all common browsers (Baseline "widely available") unless the project has decided otherwise, and give newer features a fallback. All points above apply; the base design already includes them.
- **Until the base design exists:** say so, and let the user choose between their own design and waiting.

## 10. Optical centre
Something placed in the exact middle looks too low, and an asymmetric shape looks off-centre. Where an element is meant to look centred, place it at the optical centre, not the mathematical one.
- **Vertically:** a block centred on a page or in a box (a start screen, an empty state, a dialog, a loading view, a lone illustration) sits a little above the middle, about 5–10 % of the free height.
- **By visual weight:** shapes whose weight lies on one side are nudged toward balance, e.g. a play triangle slightly to the right inside its circle, an arrow or chevron slightly toward its point, an icon with a heavy side slightly away from it.
- **Where it applies:** only to elements meant to look centred. Text flow, lists, grids and edges that line up with other content keep their normal alignment.
- The right amount depends on the shape and size, so check it visually, as in point 4.

```css
/* Content centred a little above the middle of the screen */
.center-stage { display: grid; place-items: center; min-height: 100dvh; padding-bottom: 8dvh; }

/* Play triangle nudged toward its visual centre */
.play svg { translate: 6% 0; }
```
