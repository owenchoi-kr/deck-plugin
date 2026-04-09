# Deck Themes

5 theme CSS variable sets. Use the selected theme's `:root` block during build.
If user provides brand colors, override only `--accent` and `--accent-glow`.

---

## Midnight (Dark)

Meetups, tech talks, product demos. Best on projectors.

```css
:root {
  --bg-primary: #0A0A0A;
  --bg-secondary: #1A1A2E;
  --bg-card: #151520;
  --accent: #6366F1;
  --accent-glow: rgba(99, 102, 241, 0.15);
  --text-primary: #F5F5F5;
  --text-secondary: #A0A0A0;
  --text-muted: #555555;
  --border: rgba(255, 255, 255, 0.08);
}
```

---

## Canvas (Light)

Business pitches, training, internal presentations. Print/PDF friendly.

```css
:root {
  --bg-primary: #FAFAF9;
  --bg-secondary: #F5F5F5;
  --bg-card: #FFFFFF;
  --accent: #2563EB;
  --accent-glow: rgba(37, 99, 235, 0.08);
  --text-primary: #1A1A1A;
  --text-secondary: #666666;
  --text-muted: #999999;
  --border: rgba(0, 0, 0, 0.08);
}
```

---

## Executive (Navy)

Investor pitches, board meetings, formal presentations. Authority and trust.

```css
:root {
  --bg-primary: #0F172A;
  --bg-secondary: #1E293B;
  --bg-card: #1E293B;
  --accent: #CA8A04;
  --accent-glow: rgba(202, 138, 4, 0.12);
  --text-primary: #F1F5F9;
  --text-secondary: #94A3B8;
  --text-muted: #64748B;
  --border: rgba(255, 255, 255, 0.06);
}
```

---

## Sage (Warm Neutral)

Workshops, education, community. Calm yet approachable.

```css
:root {
  --bg-primary: #F5F1E8;
  --bg-secondary: #EDE8DB;
  --bg-card: #FFFFFF;
  --accent: #0D9488;
  --accent-glow: rgba(13, 148, 136, 0.10);
  --text-primary: #292524;
  --text-secondary: #78716C;
  --text-muted: #A8A29E;
  --border: rgba(0, 0, 0, 0.06);
}
```

---

## Neon (High Contrast Dark)

Launch events, dev conferences. Maximum visual impact.

```css
:root {
  --bg-primary: #050510;
  --bg-secondary: #0F0F23;
  --bg-card: #12122A;
  --accent: #A855F7;
  --accent-glow: rgba(168, 85, 247, 0.20);
  --text-primary: #FFFFFF;
  --text-secondary: #C4B5FD;
  --text-muted: #6B6B8D;
  --border: rgba(168, 85, 247, 0.15);
}
```

Alternative neon accents: Cyan `#06B6D4`, Green `#22C55E`, Pink `#EC4899`.

---

## Theme-Specific Overrides

### Dark Themes (Midnight, Executive, Neon)

```css
.slide-code pre { background: var(--bg-card); }
.slide-image .overlay { background: linear-gradient(transparent, var(--bg-primary)); }
```

### Light Themes (Canvas, Sage)

```css
.slide-code pre { background: #1E1E2E; color: #CDD6F4; }
.card { box-shadow: 0 1px 3px rgba(0,0,0,0.06); }
.progress-bar { background: rgba(0,0,0,0.06); }
```

### Brand Color Override

When user provides a brand color (e.g. `#FF6B35`):

```css
:root {
  --accent: #FF6B35;
  --accent-glow: rgba(255, 107, 53, 0.15);
}
```

Keep all other variables from the selected base theme.
