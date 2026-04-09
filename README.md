# deck-plugin

Claude Code plugin for building professional HTML presentations.

## What it does

Generates a **single HTML file** presentation with:
- **5 themes**: Midnight (dark), Canvas (light), Executive (navy), Sage (warm), Neon (high contrast)
- **14 slide types**: Cover, Section Divider, Content, Two Column, Cards, Timeline, Person, Team Grid, Stats, Quote, Code, Comparison, Image Full, Closing/CTA
- **3-phase pipeline**: Interview → Structure → Build
- **Built-in features**: Keyboard/click/touch navigation, fullscreen (F), speaker notes (N), progress bar, PDF export (Ctrl+P)

No frameworks. No build tools. Just HTML + CSS + JS in one file.

## Install

```
/plugins marketplace add owenchoi-kr/deck-plugin
/plugins install deck@owenchoi-kr/deck-plugin
```

Or add to `~/.claude/settings.json`:

```json
{
  "enabledPlugins": {
    "deck@owenchoi-kr-deck-plugin": true
  },
  "extraKnownMarketplaces": {
    "owenchoi-kr-deck-plugin": {
      "source": {
        "source": "github",
        "repo": "owenchoi-kr/deck-plugin"
      }
    }
  }
}
```

## Usage

Type `/deck` in Claude Code, or say:
- "PPT 만들어"
- "발표자료"
- "presentation"
- "slides"
- "pitch deck"

The plugin follows a strict 3-phase process:

### Phase 1: Interview
- Detects presentation type (event, pitch, tech talk, demo, training)
- Collects brand/style preferences
- Gathers all assets (photos, logos, QR URLs)
- Proposes slide outline for approval

### Phase 2: Structure
- Drafts actual content for every slide
- Applies MECE + Pyramid Principle
- User reviews and approves

### Phase 3: Build
- Assembles single HTML file
- Inline CSS + JS, CDN fonts only
- 16:9 responsive layout

## Themes

| Theme | Background | Best For |
|-------|-----------|----------|
| Midnight | `#0A0A0A` | Meetups, tech talks |
| Canvas | `#FAFAF9` | Business, training |
| Executive | `#0F172A` | Investor pitches |
| Sage | `#F5F1E8` | Workshops, education |
| Neon | `#050510` | Launches, conferences |

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| Arrow Right / Space | Next slide |
| Arrow Left | Previous slide |
| F | Fullscreen |
| N | Toggle speaker notes |
| Escape | Exit fullscreen |

Click right half = next, left half = previous. Touch swipe supported.

## License

MIT
