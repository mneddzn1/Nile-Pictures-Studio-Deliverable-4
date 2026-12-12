# Nile Pictures Studio: UI Design Style Guide
*Shared reference for Deliverable 4. Everyone uses these exact values in Figma so all 5 use cases look like one app.*

> **Heads up:** this is a dark-theme palette (dark backgrounds, light text, one bright accent). If anyone already started a screen with a white background from an earlier version of this file, switch it to the dark background below so every screen matches.

> **Updated 12 Dec 2026.** What changed in this version:
> 1. Display font is now **Space Grotesk** (free, already in Figma). Stacion Grotesk is optional (see Section 2).
> 2. Clear rule for when 12px text is allowed (fixes a clash between the color rules and the type scale).
> 3. Destructive button text is now **Charcoal**, not Off-White (the old version was hard to read).
> 4. Draft tags get a different fill when they sit on a card, so they don't disappear.
> 5. New Section 6: the colors, text styles and components are **already set up** in the shared Figma file. Use them, don't rebuild them.
> 6. New Section 7: contrast numbers you can quote for the "accessibility" UI/UX principle.

---

## 1. Color Palette

Source: [Color Hunt palette](https://colorhunt.co/palette/222831393e46ffd369eeeeee)

| Swatch | Hex | Name in this guide | Use it for |
|---|---|---|---|
| ⬛ | `#222831` | **Base (Charcoal)** | Page background, top nav bar background, sidebar background |
| 🔲 | `#393E46` | **Surface (Slate)** | Cards, panels, modals, input fields, table rows: anything that sits "on top of" the page background |
| 🟡 | `#FFD369` | **Accent (Gold)** | Primary buttons, active states, selected tab, icons, links, progress bars |
| ⬜ | `#EEEEEE` | **Text (Off-White)** | All main text, headings, labels, icons on dark backgrounds |

### Extra neutrals (not from the palette, but required)

| Hex | Name | Use it for |
|---|---|---|
| `#4B515A` | Border Gray | Card borders, input outlines, dividers between sections |
| `#9A9FA6` | Muted Text | Placeholder text, helper text, secondary/less-important labels |
| `#4ADE80` | Success Green | Success text/icons inside status tags, "within limit" progress bars |
| `#F87171` | Danger Red | Error text/icons, destructive button fill, conflict warnings |

### Rules

- **Gold (`#FFD369`) is precious. Use it sparingly.** It's for the one primary action on a screen (Save, Approve, Publish) and small highlights (active tab, selected item, icons). Never fill a whole card or section in Gold. **One Gold button per screen** (a pop-up counts as its own screen).
- Text on a Gold button is always dark Charcoal (`#222831`), **not** white. White on this light gold is hard to read.
- Text on Slate or Charcoal backgrounds is always Off-White (`#EEEEEE`) for main content, or Muted Text (`#9A9FA6`) for anything secondary.
- Destructive actions (Reject, Delete, Remove) use a Danger Red (`#F87171`) fill with **Charcoal (`#222831`) text**. *(Changed: Off-White on this red is only about 2.4:1 contrast. Charcoal is about 5.4:1.)*
- **Muted Text is 14px or bigger.** There are only two exceptions, both at 12px:
  1. **Table headers** (12px Semibold, UPPERCASE). The bold weight and caps keep them readable.
  2. **The label inside a gray "Draft" status tag.**

  Everything else that is muted (helper text under a field, subtitles, "2 scenes", dates under a day) uses **14px `UI/Body` in Muted Text**.
- Don't introduce a plain white (`#FFFFFF`) background anywhere. This is a dark-themed app from the page background down to the cards.
- Anything the user **must** read to do their task (a warning, a conflict reason, a total) goes in Off-White, not Muted. Muted is only for "nice to know" text.

---

## 2. Typography

**We use two fonts together:**

| Role | Font | Why |
|---|---|---|
| **Display font**: page titles, section headers, the app logo/wordmark, big numbers/stats | **Space Grotesk** (Regular for headers, Light for card titles) | Quirky geometric grotesk with personality, so the app doesn't look like a generic template. Free and built into Figma, so all 4 of us have it. |
| **UI font**: body text, form labels, table data, buttons, menus, everything small or dense | **Inter** | Clean, very readable at small sizes, standard for UI text, built into Figma |

> **About Stacion Grotesk** ([reference](https://dribbble.com/shots/22217333-Stacion-Grotesk-Typeface)): this was the original pick. It's a playful, brutalist display font (inspired by old Yugoslavian bus-station signs), Light and Regular weights with italics. But it's a **paid font (about €17)**, it's **not available in Figma by default**, and every team member would have to buy and install it, or their screens would fall back to a different font. So Space Grotesk is the official display font. If the team ever buys Stacion, change the font family in the three `Display/...` text styles in Figma and every screen updates at once.

### Type Scale

These exist as **text styles** in the shared Figma file (names in the first column). Pick the style; don't type sizes by hand.

| Figma text style | Font | Size | Weight | Color |
|---|---|---|---|---|
| `Display/H1 Page Title` | Space Grotesk | 32px | Regular | Off-White `#EEEEEE` (also used for big stat numbers) |
| `Display/H2 Section Header` | Space Grotesk | 24px | Regular | Off-White `#EEEEEE` (also the "Shot Flow" logo and pop-up titles) |
| `Display/H3 Card Title` | Space Grotesk | 18px | Light | Off-White `#EEEEEE` |
| `UI/Body` | Inter | 14px | Regular | Off-White, or Muted Text for secondary text |
| `UI/Body Medium` | Inter | 14px | Medium | Off-White (nav items, row titles, values you want to stand out) |
| `UI/Small Helper` | Inter | 12px | Regular | **Only** for status tag labels and scene chips (in their status color or Off-White). Not for muted helper text, see the 14px rule above. |
| `UI/Button` | Inter | 14px | Semibold | See button table in Section 4 |
| `UI/Table Header` | Inter | 12px | Semibold, UPPERCASE, letter-spacing 0.5px | Muted Text `#9A9FA6` |

**Line height:** 1.4× the font size for body text, 1.2× for headings (already set in the styles).
**Never** use Space Grotesk (or Stacion) below 16px. Small text is always Inter.

---

## 3. Layout & Spacing

Reference style direction: [Fintra website shot](https://dribbble.com/shots/25164447-Fintra-website): a clean, modern SaaS-style web layout (generous whitespace, rounded cards, calm structured sections), reworked here for a dark background.

> Note: Dribbble preview pages couldn't be opened directly to pull exact pixel measurements, so the values below follow the general modern-SaaS conventions that style of shot is known for. If anyone can open the shot and spot something clearly different, flag it in the team chat so we adjust this file together.

### Screen size

- **Desktop web.** Every screen is a Figma frame of **1440 × 1024**.
- Layout inside the frame: **sidebar 248px** on the left, **top bar 72px** across the top of the rest, then the page content with **40px padding** on all sides.

### Spacing scale (8px base grid: always use multiples of 8)

| Token | Value | Use for |
|---|---|---|
| `space-xs` | 4px | Icon-to-text gap, tight inline spacing |
| `space-sm` | 8px | Padding inside small buttons/tags |
| `space-md` | 16px | Default padding inside cards/inputs, gap between form fields |
| `space-lg` | 24px | Gap between cards, section padding, padding inside cards |
| `space-xl` | 40px | Gap between major page sections, page padding |
| `space-2xl` | 64px | Top/bottom page margin |

### Corner radius

| Element | Radius |
|---|---|
| Buttons | 8px |
| Input fields / dropdowns | 8px |
| Cards / panels | 16px |
| Modals / dialogs | 16px |
| Tags / badges / pills / chips | 999px (fully rounded) |

### Elevation (replaces shadows, since shadows barely show on a dark background)

Show a raised element by making it a **lighter shade than what's behind it**:

- Page background: Charcoal `#222831`
- Cards/panels sitting on the page: Slate `#393E46` (lighter than the page, so it reads as "raised")
- Something nested **inside** a Slate card or pop-up (for example one conflict inside the conflict pop-up): Charcoal `#222831` again, 16px radius
- Modals sitting on top of the page: Slate `#393E46` + a thin `1px` Border Gray (`#4B515A`) outline + the `Modal Shadow` effect style (`0px 8px 24px rgba(0,0,0,0.5)`)
- Behind a modal: dim the screen with a Charcoal overlay at **85% opacity**
- Don't use shadows on cards. The color difference alone is enough.

### Grid

- Content area is **1112px** wide inside the 1440 frame (1440 − 248 sidebar − 80 padding).
- 12-column grid, 24px gutters.

---

## 4. Components

All of these already exist as components in the shared Figma file (see Section 6). Use instances; only build by hand if something is missing.

### Buttons

| Type | Fill | Text | Border | Corner radius |
|---|---|---|---|---|
| Primary | Gold `#FFD369` | Charcoal `#222831` | None | 8px |
| Secondary | Slate `#393E46` | Off-White `#EEEEEE` | 1px `#4B515A` | 8px |
| Destructive | Danger Red `#F87171` | **Charcoal `#222831`** *(changed)* | None | 8px |
| Disabled | Slate `#393E46` | Muted Text `#9A9FA6` | None | 8px |

- Button padding: 12px vertical, 20px horizontal.
- Hover state: lighten the fill color by about 10%.
- Max **one Primary button per screen**. Put it on the right, with the Secondary button to its left.

### Input fields

- Slate `#393E46` background, 1px Border Gray (`#4B515A`) border, 8px radius, 12px padding, Off-White text, Muted Text placeholder.
- Label above the field in `UI/Body` Muted Text, 8px gap.
- A 20px icon on the left (calendar, pin, etc.) and a chevron on the right for dropdowns.
- Focus state: border changes to Gold `#FFD369`, 2px.
- Error state: border changes to Danger Red `#F87171`, 2px, with a short red helper text below (14px).

### Cards

- Slate `#393E46` background, 16px radius, 24px internal padding, no border needed.
- Card title uses `Display/H3 Card Title`.
- Used for: scene tables, call sheet cards, conflict-warning cards, schedule summary cards, stat cards.

### Tables (inside cards)

- Header row 40px tall, `UI/Table Header` text, 1px Border Gray line under it.
- Data rows 52 to 64px tall, 1px Border Gray line under each row. No zebra stripes.
- First column (ID or main name) in `UI/Body Medium`, the rest in `UI/Body`.

### Tags / Status badges

Use these consistently on every screen so a status always looks the same no matter who built it. Each tag has a small 6px dot in the same color before the label.

| Status | Background | Text |
|---|---|---|
| Approved / Confirmed / Ready | Success Green at 15% opacity | Success Green `#4ADE80` |
| Pending / In Review / Checking | Gold at 15% opacity | Gold `#FFD369` |
| Conflict / Rejected / Expired | Danger Red at 15% opacity | Danger Red `#F87171` |
| Draft / Not started | Slate `#393E46` when the tag sits on the Charcoal page. **Charcoal `#222831` when it sits on a Slate card** *(changed, so it doesn't vanish)* | Muted Text `#9A9FA6` |

### Icons

- One icon set everywhere: **[Lucide Icons](https://lucide.dev)**, outline style, 2px stroke. *(The shared file already has them, see Section 6. Don't mix in Phosphor or filled icons.)*
- Icon color matches the text next to it, unless it's a status icon (then it follows the tag colors above). The active sidebar item's icon is Gold.
- Sizes: **20px** inline with text (nav items, inputs, table cells), **24px** standalone (top bar search and bell, pop-up close X), **14 to 16px** inside small chips.

---

## 5. How to Use This File

1. Open the shared Figma file and make your screens on **your own page**, named after your use case.
2. **Don't create new colors or text styles.** They are already in the file under Local Styles (names in Sections 1 and 2). Select a layer and pick the style.
3. Copy the **Sidebar** and **Top Bar** components into your frame (as instances) so every screen has the same frame around it. Change the breadcrumb and the user name/role through the Top Bar's properties panel on the right.
4. Build your screens using only these colors, fonts, spacing values, and components.
5. If you genuinely need something this guide doesn't cover, post it in the team chat before using it, so we can add it here and keep everyone aligned.

---

## 6. What's Already in the Shared Figma File

Set up on Mostafa's page (`mostafa test`), in the frame **"Components: Mostafa (Create Shooting Schedule)"**.

**Local color styles:** `Base`, `Surface`, `Accent`, `Text`, `Border Gray`, `Muted Text`, `Success Green`, `Danger Red`

**Local text styles:** `Display/H1 Page Title`, `Display/H2 Section Header`, `Display/H3 Card Title`, `UI/Body`, `UI/Body Medium`, `UI/Small Helper`, `UI/Button`, `UI/Table Header`

**Effect style:** `Modal Shadow`

**Components:**

| Component | What it is | Properties you can change |
|---|---|---|
| `Button` | Primary / Secondary / Destructive / Disabled | `Type`, `Label` |
| `Status Tag` | Approved / Pending / Conflict / Draft | `Status`, `Label` |
| `Sidebar / Create Schedule active` | 248 × 1024 sidebar with the "Shot Flow" logo, menu groups, and current-production card | (Duplicate it and move the highlight to your own menu item) |
| `Top Bar` | 72px bar with breadcrumb, search, notifications, user | `Section`, `Page`, `Name`, `Role`, `Initials` |
| `icon/...` | 19 Lucide icons (calendar, clock, film, map-pin, file-text, users, alert-triangle, check-circle, sun, moon, x, check, chevrons, etc.) | Swap with the instance swap menu |

**App name:** the app is called **"Shot Flow"** on every screen (matches Adham's screens).

**Menu:** the sidebar groups (Scheduling, Daily Production, Locations, Approvals) are a **placeholder until Sami finishes the Menu Design**. When his menu is final, only the Sidebar component needs editing, and every screen that uses it updates.

**Screen naming:** `UI-#, Screen Name, Member`. Example: `UI-1, Schedule Builder, Mostafa`.

---

## 7. Accessibility: Contrast Numbers

Measured contrast ratios for our main color pairs. WCAG AA asks for **4.5:1** for normal text and **3:1** for large text (18px+) and icons. Use these numbers when explaining the "accessibility / readability" principle in the report.

| Text / icon | On | Ratio | OK for |
|---|---|---|---|
| Off-White `#EEEEEE` | Charcoal `#222831` | about 12.8:1 | All text |
| Off-White `#EEEEEE` | Slate `#393E46` | about 9.3:1 | All text |
| Charcoal `#222831` | Gold `#FFD369` | about 10.4:1 | All text (Primary buttons) |
| Gold `#FFD369` | Charcoal `#222831` | about 10.4:1 | All text and icons |
| Muted `#9A9FA6` | Charcoal `#222831` | about 5.6:1 | All text |
| Muted `#9A9FA6` | Slate `#393E46` | about 4.0:1 | Large text, bold table headers, icons. Keep normal muted text on cards short and secondary |
| Success Green `#4ADE80` | Slate `#393E46` | about 6.2:1 | All text |
| Danger Red `#F87171` | Slate `#393E46` | about 3.9:1 | Icons and short bold labels ("1 issue"). Put long warning text in Off-White next to a red icon |
| Charcoal `#222831` | Danger Red `#F87171` | about 5.4:1 | All text (Destructive buttons) |
| Off-White `#EEEEEE` | Danger Red `#F87171` | about 2.4:1 | **Don't use** (this is why the Destructive button changed) |
