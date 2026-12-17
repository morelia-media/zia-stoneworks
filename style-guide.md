# Zia Stoneworks style guide

Reference for the logo and the buttons. Spell the company **Zia Stoneworks** everywhere (never "Stone Works" or "StoneWorks").

Last updated 2026-12-17. The code is the source of truth: button styles live in `assets/zia-buttons.css`, page colors in the `<style>` block at the top of `index.html`.

## Logo

**What it is:** shiny gold lettering and artwork on a flat deep green square: a saguaro cactus and a flat-topped mesa above "ZIA", then "STONEWORKS" in smaller letters, then a pointed banner underneath. The full logo also has gold corner ornaments (scrollwork and thin gold lines) in all four corners.

**Files** (all in `img/` unless noted)

| File | Size | Where it is used |
|---|---|---|
| `logo-header-240.jpg` | 240 x 170 | Header, top left. Whole logo, wide shape, corners removed |
| `zia-logo-1000.jpg` | 1000 x 710 | "About Zia Stoneworks" section photo. Corner ornaments cropped out |
| `logo-96.jpg` | 96 x 96 | Footer mark (48 px square). Older square crop |
| `../favicon.png`, `apple-touch-icon.png` | - | Browser tab and phone home-screen icon |
| `../share.jpg` | - | Preview image when the link is shared. Still to check by eye for the old name spelling |

The original full-size square logo (1200 x 1200, with ornaments) was replaced by `zia-logo-1000.jpg`; it is in git history if ever needed.

**Rules**
- Never recolor, stretch or redraw the logo. Only crop it.
- The page's rounded corners cut through the corner ornaments, so the web versions are cropped to remove the ornaments. Do not put the ornament version in a rounded frame.
- Header: show the whole logo at its own shape, 56 px tall on desktop and 44 px tall under 1024 px wide, with the words "Zia Stoneworks" beside it. "ZIA" reads clearly at that size; "STONEWORKS" is small, so the words beside it carry the name.
- The About photo frame matches the logo shape (`aspect-ratio: 1000 / 710`, class `split-photo--logo`) so the frame never crops into it.

## Colors

| Role | Value |
|---|---|
| Button green | `#024d24` |
| Page green (the Facebook band, brand sections) | `#05502a` |
| Gold border | `#e5b32a` (hover `#f9e27a`) |
| Gold lettering gradient | `#fff6c2` top, `#f9dd6b` middle, `#efc94f` bottom |
| Flat gold (when a gradient can't be used) | `#f3d77a` |
| Page background | `#f4f1ea` (cream) |
| Text | `#16231b` |
| Dark footer | `#16231b` |

**Fonts:** Newsreader (serif) for headings, buttons and the email link; Hanken Grotesk for body text.

**Readability rule:** gold lettering on the green must be light everywhere. Every gold stop must measure at least about 6 to 1 against `#024d24` (the light gradient above measures 6.3 to 9.2). A gradient with dark amber or bronze bands (`#b8800f`, `#7d5004`) measured as low as 1.4 to 1 and was hard to read, so do not bring those back.

## Buttons

**Main button** (class `btn btn--primary`): "Call for an estimate" in the header, the hero, the closing section, and the sticky bar on phones. Also the Facebook button.
- Face: solid `#024d24`, no gradient on the green.
- Border: 2 px solid `#e5b32a`. On hover the border lightens to `#f9e27a` and the button brightens a little.
- Lettering: Newsreader, bold (700), letter-spacing .02em, light gold gradient clipped to the text (see colors). Fallback color `#e9be3a`.
- Size: 23 px lettering on the main buttons; 20 px in the header bar; the Facebook button uses `clamp(20px, 1.8vw, 24px)` with 18 px by 36 px padding.
- No shadow and no text shadow.
- The arrow on the closing button is `#f3d77a`.

**Second button in a row** (class `btn--secondary` inside `.btn-row`): "See our projects". An outline button: transparent face, 2 px solid `#024d24` border, `#024d24` bold Newsreader lettering at 19 px, no underline. It is quieter so the main button stays the main action.

**Email link** (Facebook band): Newsreader bold, `clamp(24px, 2.4vw, 34px)`, same light gold gradient, no underline.

**Phone numbers in sentences** (`.tel-link`, and the one in the Areas intro): same color as the surrounding text, underlined, medium weight. Every phone link carries `data-track="call"` and a `data-track-where` label so Google Analytics counts it as a lead (labels: `nav`, `hero`, `hero-text`, `areas`, `close`, `close-text`, `footer`, `actionbar`).

**Do not**
- Put gold-on-gold or green-on-green buttons together: on the green band the gold border is what separates the button from the background.
- Add shadows or bright gradients to the green face.
- Add new button styles in the page; change `assets/zia-buttons.css` so all three pages (`index.html`, `privacy.html`, `credits.html`) stay in step.
