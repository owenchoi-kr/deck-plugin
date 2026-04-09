---
name: deck
description: Use when creating HTML presentation slides -- business pitches, tech talks, product demos, training, meetups, events. Triggers on "PPT", "presentation", "slides", "deck", "keynote", "pitch deck".
metadata:
  priority: 6
  promptSignals:
    phrases: ["presentation", "slides", "pitch deck", "slide deck"]
    anyOf: ["PPT", "deck", "keynote", "slide"]
    minScore: 4
---

# Deck Builder

Build professional presentations as a single HTML file.
Supports all presentation types: events, pitches, tech talks, product demos, training.

---

## Design Philosophy

| Principle | Description |
|-----------|-------------|
| **No Emoji** | Use numbers, typography, and color for visual hierarchy. Never use emoji. |
| **One Idea Per Slide** | One message per slide. If you need two ideas, make two slides. |
| **Whitespace is Design** | Generous spacing = premium feel. Never fill every pixel. |
| **Typography is Layout** | Font size, weight, spacing create information hierarchy. No decorations needed. |
| **Real Photos > Placeholders** | People intros require real photos. Initials/icons are last resort. |
| **Pyramid Principle** | Lead with the conclusion, then support. Slide title = conclusion. |
| **6x6 Rule** | Max 6 bullet points, max 6 words per point (for bullet-style slides). |

---

## Typography

| Font | Purpose | Source |
|------|---------|--------|
| Pretendard | Korean text | CDN: `cdn.jsdelivr.net/gh/orioncactus/pretendard` |
| Inter | English/numbers | Google Fonts |
| JetBrains Mono | Code blocks | Google Fonts |

| Level | Size | Weight | letter-spacing | line-height |
|-------|------|--------|---------------|------------|
| Hero | `clamp(48px, 6vw, 96px)` | 800 | `-0.02em` | `1.1` |
| H1 | `clamp(36px, 4.5vw, 72px)` | 800 | `-0.02em` | `1.1` |
| H2 | `clamp(24px, 3vw, 48px)` | 600 | `-0.01em` | `1.2` |
| Body | `clamp(18px, 2vw, 28px)` | 400 | `0` | `1.6` |
| Caption | `clamp(12px, 1.2vw, 16px)` | 300 | `0` | `1.4` |
| Code | `clamp(14px, 1.5vw, 20px)` | 400 | `0` | `1.4` |

---

## Theme System

5 themes. Choose during Interview phase. See `themes.md` in this directory for full CSS.

| Theme | Background | Best For |
|-------|-----------|----------|
| **Midnight** | `#0A0A0A` dark | Meetups, tech talks, projector-optimized |
| **Canvas** | `#FAFAF9` light | Business, training, print-friendly |
| **Executive** | `#0F172A` navy | Investor pitches, board meetings, formal |
| **Sage** | `#F5F1E8` warm neutral | Workshops, education, calm authority |
| **Neon** | `#050510` high contrast | Launches, dev conferences, maximum energy |

If user provides brand colors, pick closest theme and override `--accent` only.

---

## Slide Type Library

14 types. See `components.md` in this directory for HTML/CSS skeletons.

| # | Type | Class | Layout |
|---|------|-------|--------|
| 1 | **Cover** | `.slide-cover` | Hero title + subtitle + meta (date, speaker, org) centered |
| 2 | **Section Divider** | `.slide-section` | Large number (low opacity) + section title. Radial gradient bg |
| 3 | **Content** | `.slide-content` | H1 + body text. Single message. Left-aligned or centered |
| 4 | **Two Column** | `.slide-two-col` | Split layout. Text+text, text+image, text+code |
| 5 | **Cards** | `.slide-cards` | 2-4 cards in a row. Title + description per card |
| 6 | **Timeline** | `.slide-timeline` | Left time column (monospace) + right description. Vertical connector |
| 7 | **Person** | `.slide-person` | Circular photo left + name/title/bio right |
| 8 | **Team Grid** | `.slide-team` | 2-4 person cards in grid. Photo + name + title |
| 9 | **Stats** | `.slide-stats` | 2-4 large numbers with labels. Number is the visual anchor |
| 10 | **Quote** | `.slide-quote` | Large quotation + attribution. Accent color quote marks |
| 11 | **Code** | `.slide-code` | Code block (always dark bg). JetBrains Mono |
| 12 | **Comparison** | `.slide-comparison` | Before/After or A vs B side by side |
| 13 | **Image Full** | `.slide-image` | Full-bleed image with optional overlay text |
| 14 | **Closing/CTA** | `.slide-closing` | Thank you + contact info + QR code + social links |

---

## 3-Phase Pipeline

### Phase 1: Interview

**Do not build any slides before completing this phase.**

#### Step 1: Detect Presentation Type

Ask: "What type of presentation?" Then branch:

| Type | Additional Questions |
|------|---------------------|
| **Event/Meetup** | Event name, date, venue, timeline, speakers (names+photos), community info, QR |
| **Business Pitch** | Company, problem, solution, market size, traction, team, ask |
| **Tech Talk** | Topic, audience level, code samples, demo plan |
| **Product Demo** | Product name, features, screenshots, competitor context |
| **Training** | Learning objectives, audience level, exercises, handouts |
| **General** | Topic, key messages, target audience |

#### Step 2: Brand/Style

- Logo (file or text)
- Brand color (or propose one)
- Theme selection (show 5 options with one-line descriptions)
- Language (Korean, English, mixed)

#### Step 3: Asset Collection

- All photo files copied to project folder
- QR code target URLs confirmed
- **No photos = ask user.** Do not proceed with placeholders.

#### Step 4: Propose Slide Outline

Text list with type mapping per slide:

```
1. [Cover] "Beyond Product: GTM for Builders"
2. [Section] Part 1: Why GTM?
3. [Content] The Problem
4. [Stats] Market Numbers
5. [Person] Speaker: Jane Doe
...
```

**Do not proceed to Phase 2 without user approval.**

---

### Phase 2: Structure

Draft actual content for each approved slide:

- Exact titles, subtitles, body text
- Data for stats slides
- Speaker bios for person slides
- Timeline entries

**Content Principles:**
- MECE -- no overlap, no gaps
- Pyramid -- conclusion first, then support
- Specific numbers > abstract statements ("78%" not "many")
- No placeholder text, no "Lorem ipsum"

Present full content draft. **Do not proceed to Phase 3 without user approval.**

---

### Phase 3: Build

Read `themes.md` and `components.md` from this directory, then assemble.

#### Output Structure

```
project-folder/
  presentation.html     # Main file (CSS+JS inline)
  photo1.jpeg           # Assets in same folder
  logo.svg
```

#### Technical Requirements

- **No frameworks**: Pure HTML + CSS + vanilla JS
- **CDN only**: Inter + Pretendard + JetBrains Mono fonts, `qrcode-generator` for QR
- **16:9 responsive**: `@media (min-aspect-ratio: 16/9)` + `@media (max-aspect-ratio: 16/9)`
- **Navigation**: Left/Right arrows, Spacebar, Click, Touch swipe
- **Fullscreen**: F key
- **Speaker Notes**: N key toggle. Content stored in `data-notes` attribute per slide
- **Progress bar**: Bottom, accent color
- **Slide counter**: Bottom-right
- **Indexing**: No `data-slide` attributes. Use `querySelectorAll` index
- **PDF export**: Include `@media print` stylesheet (`Ctrl+P`)

#### CSS Architecture

```css
/* 16:9 responsive */
.deck { width: 100vw; height: 100vh; position: relative; }
@media (min-aspect-ratio: 16/9) {
  .deck { width: calc(100vh * 16 / 9); height: 100vh; margin: 0 auto; }
}
@media (max-aspect-ratio: 16/9) {
  .deck { width: 100vw; height: calc(100vw * 9 / 16); margin: auto 0; }
}

/* Slide transition */
.slide {
  position: absolute; inset: 0;
  display: flex; flex-direction: column; justify-content: center;
  padding: clamp(32px, 5vw, 80px);
  opacity: 0; visibility: hidden;
  transform: translateY(12px);
  transition: opacity 0.5s ease, transform 0.5s ease, visibility 0.5s;
}
.slide.active { opacity: 1; visibility: visible; transform: translateY(0); }

/* PDF */
@media print {
  .slide { position: relative; opacity: 1; visibility: visible;
           transform: none; page-break-after: always; height: 100vh; }
  .progress-bar, .slide-counter, .speaker-notes-panel { display: none; }
}
```

#### JavaScript Engine

```javascript
(function() {
  const slides = document.querySelectorAll('.slide');
  let current = 0;
  const total = slides.length;

  function goTo(n) {
    slides[current].classList.remove('active');
    current = Math.max(0, Math.min(n, total - 1));
    slides[current].classList.add('active');
    document.querySelector('.progress-fill').style.width = ((current+1)/total*100)+'%';
    document.querySelector('.slide-counter').textContent = (current+1)+' / '+total;
    const notes = slides[current].getAttribute('data-notes');
    const notesEl = document.querySelector('.notes-content');
    if (notesEl) notesEl.textContent = notes || '';
  }

  document.addEventListener('keydown', (e) => {
    if (e.key==='ArrowRight'||e.key===' ') { e.preventDefault(); goTo(current+1); }
    if (e.key==='ArrowLeft') goTo(current-1);
    if (e.key==='f'||e.key==='F') document.documentElement.requestFullscreen();
    if (e.key==='Escape') document.exitFullscreen?.();
    if (e.key==='n'||e.key==='N') {
      const p=document.querySelector('.speaker-notes-panel');
      if(p) p.hidden=!p.hidden;
    }
  });

  document.addEventListener('click', (e) => {
    if (e.target.closest('.speaker-notes-panel')) return;
    e.clientX > window.innerWidth/2 ? goTo(current+1) : goTo(current-1);
  });

  let tx=0;
  document.addEventListener('touchstart', (e) => { tx=e.touches[0].clientX; });
  document.addEventListener('touchend', (e) => {
    const d=tx-e.changedTouches[0].clientX;
    if (Math.abs(d)>50) d>0 ? goTo(current+1) : goTo(current-1);
  });

  goTo(0);
})();
```

---

## Common Mistakes

| Mistake | Prevention |
|---------|-----------|
| Emoji as icons | Use numbers, accent color text, or real photos |
| Multiple items crammed in one slide | One Idea Per Slide. Q&A = one question per slide |
| Building without assets | Collect all photos in Interview phase |
| Building without outline approval | Phase 1 Step 4: get approval first |
| Using external source info verbatim | Always verify speaker info with user |
| Proceeding with placeholders | No photo = ask user. "Later" = doing the work twice |
| Building without content review | Phase 2 approval required before Phase 3 |
| Hardcoded colors | Always use CSS variables (`var(--accent)`) |
| `data-slide` index attributes | Use DOM order via `querySelectorAll` |
