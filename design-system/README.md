# WashApp design system

Built from the five branded screens (C1 My Orders, W2 Order status, S1 Dashboard, S6 New order summary, S7 Order created) and the WashApp brand (cyan #0EADD2, navy #033954, mist #E9EBEC, ice #E7F7FC, DM Sans).

Files in this folder:
- `tokens.css`: every token as a CSS custom property, plus `.text-*` type classes
- `tokens.json`: the same tokens as flat, resolved JSON for code
- `components.css`: `.wa-btn`, `.wa-fab`, `.wa-icon-btn`, `.wa-link`, `.wa-chip`, `.wa-filter`, `.wa-card` and the motion classes (`.wa-enter`, `.wa-screen-enter`, `.wa-sheet-enter`, `.wa-pop`, `.wa-progress`, `.wa-skeleton`), built only from token variables

Values marked **corrected** replace a color from the screens that failed WCAG AA. Values marked **proposed** were not in the screens.

## 1. Color tokens and 2. Surfaces and text

### Palette

| Token | Hex | Status | Usage |
|---|---|---|---|
| `cyan-50` | `#E7F7FC` | As used | Ice. Tinted surfaces: icon tiles, ETC card (S6), active tab pill, in-progress chips. |
| `cyan-100` | `#D3EFF8` | As used | Ice deep. Avatar fills, photo placeholder waves. |
| `cyan-400` | `#3CC0DE` | *Proposed* | Pressed state of cyan fills (FAB, brand card). Navy on it is 5.70:1. |
| `cyan-500` | `#0EADD2` | As used | Brand cyan. Fills only: hero card, FAB, Ready chip, current step. Never text or thin icons on white (2.65:1). |
| `cyan-600` | `#0A86A3` | As used | Source 'cyan-d'. Icons 20px+ on white only (4.24:1). Fails as text; use cyan-700. |
| `cyan-700` | `#097A94` | **Corrected** | Link and small cyan text on white, ice and background (4.97 / 4.52 / 4.71:1). Replaces cyan-600 for text. |
| `navy-100` | `#A9CFDD` | As used | Secondary text on navy (7.37:1). |
| `navy-700` | `#0B4A6B` | As used | Defined in the screens' stylesheet, not painted. Reserved for raised surfaces on navy. |
| `navy-900` | `#033954` | As used | Brand navy. Primary text, primary buttons, inverse surfaces. |
| `navy-950` | `#022A3F` | *Proposed* | Pressed state of navy buttons (white on it 14.94:1). |
| `neutral-0` | `#FFFFFF` | As used | White. Cards, sheets, app background on white screens. |
| `neutral-25` | `#F3FAFD` | As used | Page background (W2, S1). |
| `neutral-100` | `#E9EBEC` | As used | Mist. Segmented track, Received/Completed chips, back button. |
| `neutral-200` | `#DCE6EA` | As used | Hairline. Card borders and dividers (decorative only, 1.27:1). |
| `neutral-400` | `#8AA0AC` | As used | Disabled text and icons only (2.73:1, exempt when disabled). |
| `neutral-500` | `#778A94` | **Corrected** | Control outlines and inactive icons: 3.59:1 on white, 3.27:1 on background, 3.40:1 on ice. |
| `neutral-600` | `#556D7C` | **Corrected** | Secondary text: 5.43 white, 5.15 background, 4.94 ice, 4.54 mist. Was #5A7484. |
| `logo-on-dark` | `#E3F4FA` | As used | Logo mark and wordmark on navy only. |

### Semantic

| Token | Value | Status | Usage |
|---|---|---|---|
| `success-50` | `#E3F5EC` | *Proposed* | Success background (Paid chip). |
| `success-600` | `#1B7A4C` | *Proposed* | Success text and icons: 5.34 white, 4.71 on success-50. |
| `warning-50` | `#FFF1D6` | *Proposed* | Warning background (Overdue, Unclaimed 30+ days). |
| `warning-600` | `#8A5300` | *Proposed* | Warning text and icons: 6.33 white, 5.67 on warning-50. |
| `error-50` | `#FDECEA` | *Proposed* | Error background (failed SMS, Cancelled). |
| `error-600` | `#B42318` | *Proposed* | Error text and icons: 6.57 white, 5.75 on error-50. |
| `info-50` | `#E7F7FC` (→ `cyan-50`) | *Proposed* | Info background. |
| `info-600` | `#097A94` (→ `cyan-700`) | *Proposed* | Info text and icons. |

### Roles: brand, surfaces, text

| Token | Maps to | Hex | Status | Usage |
|---|---|---|---|---|
| `color-primary` | `cyan-500` | `#0EADD2` | As used | Brand primary. Identity fills; text on it is text-on-brand. |
| `color-secondary` | `navy-900` | `#033954` | As used | Brand secondary. Fills primary buttons and inverse surfaces. |
| `color-accent` | `cyan-50` | `#E7F7FC` | As used | Accent tint for icon tiles, active tab pill and highlights. |
| `surface-background` | `neutral-25` | `#F3FAFD` | As used | Behind scrolling content (W2, S1). |
| `surface-default` | `neutral-0` | `#FFFFFF` | As used | Cards, sheets, white screens (C1, S6). |
| `surface-raised` | `neutral-0` | `#FFFFFF` | As used | Cards lifted with an elevation token instead of a border. |
| `surface-sunken` | `neutral-100` | `#E9EBEC` | As used | Segmented-control track, neutral chips. |
| `surface-tint` | `cyan-50` | `#E7F7FC` | As used | ETC card, icon tiles, SMS confirmation box. |
| `surface-brand` | `cyan-500` | `#0EADD2` | As used | Hero order card (C1), Order created (S7), Ready stat. |
| `surface-inverse` | `navy-900` | `#033954` | As used | Shop header (S1), web header (W2), Book a pickup banner. |
| `surface-brand-subtle` | – | `rgba(255,255,255,0.35)` | As used | Strip inside a brand card (Amount due row in C1). Navy text on it is 6.44:1. |
| `surface-overlay` | – | `rgba(3,57,84,0.48)` | *Proposed* | Scrim behind sheets and dialogs. |
| `border-subtle` | `neutral-200` | `#DCE6EA` | As used | Card borders and dividers. Not for control edges. |
| `border-strong` | `neutral-500` | `#778A94` | **Corrected** | Outline buttons, radios, inputs (3:1 on every light surface). |
| `text-primary` | `navy-900` | `#033954` | As used | Headings and body on default, background, tint, sunken and brand surfaces. |
| `text-secondary` | `neutral-600` | `#556D7C` | **Corrected** | Supporting lines on default, background, tint and sunken surfaces. |
| `text-disabled` | `neutral-400` | `#8AA0AC` | As used | Disabled controls only. |
| `text-inverse` | `neutral-0` | `#FFFFFF` | As used | Text on surface-inverse. |
| `text-inverse-secondary` | `navy-100` | `#A9CFDD` | As used | Supporting text on surface-inverse. |
| `text-link` | `cyan-700` | `#097A94` | **Corrected** | Links and small cyan labels (See prices, Override, Track: link). |
| `text-on-brand` | `navy-900` | `#033954` | As used | All text and icons on surface-brand (4.62:1). Never white. |
| `icon-subtle` | `neutral-500` | `#778A94` | **Corrected** | Inactive tab icons, upcoming timeline steps. |
| `focus-ring` | `navy-900` | `#033954` | *Proposed* | 2px focus outline on light surfaces and on cyan. |
| `focus-ring-inverse` | `cyan-500` | `#0EADD2` | *Proposed* | 2px focus outline on surface-inverse (4.62:1). |

## 3. Contrast (WCAG AA)

Every text/surface pairing painted in the five screens (C1, W2, S1, S6, S7), measured with the WCAG 2 formula. Thresholds: 4.5:1 for body text, 3:1 for large text (24px+, or 19px+ bold) and for icons, control edges and other marks that carry meaning. Colors drawn with opacity are measured as the blended color you actually see.

| # | Foreground | Background | Where it appears | Text size | Ratio | Needs | Result |
|---|---|---|---|---|---|---|---|
| 1 | `navy-900` #033954 | `neutral-0` #FFFFFF | Headings, body, list titles (all screens) | 11–36px | 12.23 | 4.5 | Pass |
| 2 | `navy-900` | `neutral-25` #F3FAFD | W2 page, S1 queue | 13–30px | 11.59 | 4.5 | Pass |
| 3 | `navy-900` | `cyan-50` #E7F7FC | S6 ETC value, icon tiles | 15–20px | 11.13 | 4.5 | Pass |
| 4 | `navy-900` | `cyan-100` #D3EFF8 | Avatars (S1, S6) | 15px bold | 10.17 | 4.5 | Pass |
| 5 | `navy-900` | `neutral-100` #E9EBEC | Received chip, back button icon | 12px bold | 10.23 | 4.5 | Pass |
| 6 | `navy-900` | `cyan-500` #0EADD2 | C1 hero card, Ready chip/tile, S7 title, FAB icon | 12–30px | 4.62 | 4.5 | Pass (narrowly) |
| 7 | `navy-900` | white 35% on cyan (#62CAE2) | C1 Amount due strip | 12–18px | 6.44 | 4.5 | Pass |
| 8 | `navy-900` at 85% on cyan | `cyan-500` | C1 "7 kg · Wash-Dry-Fold + Iron · Delivery" | 13px | 3.63 | 4.5 | **Fail** |
| 9 | `navy-900` at 75% on strip | #62CAE2 | C1 "· Unpaid" | 12px bold | 3.84 | 4.5 | **Fail** |
| 10 | `navy-900` at 65% on cyan | `cyan-500` | C1 tracker labels "Folding", "Delivery" | 11.5px bold | 2.58 | 4.5 | **Fail** |
| 11 | `navy-900` icon in 65% circle | `cyan-500` | C1 upcoming tracker icons | icon | 3.40 | 3.0 | Pass |
| 12 | `neutral-0` | `navy-900` | Primary buttons, Out for delivery chip, S1 header | 13–28px | 12.23 | 4.5 | Pass |
| 13 | `navy-100` #A9CFDD | `navy-900` | S1 date and subtitle, pickup banner subline | 12–13px | 7.37 | 4.5 | Pass |
| 14 | `navy-100` | white 10% on navy (#1C4D65) | S1 search placeholder | 14px | 5.51 | 4.5 | Pass |
| 15 | `logo-on-dark` #E3F4FA | `navy-900` | W2 header wordmark | 19px bold | 10.82 | 3.0 | Pass |
| 16 | `cyan-500` | `navy-900` | S1 header logo mark, S7 check icon | icon | 4.62 | 3.0 | Pass |
| 17 | #5A7484 (old secondary) | `neutral-0` | Secondary lines (all screens) | 12–14px | 4.92 | 4.5 | Pass |
| 18 | #5A7484 | `neutral-25` | W2 "Order WA-1129-0042 · Ana R.", "Updated 10:05 AM" | 12–13px | 4.67 | 4.5 | Pass |
| 19 | #5A7484 | `cyan-50` | S6 "Ready by", "9:12 AM + 8 hrs"; S7 "9:13 AM" | 12–12.5px | 4.48 | 4.5 | **Fail** |
| 20 | #5A7484 | `neutral-100` | S6 segmented "Pay now", C1 Completed chip | 12–14px bold | 4.12 | 4.5 | **Fail** |
| 21 | `cyan-600` #0A86A3 | `neutral-0` | "See prices", "View all", "See all", S7 SMS link, S1 Washing chip | 12–13px bold | 4.24 | 4.5 | **Fail** |
| 22 | `cyan-600` | `cyan-50` | Washing chip (W2, S1 queue), S6 "Override" | 12–13px bold | 3.86 | 4.5 | **Fail** |
| 23 | `cyan-600` icon | `cyan-50` | Icon tiles, active tab icon, copy button | icon | 3.86 | 3.0 | Pass |
| 24 | `neutral-400` #8AA0AC | `neutral-0` | Inactive tab labels, price detail ("7 kg × ₱30"), W2 upcoming timeline labels | 11–15px | 2.73 | 4.5 | **Fail** |
| 25 | `neutral-400` icon | `neutral-0` | Inactive tab icons | icon | 2.73 | 3.0 | **Fail** |
| 26 | `neutral-400` icon | `neutral-100` | W2 upcoming timeline step icons | icon | 2.28 | 3.0 | **Fail** |
| 27 | `cyan-500` dot | `cyan-50` | C1 unread notification dot | mark | 2.41 | 3.0 | **Fail** |
| 28 | `neutral-200` #DCE6EA edge | `neutral-0` | S7 Resend SMS / Print stub outline, S6 payment option and radio ring | control edge | 1.27 | 3.0 | **Fail** |
| 29 | `cyan-500` wordmark | `neutral-0` | C1 "WashApp" wordmark | 22px heavy | 2.65 | n/a | Exempt (logotype) |
| 30 | `cyan-500` FAB fill | `neutral-0` | S1 New Order button | control | 2.65 | 3.0 | Pass by icon: the navy + (4.62) identifies it |
| 31 | `neutral-200` borders | `neutral-0` | Card borders | decorative | 1.27 | n/a | Not required: cards are identified by content |
| 32 | #3E5663 | #E4E8EA | W2 mock browser address bar | 14px | 6.27 | 4.5 | Pass (mock browser chrome, not app UI) |

### Corrections

| Fails | Token | Was | Now | What changed | New ratios |
|---|---|---|---|---|---|
| 19, 20 | `text-secondary` → `neutral-600` | #5A7484 | **#556D7C** | About 6% darker, same hue | 5.43 white · 5.15 background · 4.94 ice · 4.54 mist |
| 21, 22 | `text-link` → `cyan-700` (new) | `cyan-600` #0A86A3 | **#097A94** | New darker step for text. `cyan-600` stays for icons. | 4.97 white · 4.71 background · 4.52 ice |
| 24 | `text-secondary` replaces `neutral-400` for live text | #8AA0AC | **#556D7C** | `neutral-400` becomes `text-disabled` only | 5.43 white |
| 25, 26 | `icon-subtle` → `neutral-500` (new) | #8AA0AC | **#778A94** | New step for inactive icons. On mist, use `neutral-600` for icons (4.54). | 3.59 white · 3.27 background · 3.40 ice |
| 27 | Notification dot → `cyan-700` | `cyan-500` | **#097A94** | Darker dot, same position and ring | 4.52 on ice |
| 28 | `border-strong` → `neutral-500` (new) | `neutral-200` | **#778A94** | Control outlines get their own token. `border-subtle` stays for cards. | 3.59 white · 3.40 ice |
| 8, 9, 10 | `text-on-brand` at full opacity | navy at 65–85% | **#033954, 100%** | Remove opacity from text. Fade only the step circle (`opacity-step-upcoming`). | 4.62 on cyan · 6.44 on strip |

Pair 6 (navy on cyan, 4.62:1) passes but has almost no margin. Keep text on cyan at 12px bold or larger, and never lighten either color.


## 4. Typography

| Style | Size / line | Weight | Letter spacing | Sample | Where it appears |
|---|---|---|---|---|---|
| `display-lg` | 36px / 40px | 800 | -0.01em | WA-1129-0042 | Tracking code (S7). |
| `display-md` | 30px / 33px | 800 | -0.02em | 5:00 PM today | Hero ETC (C1), page headline and amount due (W2), stat numbers (S1). |
| `heading-xl` | 28px / 32px | 800 | -0.015em | Good morning, Maricel | Greetings (C1, S1), Order created! (S7). |
| `heading-lg` | 22px / 28px | 800 | -0.01em | Today, 5:00 PM | ETC values (W2, S6), totals (S6), card amounts. |
| `heading-md` | 17px / 22px | 700 | 0 | Today's queue | Section headings, app bar titles, banner titles. |
| `body-lg` | 16px / 20px | 700 | 0 | Confirm order | Primary button labels. |
| `body-md` | 15px / 21px | 400 | 0 | Wash-Dry-Fold · 7 kg × ₱30 | Body, price rows, list titles (700). |
| `button-sm` | 14px / 18px | 700 | 0 | Resend SMS | Small buttons, segmented control, SMS preview text (400). |
| `body-sm` | 13px / 18px | 400 | 0 | Delivery 5–7 PM · Mabini St. | Secondary lines, captions, text links (700). |
| `label-md` | 12px / 16px | 700 | 0 | Washing | Status chips, field labels, small metadata (600). |
| `label-sm` | 11px / 14px | 700 | 0 | Received | Tab bar labels, tracker and wizard step labels. |
| `overline` | 12px / 16px | 700 | 0.08em | TRACKING CODE | Uppercase eyebrow above a key value (S7). |

## 5. Spacing

| Token | Value | Usage |
|---|---|---|
| `space-4` | `4px` | Icon-to-text in tight labels, chip text offset. |
| `space-6` | `6px` | Chip dot gap, label stacks, tab icon-to-label. |
| `space-8` | `8px` | Inline icon gap, logo-to-wordmark. |
| `space-10` | `10px` | Grid gaps: stat tiles, service tiles, button pairs. |
| `space-12` | `12px` | Stack gap between cards. |
| `space-14` | `14px` | Gap inside list rows (avatar to text). |
| `space-16` | `16px` | Card padding. |
| `space-20` | `20px` | Screen margin, roomy card padding. |
| `space-24` | `24px` | Section gap, button horizontal padding. |
| `space-32` | `32px` | Large separations (bottom of scroll content). |
| `layout-screen-margin` | `20px` | Left and right margin on every app and web screen. |
| `layout-card-padding` | `16px` | Default card padding. |
| `layout-card-padding-lg` | `20px` | Hero and success cards (C1 hero, S7). |
| `layout-section-gap` | `24px` | Space above a section heading. |
| `layout-stack-gap` | `12px` | Between stacked cards. |
| `layout-grid-gap` | `10px` | Between tiles in a grid. |

### Sizes

| Token | Value | Usage |
|---|---|---|
| `size-control-lg` | `56px` | Primary buttons, payment options. |
| `size-control-md` | `44px` | Small buttons, segmented items, icon buttons, avatars. |
| `size-go-circle` | `36px` | Arrow circle inside a primary button. |
| `size-fab` | `58px` | New Order button in the shop tab bar. |
| `size-step` | `46px` | Tracker step circle (C1). Wizard steps use 42px. |
| `size-icon` | `20px` | Default icon. Tab icons are 24px. |

## 6. Radius

| Token | Value | Usage |
|---|---|---|
| `radius-sm` | `12px` | Segmented items, copy button, small icon buttons. |
| `radius-md` | `16px` | Icon tiles, payment options, segmented track, inputs. |
| `radius-lg` | `18px` | Tiles inside cards: stat tiles, photos, SMS box, amount strip. |
| `radius-xl` | `22px` | Cards, tint cards, banners. |
| `radius-2xl` | `26px` | Hero brand card (C1). |
| `radius-pill` | `999px` | Buttons, chips, search field, avatars, tab pill. |

## 7. Elevation

| Token | Value | Usage |
|---|---|---|
| `elevation-1` | `0 10px 24px -14px rgba(3,57,84,0.35)` | Raised card on a tinted ground (W2 ETC card). |
| `elevation-2` | `0 16px 32px -18px rgba(3,57,84,0.45)` | Card overlapping a navy header (S1 stats). |
| `elevation-3` | `0 20px 40px -20px rgba(3,57,84,0.55)` | Focal card on a brand surface (S7 code card). |
| `elevation-fab` | `0 10px 20px -6px rgba(14,173,210,0.7)` | Cyan glow under the New Order FAB only. |
| `halo-current` | `0 0 0 6px #E7F7FC` | Ring around the current timeline step. |
| `focus-shadow` | `0 0 0 2px #FFFFFF, 0 0 0 4px #033954` | Focus for elements that cannot take an outline (proposed). |

### Opacity

| Token | Value | Usage |
|---|---|---|
| `opacity-watermark-brand` | `0.13` | White logo watermark on surface-brand. |
| `opacity-watermark-inverse` | `0.05` | White logo watermark on surface-inverse. |
| `opacity-step-upcoming` | `0.65` | Upcoming tracker circles only. Never on text. |

## Motion

Motion tokens and recipes: quick, soft and calm. Presses answer in 90ms, things arrive with a long gentle landing, things leave faster than they came, and only small wins get a bounce. All motion is **proposed**, because the screens are static.

### Tokens

| Token | Value | Use |
|---|---|---|
| `duration-instant` | 90ms | Press down: background swap and press scale |
| `duration-fast` | 150ms | Filter select, focus ring, icon swap, small exits |
| `duration-base` | 240ms | Chip status change, card state, toasts, press release |
| `duration-slow` | 360ms | Wizard screen push, bottom sheet in, new current step |
| `duration-slower` | 560ms | Tracker progress fill, the Order created check |
| `ease-standard` | `cubic-bezier(0.2, 0, 0, 1)` | Default for on-screen change |
| `ease-enter` | `cubic-bezier(0.05, 0.7, 0.1, 1)` | Arrivals: fast start, long soft landing |
| `ease-exit` | `cubic-bezier(0.3, 0, 0.8, 0.15)` | Departures: eases out of the way |
| `ease-overshoot` | `cubic-bezier(0.34, 1.36, 0.64, 1)` | Small celebrations only |
| `motion-distance-sm` / `-md` | 8px / 24px | Fade-up travel / screen slide travel |
| `motion-scale-press` | 0.97 | Pressed buttons, FAB, interactive cards |
| `motion-stagger` | 40ms | Between list items, at most 6 items |

These tokens are in `tokens.css` and `tokens.json`. They are also repeated at the top of `components.css`, so the component styles work on their own.

### Recipes in the app

| Moment | Screens | Recipe | Class |
|---|---|---|---|
| Press any button or card | all | Scale to 0.97 and swap fill in `duration-instant`, settle back in `duration-base` with `ease-overshoot` | built into `.wa-btn`, `.wa-fab`, `.wa-card--interactive` |
| Arrow circle nudge | S6, S7, C1 | Moves 3px right on hover or focus, `duration-base` | built into `.wa-btn__go` |
| Wizard next / back | S3–S6 | New step slides 24px from the side and fades in, `duration-slow` `ease-enter`; old step fades out in `duration-fast` `ease-exit` | `.wa-screen-enter`, `--back`, `.wa-screen-exit` |
| Order status changes | C1, W2, S1 | Chip colors crossfade in `duration-base` | built into `.wa-chip` |
| Tracker advances | C1, W2 | Line fills over `duration-slower`, then the new current step's halo pops in `duration-slow` `ease-overshoot` | `.wa-progress` (`--progress: 0..1`), `.wa-step--current` |
| Order created | S7 | Check pops from 0.6 scale (`duration-slower`, overshoot), then the code card, SMS card and buttons fade up with a 40ms stagger | `.wa-pop`, `.wa-enter` with `--i` |
| Lists load | S1, C1 | Rows fade up 8px with a 40ms stagger; only the first 6 animate | `.wa-enter` with `--i: 0..5` |
| Bottom sheet | Payment, filters | Slides up in `duration-slow` `ease-enter`, leaves in `duration-base` `ease-exit` | `.wa-sheet-enter`, `.wa-sheet-exit` |
| Loading | W2, C1 | Skeleton shimmer, 1.4s linear loop | `.wa-skeleton` |

### Rules

- Animate only `transform`, `opacity` and colors. Never animate height, width or top, which make lists jump on low-end Android phones.
- Exits are one duration step shorter than entrances.
- Use `ease-overshoot` only for success moments (FAB, check, new current step), never for screens or sheets.
- Nothing runs over 560ms except the loading shimmer.
- Under `prefers-reduced-motion: reduce`, travel, scale, bounce and loops are turned off; opacity fades stay at `duration-fast`, so changes are never abrupt.

## 8. Components

### Button

Pill-shaped buttons for every tappable action: one navy primary per screen, outline secondaries, the cyan New Order FAB, icon buttons and text links.

#### Variants as they appear

| Variant | Class | Where | Anatomy |
|---|---|---|---|
| Primary | `wa-btn wa-btn--primary` (+ `wa-btn--split` with `wa-btn__go`) | Confirm order (S6), Open order (S7), Pay with GCash (W2) | `size-control-lg` (56px), `radius-pill`, `body-lg`, navy fill, white label, optional leading icon, optional 36px cyan arrow circle on the right |
| Primary small | `wa-btn wa-btn--primary wa-btn--sm` | Track (C1 hero) | `size-control-md` (44px), `button-sm`, 32px arrow circle |
| Secondary | `wa-btn wa-btn--secondary wa-btn--sm` | Resend SMS, Print stub (S7) | 44px, white fill, navy label, 1.6px inset `border-strong` |
| Ghost on brand | `wa-btn wa-btn--ghost-brand wa-btn--sm` | + Start another order (S7, proposed styling) | 44px, no fill, `text-on-brand` |
| FAB | `wa-fab` | New Order in the shop tab bar (S1) | `size-fab` (58px) cyan disc, navy plus, 4px white ring, `elevation-fab` |
| Icon (tint) | `wa-icon-btn` | Bell (C1), copy (S7) | 44px, `radius-md`, `surface-tint`, `cyan-600` icon |
| Icon (neutral) | `wa-icon-btn wa-icon-btn--neutral` | Back (S6) | 44px circle, `surface-sunken`, navy icon |
| Link | `wa-link` | See prices, View all, Override | `body-sm` bold in `text-link` |

#### States

The screens show the default state only. Every other state below is **proposed** and uses existing tokens.

| Variant | Default | Pressed (proposed) | Focused (proposed) | Disabled (proposed) |
|---|---|---|---|---|
| Primary | `navy-900` fill, `text-inverse` | `navy-950` fill | 2px `focus-ring` outline, 2px offset (`focus-ring-inverse` on navy) | `surface-sunken` fill, `text-disabled`, arrow circle `border-subtle` |
| Secondary | white, `border-strong` edge | `surface-sunken` fill | same outline | `text-disabled`, `border-subtle` edge |
| Ghost on brand | transparent, `text-on-brand` | `surface-brand-subtle` fill | `focus-ring` (navy on cyan 4.62:1) | Do not disable; hide instead |
| FAB | `cyan-500`, navy plus | `cyan-400` | `focus-ring` outside the white ring | Not used |
| Icon | tint or sunken fill | `cyan-100` / `border-subtle` fill | same outline | `text-disabled` icon |
| Link | `text-link` | underline | outline with `radius-sm` | `text-disabled` |

#### Usage

- The consumer provides the label, an optional leading icon (`svg` drawn in `currentColor`), and the handler. Use a real `<button>`. A link that navigates is an `<a>` with the same classes.
- Use one primary per screen. When it ends a task, pin it to the bottom bar with the total beside it (S6).
- The arrow circle means "go to the next screen". Leave it off buttons that act in place (Resend SMS).
- Keep labels to a verb plus an object, in sentence case, and never in uppercase.


### Chip

Status chips: one fixed color per order status, always with a dot and a word, so staff can scan by color and everyone can read the word.

#### Status map

| Status | Class | Background | Text | Ratio | Seen in |
|---|---|---|---|---|---|
| Scheduled pickup | `wa-chip--scheduled` | `surface-default` + `border-subtle` ring | `text-primary` | 12.23 | C1 |
| Received | `wa-chip--received` | `surface-sunken` | `text-primary` | 10.23 | S1, W2 (as Unpaid) |
| Washing, Drying, Folding/Ironing | `wa-chip--in-progress` | `surface-tint` | `cyan-700` (corrected from `cyan-600`) | 4.52 | C1, W2, S1 |
| Ready for Pickup | `wa-chip--ready` | `surface-brand` | `text-on-brand` | 4.62 | S1 |
| Out for Delivery | `wa-chip--out-for-delivery` | `surface-inverse` | `text-inverse` | 12.23 | S1, S6 (Delivery tag) |
| Completed | `wa-chip--completed` | `surface-sunken` | `text-secondary` (corrected) | 4.54 | C1 |
| Cancelled | `wa-chip--cancelled` | `error-50` | `error-600` | 5.75 | proposed |
| Any status on a cyan card | `wa-chip--on-brand` | `surface-default` | `text-primary` | 12.23 | C1 hero |
| Unpaid | `wa-chip--unpaid` | `surface-default` + `border-strong` ring, hollow dot | `text-primary` | 12.23 | proposed (replaces the Received look in W2) |
| Paid | `wa-chip--paid` | `success-50` | `success-600` | 4.71 | proposed |

Anatomy: 26px tall, 11px side padding, `radius-pill`, `label-md`, a 7px dot in `currentColor` with a `space-6` gap.

#### States

Status chips are labels, not controls, so they have no pressed, focused or disabled state. Filters on the Orders list (`wa-filter`, from the wireframes' S2) are interactive. Their states are **proposed**:

| State | Look |
|---|---|
| Default | `surface-default`, `border-strong` 1.5px ring, `text-primary`, 36px tall |
| Selected | `color-secondary` fill, `text-inverse` (`aria-pressed="true"`) |
| Pressed | `surface-sunken` fill |
| Focused | 2px `focus-ring` outline, 2px offset |
| Disabled | `text-disabled`, `border-subtle` ring |

#### Usage

- The consumer provides the status. Map it with the table above and never pick colors per screen.
- Use the exact status words from the order lifecycle: "Ready for Pickup" may shorten to "Ready" only inside a stat tile.
- Keep payment and order status apart: an order can be "Washing" and "Unpaid" at once, so show two chips.


### Card

Containers for orders, prices, ETCs and banners. The surface sets the meaning: white for content, ice for "when", cyan for the one active order, navy for a call to action.

#### Variants as they appear

| Variant | Class | Where | Spec |
|---|---|---|---|
| Default | `wa-card wa-card--default` | Order rows (C1), price breakdown (W2, S6), queue (S1), customer row (S6) | `surface-default`, 1px `border-subtle`, `radius-xl`, `layout-card-padding` |
| Raised | `wa-card--raised` / `--raised-2` / `--raised-3` | W2 ETC card / S1 stats card / S7 code card | no border, `elevation-1` / `-2` / `-3`; `-3` uses `layout-card-padding-lg` |
| Tint | `wa-card wa-card--tint` | S6 ETC card, S7 SMS confirmation | `surface-tint`, no border, `radius-xl` |
| Brand | `wa-card wa-card--brand` | C1 active order hero | `surface-brand`, `text-on-brand`, `radius-2xl`, 20px padding, white logo watermark at `opacity-watermark-brand` |
| Inverse | `wa-card wa-card--inverse` | Book a pickup banner (C1) | `surface-inverse`, `text-inverse` with `text-inverse-secondary` for the subline, `radius-xl`, arrow circle on the right |
| Tile | `wa-card wa-card--tile` + a surface | S1 stat tiles, C1 Amount due strip | `radius-lg`, 14px padding, sits inside another card |

#### States

Only the default state appears in the screens. Cards that open something (C1 order rows, S1 queue rows, the C1 hero, the Book a pickup banner) take `wa-card--interactive`, and their states are **proposed**:

| Variant | Pressed (proposed) | Focused (proposed) | Disabled |
|---|---|---|---|
| Default | `surface-background` fill, `border-strong` edge | 2px `focus-ring`, 2px offset | Not used: remove the card or show its status chip |
| Brand | `cyan-400` fill | `focus-ring` (navy on cyan) | Not used |
| Inverse | `navy-950` fill | `focus-ring` outside the card (it sits on white) | Not used |
| Raised, Tint, Tile | Not interactive | n/a | n/a |

#### Usage

- The consumer provides the content. Order cards follow the pattern code + chip on the first row, detail on the second, ETC or amount on the third.
- Show one brand card per screen. It is for the order that needs attention now.
- Do not add a shadow to a card on white. Shadows lift cards off color only.
- Never put the logo watermark behind body text. It sits in a corner and bleeds off the edge.


## 9. Dos and don'ts

| # | Do | Don't | Why |
|---|---|---|---|
| 1 | Put navy text on cyan: the C1 hero card's "5:00 PM today" in `text-on-brand`. | Put white text on a cyan card or button, as some laundry brands do. | White on `cyan-500` is 2.65:1. Navy is 4.62:1. |
| 2 | Use `text-link` (#097A94) for "See prices", "Override" and the SMS link. | Use brand `cyan-500` or `cyan-600` for small text on white or ice. | Brand cyan is 2.65:1 and `cyan-600` is 4.24:1 on white. Both fail at 13px. |
| 3 | Give each screen one navy primary button with the cyan arrow circle: "Confirm order" (S6), "Open order" (S7). Secondary actions are outline buttons. | Stack two navy pill buttons, or make "Start another order" a second filled button. | One clear next step keeps a walk-in under a minute at the counter. |
| 4 | Show order status with the fixed chip map: Washing is ice/cyan, Ready is cyan/navy, Out for delivery is navy/white, with a word and a dot. | Pick chip colors per screen, or show status by color alone. | Staff scan by color, customers read the word, and colorblind users need the word. |
| 5 | Use the 4-step dashed tracker (Received, Washing, Folding, Delivery) inside cards, and the full timeline only on order detail (W2, C2). | Put the 6-step timeline inside a list card or the hero card. | The tracker fits 390px. The timeline needs a full screen to stay readable. |
| 6 | Dim an upcoming step by fading its circle (`opacity-step-upcoming`) and keep its label solid navy. | Fade the whole step, label included (C1 today). | Faded labels drop to 2.58:1. |
| 7 | Draw outline buttons, radios and inputs with `border-strong`. | Draw a control's only edge with `border-subtle` (#DCE6EA). | Control edges need 3:1. `border-subtle` is 1.27:1. |
| 8 | Write `₱335` in the app and website, `P335` in SMS. | Send `₱` in an SMS or mix both in one screen. | ₱ forces Unicode SMS: 70 characters per part instead of 160, so double the cost. |


## 10. Screen audit

Elements in the five screen designs that break this system, and the fix for each. Numbers in brackets refer to rows of the Contrast table.

### C1 · My Orders (customer app)

| Element | Problem | Fix |
|---|---|---|
| Hero subline "7 kg · Wash-Dry-Fold + Iron · Delivery" | Navy at 85% opacity, 3.63:1 [8] | `text-on-brand` at 100%, `body-sm` |
| "· Unpaid" in the Amount due strip | Navy at 75% opacity, 3.84:1 [9] | 100% opacity, `label-md` |
| Tracker labels "Folding", "Delivery" | Whole step faded to 65%, 2.58:1 [10] | Fade only the circle with `opacity-step-upcoming`; labels solid |
| Notification dot on the bell | `cyan-500` on ice, 2.41:1 [27] | `cyan-700` |
| "See prices", "View all" | `cyan-600`, 4.24:1 [21] | `text-link` |
| Completed chip | #5A7484 on mist, 4.12:1 [20] | `text-secondary` (#556D7C) |
| Inactive tab labels and icons | `neutral-400`, 2.73:1 [24, 25] | Labels `text-secondary`, icons `icon-subtle` |
| Service tiles | 20px radius is off the scale | `radius-lg` (18px) |
| Service tile labels | "Wash-Dry-Fold" wraps to two lines, so its price sits lower than the others | Reserve two lines for every tile label so the prices align |
| Book a pickup banner | 24px radius is off the scale | `radius-xl` (22px) |
| "Magandang umaga," | 14px regular is off the type scale | `body-sm` (13px) or `body-md` (15px) |

### W2 · Order status (tracking website)

| Element | Problem | Fix |
|---|---|---|
| "Washing" chip | `cyan-600` on ice, 3.86:1 [22] | In-progress chip text `cyan-700` |
| Upcoming timeline labels (Drying, Folding/Ironing, Out for Delivery) | `neutral-400`, 2.73:1 [24] | `text-secondary` at weight 600 |
| Upcoming timeline icons | `neutral-400` on mist, 2.28:1 [26] | `neutral-600` (4.54:1) |
| Price detail lines ("7 kg × ₱30") | `neutral-400`, 2.73:1 [24] | `text-secondary` |
| "Unpaid" chip | Reuses the Received order-status chip, so payment and order status look alike | Use the proposed payment chips: Unpaid (outline) and Paid (success) |
| Section heading "Progress" with "Updated 10:05 AM" | Passes (4.67:1) | No change |

### S1 · Dashboard (shop app)

| Element | Problem | Fix |
|---|---|---|
| Stat numbers (6, 4, 3, 2) | 32px is off the type scale | `display-md` (30px) |
| "Washing" chip in its stat tile and in the queue | `cyan-600` on white or ice, 4.24 / 3.86:1 [21, 22] | `cyan-700` |
| Overdue alert icon | Drawn in brand cyan, so a warning reads as decoration | `warning-600` icon (proposed semantic) |
| Inactive tab labels and icons, "New Order" label | `neutral-400`, 2.73:1 [24, 25] | `text-secondary` / `icon-subtle` |
| Mini stat cards (Due today, Overdue, Unpaid) | 12px × 14px padding differs from other cards | `layout-card-padding` (16px), or keep 12px and document a compact card |
| "₱2,140" in a one-third-width card | Will overflow at ₱10,000+ | Allow the value to wrap or drop to `heading-md` above 6 characters |

### S6 · New order, step 4: Summary (shop app)

| Element | Problem | Fix |
|---|---|---|
| ETC card labels "Ready by", "9:12 AM + 8 hrs turnaround" | #5A7484 on ice, 4.48:1 [19] | `text-secondary` (#556D7C, 4.94:1) |
| "Override" | `cyan-600` on ice, 3.86:1 [22] | `text-link` |
| Segmented control, inactive "Pay now" | #5A7484 on mist, 4.12:1 [20] | `text-secondary` (4.54:1) |
| Payment option outline and radio ring | `neutral-200`, 1.27:1 [28] | `border-strong` |
| Price detail lines | `neutral-400`, 2.73:1 [24] | `text-secondary` |
| Totals "₱335" (card and bottom bar) | 24px is off the type scale | `heading-lg` (22px) with tabular numerals |
| Back button | Mist icon button while other icon buttons are ice | Keep it, and document it as the neutral icon button (navigation) vs tint (actions) |

### S7 · Order created (shop app)

| Element | Problem | Fix |
|---|---|---|
| Resend SMS / Print stub | Outline is `neutral-200`, 1.27:1 [28] | `border-strong` |
| SMS preview link "washapp.ph/t/0042" | `cyan-600`, 4.24:1 [21] | `text-link` |
| "9:13 AM" in the SMS box | #5A7484 on ice, 4.48:1 [19] | `text-secondary` |
| "+ Start another order" | Plain text with no button styling or 44px target | Ghost button on brand: `text-on-brand`, `size-control-md` height |
| Tracking code card | Uses `elevation-3` on cyan as specified | No change |


## Brand guidance

WashApp is laundry tracking for a single shop in the Philippines. Customers follow an order from drop-off to doorstep on a website they open from an SMS, or in the optional app. Staff run the counter from the shop app. The interface is calm and bright: brand cyan for moments that matter, navy for everything you read and press, and plenty of white.

### Content

- Write like a friendly counter attendant: short, plain sentences, sentence case. Buttons say exactly what happens: "Confirm order", "Pay with GCash", "Resend SMS".
- Light Taglish is part of the voice in customer greetings and SMS sign-offs ("Magandang umaga,", "Salamat!"). Keep it out of staff screens and error messages.
- Money: `₱335` in the UI, `P335` in SMS (the ₱ sign is not in the GSM-7 character set and doubles the SMS cost).
- Times: "Today, 5:00 PM", "Dec 1 · 10 AM–12 NN", slots as ranges "5:00–7:00 PM". Tracking codes always `WA-MMDD-NNNN`.
- Mask phone numbers outside the owner's own screens: `0917 *** 4521`.
- No emoji in the UI. Status is always a word, never a color alone.

### Color

- `text-primary` (navy) on `surface-default`, `surface-background`, `surface-tint`, `surface-sunken` and `surface-brand`. It is the one ink for headings, body and icons.
- `color-primary` (cyan) is a fill, not an ink. On it, all text and icons use `text-on-brand` (navy, 4.62:1). Never put white text on cyan (2.65:1) or cyan text on white (2.65:1).
- Small cyan text (links, "See prices", "Override") uses `text-link` (`cyan-700`). `cyan-600` is for icons only.
- `color-secondary` (navy) fills primary buttons and inverse surfaces. On `surface-inverse`, text is `text-inverse` and `text-inverse-secondary`. Focus there uses `focus-ring-inverse`.
- Supporting text is `text-secondary`. `neutral-400` is only for disabled controls (`text-disabled`).
- `border-subtle` separates cards and rows. Anything you tap that is drawn by its outline (outline buttons, radios, inputs) uses `border-strong`.
- Never fade text with opacity. Fade the shape behind it instead (`opacity-step-upcoming` on tracker circles).
- Semantic colors (`success-*`, `warning-*`, `error-*`, `info-*`) are proposed for states the screens do not show yet: Paid, Overdue, Cancelled, failed SMS. Use the `-600` for text and icons and the `-50` for fills.

### Type

DM Sans everywhere, from the `fonts/` folder. Use ExtraBold (800) for display and headings, Bold (700) for buttons, labels and emphasis, and Regular (400) for body.

- `display-lg` is for the tracking code only. `display-md` is for the one number a screen exists for (ETC, amount due, stat counts).
- `heading-xl` is for greetings and success titles, at most once per screen. `heading-lg` is for secondary key values. `heading-md` is for section and card titles.
- `body-md` is for content, `body-sm` for supporting lines, `body-lg` for primary button labels and `button-sm` for small controls.
- `label-md` is for chips and field labels, `label-sm` for tab bar and step labels, and `overline` for the uppercase eyebrow above a key value.
- Negative letter spacing appears only at 22px and up. Numbers that align in columns (prices, totals) use `font-variant-numeric: tabular-nums`.

### Spacing and layout

- Base unit is 2px, with a working scale of `space-4` to `space-32`. Use the layout aliases first: `layout-screen-margin` (20px) on every screen, `layout-card-padding` (16px), `layout-card-padding-lg` (20px) for hero and success cards, `layout-section-gap` (24px) above section headings, `layout-stack-gap` (12px) between cards, and `layout-grid-gap` (10px) inside tile grids.
- Tap targets are at least `size-control-md` (44px). Primary actions are `size-control-lg` (56px) and sit at the bottom of the screen when they finish a task (S6 Confirm order).

### Radius and elevation

- Everything you press is a pill (`radius-pill`). Containers step down as they nest: `radius-2xl` hero card, then `radius-xl` cards, then `radius-lg` tiles inside cards, then `radius-md` icon tiles and options, then `radius-sm` segmented items.
- Cards on white use `border-subtle` and no shadow. Use a shadow only to lift a card off a colored ground: `elevation-1` on tint, `elevation-2` when overlapping the navy header, `elevation-3` on brand cyan. `elevation-fab` belongs to the New Order button alone.

### Iconography

- Line icons on a 24px grid, 1.9px stroke, round caps and joins, drawn in `currentColor` at `size-icon` (20px), 24px in the tab bar. The mocks use a small hand-drawn set (orders, search, bell, user, washer, shirt, iron, drop, truck, clock, wallet, receipt, copy, print). No icon library is chosen yet. Pick one with this stroke style (for example a 2px-stroke outline set) and keep one style per screen.
- Icons inside tiles sit on `surface-tint` in `cyan-600` (icons may use it; text may not).
- The logo mark is in Logos. Use it full-color cyan on white, `logo-on-dark` on navy, and as a white watermark at `opacity-watermark-brand` / `opacity-watermark-inverse`, never behind running text.

### States and focus

- Pressed: navy goes to `navy-950`, cyan to `cyan-400`, white and outline controls to `neutral-100`. Focus: a 2px solid `focus-ring` outline with a 2px offset, or `focus-ring-inverse` on navy. Disabled: `surface-sunken` fill with `text-disabled`. These states are proposed. The screens show only the default state.
- Order status has one fixed look everywhere: see Chip. The current step in a timeline or tracker is cyan with `halo-current`, done steps are navy, and upcoming steps are muted.

### Motion

Motion is quick, soft and calm, like a well-run counter: presses answer in `duration-instant` (90ms) with a 0.97 scale, arrivals use `ease-enter` with a long gentle landing, and exits are one step faster with `ease-exit`. Bounce (`ease-overshoot`) is saved for success moments: the FAB release, the Order created check, a tracker step turning current. Only transform, opacity and color animate, nothing runs past 560ms, and reduced-motion users get opacity fades only. Tokens and recipes are on the Motion card. All motion is proposed, because the screens are static.
