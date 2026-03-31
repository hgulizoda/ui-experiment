# Design Analysis — Neumorphic UI Inspiration

All four designs share a strong common thread: **neumorphism** (soft UI).

---

## What Makes Them Look Good

### 1. Neumorphic Depth System
Elements appear extruded from or pressed into the background rather than floating on top of it. This is achieved with dual box-shadows (light highlight on one side, darker shadow on the opposite). It creates a tactile, physical feel without heavy borders or harsh contrasts.

### 2. Monochromatic Restraint
Each design commits to a single hue family and stays there. This eliminates visual noise and makes the few accent colors pop dramatically.

### 3. Generous Whitespace
Cards and widgets breathe. Nothing feels cramped. The padding inside containers is consistently large (~20–32px equivalent), and gaps between elements are uniform.

### 4. Rounded Everything
Large border-radii (16–24px on cards, fully rounded on buttons/pills) reinforce the soft, approachable feel.

---

## Color Palettes

### Galaxy (Purple)
| Token           | Value                              |
| --------------- | ---------------------------------- |
| Background      | `#6B5B95`                          |
| Surface / Card  | `#7B6BA5` with glass blur          |
| Text Primary    | `#FFFFFF`                          |
| Text Secondary  | `#C8BDE0`                          |
| Accent          | `#A89FCC` (lighter purple glow)    |

### DaLLO (Light Neumorphic)
| Token           | Value                                                        |
| --------------- | ------------------------------------------------------------ |
| Background      | `#E8E8E8`                                                    |
| Surface / Card  | `#EFEFEF`                                                    |
| Text Primary    | `#2D2D2D`                                                    |
| Text Secondary  | `#888888`                                                    |
| Accents         | `#E8A840` (orange), `#7BAF6E` (green), `#D4918A` (pink)     |

### Music Player (Monochrome)
| Token           | Value              |
| --------------- | ------------------ |
| Background      | `#E4E4E4`          |
| Surface / Card  | `#ECECEC`          |
| Text Primary    | `#333333`          |
| Text Secondary  | `#999999`          |
| Accent          | None — pure B&W    |

### Hello March (Warm Beige)
| Token           | Value                                                              |
| --------------- | ------------------------------------------------------------------ |
| Background      | `#E5E3DB`                                                          |
| Surface / Card  | `#ECEAE2`                                                          |
| Text Primary    | `#4A4A4A`                                                          |
| Text Secondary  | `#A09A90`                                                          |
| Accents         | `#E85670` (pink progress bar), `#E8A840` (orange calendar highlight) |

---

## Spacing Patterns

| Element                       | Value       |
| ----------------------------- | ----------- |
| Outer padding (screen edge)   | ~24–32px    |
| Card internal padding         | ~16–24px    |
| Gap between cards / widgets   | ~16–20px    |
| Element spacing within cards  | ~8–12px     |
| Base unit                     | **8px** (scaling in multiples: 8, 16, 24, 32) |

---

## Typography

| Aspect            | Pattern |
| ----------------- | ------- |
| Headings          | Bold / semi-bold, 24–36px. Galaxy uses a decorative serif; DaLLO uses a stylized sans-serif; Hello March uses a handwritten script font. |
| Body              | Light-weight sans-serif, 12–14px, high line-height (~1.5–1.6). |
| Numbers / Data    | Monospaced or tabular-lining figures for clocks and dates — gives a dashboard / instrument feel. |
| Hierarchy levels  | Exactly **3** per design: heading, subheading, body. No more. |
| Weight contrast   | Headings are heavy (600–700), body is light (300–400). The dramatic jump creates clear hierarchy without needing color differences. |

---

## Layout Structure

- **Grid** — CSS-grid-style bento box layout. Widgets of varying sizes snap to a grid, creating asymmetry within structure. Mixed 1x1, 1x2, and 2x2 tiles.
- **Card nesting** — Cards sit inside a larger container card, creating depth layers.
- **Visual anchors** — Each design has one dominant visual element (hero image, large clock, or illustration) taking ~40–50% of the viewport, with smaller widgets arranged around it.
- **Navigation** — Minimal: top bar with 3–4 items max, or no visible nav at all. The layout itself guides the eye.

---

## Implementation Reference

### Core Neumorphic CSS

```css
:root {
  --bg: #e0e0e0;
  --shadow-dark: rgba(0, 0, 0, 0.15);
  --shadow-light: rgba(255, 255, 255, 0.8);
  --radius: 20px;
  --padding: 24px;
  --gap: 16px;
}

.card {
  background: var(--bg);
  border-radius: var(--radius);
  box-shadow:
    8px 8px 16px var(--shadow-dark),
    -8px -8px 16px var(--shadow-light);
}

.card-inset {
  box-shadow:
    inset 4px 4px 8px var(--shadow-dark),
    inset -4px -4px 8px var(--shadow-light);
}
```

### Rules of Thumb

1. Stick to **one hue family** + one small accent color
2. Use a **bento grid** layout with mixed tile sizes
3. Keep type hierarchy to **3 levels max**
4. Make border-radius **large** (16–24px)
5. Let **whitespace do the work** — resist filling every gap
