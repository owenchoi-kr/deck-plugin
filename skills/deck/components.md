# Deck Components

14 slide type HTML/CSS skeletons + shared components.
Reference this file during Build phase to assemble each slide.

---

## Base CSS (Shared)

```css
.slide-inner { width: 100%; max-width: 1200px; margin: 0 auto; }
.overline {
  font-size: clamp(10px, 1vw, 14px); font-weight: 600;
  text-transform: uppercase; letter-spacing: 0.08em;
  color: var(--accent); margin-bottom: 16px;
}
.badge {
  display: inline-block; padding: 6px 14px;
  border: 1px solid var(--accent); border-radius: 20px;
  font-size: clamp(10px, 1vw, 13px); font-weight: 500; color: var(--accent);
}
.section-num {
  display: inline-block; padding: 4px 12px;
  background: var(--accent); color: var(--bg-primary);
  border-radius: 4px; font-size: clamp(10px, 1vw, 13px); font-weight: 600;
}
.card {
  background: var(--bg-card); border: 1px solid var(--border);
  border-radius: 12px; padding: clamp(20px, 3vw, 40px);
}
.stat-block { text-align: center; }
.stat-block .number {
  font-size: clamp(36px, 5vw, 72px); font-weight: 800;
  color: var(--accent); line-height: 1;
}
.stat-block .label {
  font-size: clamp(12px, 1.2vw, 16px); font-weight: 400;
  color: var(--text-secondary); margin-top: 8px;
}
.divider { width: 100%; height: 1px; background: var(--border); margin: 24px 0; }
.person-card { display: flex; align-items: center; gap: clamp(16px, 2vw, 32px); }
.person-card img {
  width: clamp(80px, 10vw, 140px); height: clamp(80px, 10vw, 140px);
  border-radius: 50%; object-fit: cover;
}
```

---

## 1. Cover

```html
<section class="slide slide-cover">
  <div class="slide-inner" style="text-align:center;">
    <p class="overline">{date} · {venue}</p>
    <h1 style="font-size:clamp(48px,6vw,96px);font-weight:800;
        letter-spacing:-0.02em;line-height:1.1;margin-bottom:24px;">{title}</h1>
    <p style="font-size:clamp(18px,2vw,28px);color:var(--text-secondary);
        margin-bottom:48px;">{subtitle}</p>
    <p style="font-size:clamp(14px,1.5vw,18px);color:var(--text-muted);">{speaker} · {org}</p>
  </div>
</section>
```

Background option: `radial-gradient(ellipse at 30% 50%, var(--accent-glow), transparent 70%)`

## 2. Section Divider

```html
<section class="slide slide-section" style="text-align:center;
    background:radial-gradient(ellipse at center, var(--bg-secondary), var(--bg-primary));">
  <div class="slide-inner" style="position:relative;">
    <p style="font-size:clamp(96px,12vw,200px);font-weight:800;color:var(--accent);
        opacity:0.1;line-height:1;position:absolute;top:50%;left:50%;
        transform:translate(-50%,-50%);">{number}</p>
    <p class="section-num">PART {number}</p>
    <h1 style="font-size:clamp(36px,4.5vw,72px);font-weight:800;margin-top:16px;">{title}</h1>
  </div>
</section>
```

## 3. Content

```html
<section class="slide slide-content">
  <div class="slide-inner">
    <p class="overline">{section label}</p>
    <h1 style="font-size:clamp(36px,4.5vw,64px);font-weight:800;
        letter-spacing:-0.02em;margin-bottom:24px;">{title = conclusion}</h1>
    <p style="font-size:clamp(18px,2vw,28px);color:var(--text-secondary);
        line-height:1.6;max-width:800px;">{body}</p>
  </div>
</section>
```

For bullet lists use `<ul>`. Max 6 items, each max 6 words.

## 4. Two Column

```html
<section class="slide slide-two-col">
  <div class="slide-inner">
    <p class="overline">{label}</p>
    <h1 style="font-size:clamp(28px,3.5vw,48px);font-weight:800;margin-bottom:32px;">{title}</h1>
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:clamp(24px,3vw,48px);align-items:start;">
      <div>{left content}</div>
      <div>{right content}</div>
    </div>
  </div>
</section>
```

Asymmetric: `grid-template-columns: 2fr 3fr;` (40:60)

## 5. Cards

```html
<section class="slide slide-cards">
  <div class="slide-inner">
    <p class="overline">{label}</p>
    <h1 style="font-size:clamp(28px,3.5vw,48px);font-weight:800;margin-bottom:32px;">{title}</h1>
    <div style="display:grid;grid-template-columns:repeat(3,1fr);gap:clamp(16px,2vw,24px);">
      <div class="card">
        <h2 style="font-size:clamp(18px,2vw,24px);font-weight:600;margin-bottom:12px;">{card title}</h2>
        <p style="color:var(--text-secondary);line-height:1.6;">{desc}</p>
      </div>
      <!-- repeat 2-4 cards -->
    </div>
  </div>
</section>
```

2 cards: `repeat(2,1fr)`. 4 cards: `repeat(2,1fr)` as 2x2 grid.

## 6. Timeline

```html
<section class="slide slide-timeline">
  <div class="slide-inner">
    <p class="overline">{label}</p>
    <h1 style="font-size:clamp(28px,3.5vw,48px);font-weight:800;margin-bottom:32px;">{title}</h1>
    <div style="display:flex;flex-direction:column;border-left:2px solid var(--accent);
        padding-left:32px;margin-left:60px;">
      <div style="display:flex;gap:24px;padding:16px 0;border-bottom:1px solid var(--border);">
        <span style="font-family:'JetBrains Mono',monospace;font-size:clamp(14px,1.5vw,18px);
            color:var(--accent);min-width:80px;position:relative;left:-76px;">{time}</span>
        <div>
          <p style="font-weight:600;">{event name}</p>
          <p style="color:var(--text-secondary);font-size:clamp(14px,1.5vw,18px);">{desc}</p>
        </div>
      </div>
    </div>
  </div>
</section>
```

## 7. Person

```html
<section class="slide slide-person">
  <div class="slide-inner">
    <div class="person-card">
      <img src="{photo.jpg}" alt="{name}">
      <div>
        <p class="overline">{role label}</p>
        <h1 style="font-size:clamp(36px,4vw,56px);font-weight:800;margin-bottom:8px;">{name}</h1>
        <p style="font-size:clamp(18px,2vw,24px);color:var(--accent);margin-bottom:16px;">{title} · {org}</p>
        <p style="font-size:clamp(16px,1.8vw,22px);color:var(--text-secondary);
            line-height:1.6;max-width:600px;">{bio}</p>
      </div>
    </div>
  </div>
</section>
```

**Photo required. No placeholders.**

## 8. Team Grid

```html
<section class="slide slide-team">
  <div class="slide-inner" style="text-align:center;">
    <p class="overline">{label}</p>
    <h1 style="font-size:clamp(28px,3.5vw,48px);font-weight:800;margin-bottom:40px;">{title}</h1>
    <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));
        gap:clamp(24px,3vw,40px);justify-items:center;">
      <div>
        <img src="{photo}" alt="{name}" style="width:clamp(80px,8vw,120px);height:clamp(80px,8vw,120px);
            border-radius:50%;object-fit:cover;margin-bottom:12px;">
        <p style="font-weight:600;font-size:clamp(16px,1.8vw,20px);">{name}</p>
        <p style="color:var(--text-secondary);font-size:clamp(12px,1.2vw,16px);">{title}</p>
      </div>
    </div>
  </div>
</section>
```

## 9. Stats

```html
<section class="slide slide-stats">
  <div class="slide-inner">
    <p class="overline">{label}</p>
    <h1 style="font-size:clamp(28px,3.5vw,48px);font-weight:800;margin-bottom:40px;">{title}</h1>
    <div style="display:grid;grid-template-columns:repeat(3,1fr);gap:clamp(24px,3vw,48px);text-align:center;">
      <div class="stat-block">
        <p class="number">{value}</p>
        <p class="label">{description}</p>
      </div>
      <!-- repeat 2-4 -->
    </div>
  </div>
</section>
```

## 10. Quote

```html
<section class="slide slide-quote" style="text-align:center;">
  <div class="slide-inner" style="max-width:900px;">
    <p style="font-size:clamp(48px,6vw,80px);color:var(--accent);opacity:0.3;
        line-height:1;margin-bottom:-24px;">"</p>
    <blockquote style="font-size:clamp(24px,3vw,40px);font-weight:400;line-height:1.4;
        font-style:italic;margin-bottom:32px;">{quote}</blockquote>
    <p style="font-size:clamp(14px,1.5vw,18px);color:var(--text-secondary);">-- {author}, {title}</p>
  </div>
</section>
```

## 11. Code

```html
<section class="slide slide-code">
  <div class="slide-inner">
    <p class="overline">{label}</p>
    <h1 style="font-size:clamp(24px,3vw,40px);font-weight:800;margin-bottom:24px;">{title}</h1>
    <pre style="background:#1E1E2E;color:#CDD6F4;border-radius:12px;
        padding:clamp(20px,3vw,32px);overflow-x:auto;
        font-family:'JetBrains Mono',monospace;font-size:clamp(14px,1.5vw,20px);line-height:1.5;">
<code>{code}</code></pre>
    <p style="color:var(--text-muted);font-size:clamp(12px,1vw,14px);margin-top:12px;">{annotation}</p>
  </div>
</section>
```

Code block is **always dark** regardless of theme. Highlight keywords with `<span style="color:#89B4FA">`.

## 12. Comparison

```html
<section class="slide slide-comparison">
  <div class="slide-inner">
    <p class="overline">{label}</p>
    <h1 style="font-size:clamp(28px,3.5vw,48px);font-weight:800;margin-bottom:32px;">{title}</h1>
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:0;">
      <div class="card" style="border-radius:12px 0 0 12px;border-right:2px solid var(--accent);">
        <h2 style="color:var(--text-muted);font-size:clamp(14px,1.5vw,18px);
            font-weight:600;margin-bottom:16px;">{Before / Option A}</h2>
        <p style="line-height:1.6;">{content}</p>
      </div>
      <div class="card" style="border-radius:0 12px 12px 0;">
        <h2 style="color:var(--accent);font-size:clamp(14px,1.5vw,18px);
            font-weight:600;margin-bottom:16px;">{After / Option B}</h2>
        <p style="line-height:1.6;">{content}</p>
      </div>
    </div>
  </div>
</section>
```

## 13. Image Full

```html
<section class="slide slide-image" style="padding:0;position:relative;">
  <img src="{image.jpg}" alt="{desc}" style="width:100%;height:100%;object-fit:cover;
      position:absolute;inset:0;">
  <div style="position:absolute;inset:0;background:linear-gradient(transparent 40%,var(--bg-primary) 100%);
      display:flex;align-items:flex-end;padding:clamp(32px,5vw,80px);">
    <div>
      <h1 style="font-size:clamp(36px,4.5vw,64px);font-weight:800;color:#FFF;
          text-shadow:0 2px 8px rgba(0,0,0,0.5);">{title}</h1>
      <p style="font-size:clamp(16px,1.8vw,24px);color:rgba(255,255,255,0.8);margin-top:8px;">{caption}</p>
    </div>
  </div>
</section>
```

Image-only: remove the overlay div.

## 14. Closing/CTA

```html
<section class="slide slide-closing" style="text-align:center;">
  <div class="slide-inner">
    <h1 style="font-size:clamp(36px,4.5vw,72px);font-weight:800;margin-bottom:24px;">{message}</h1>
    <p style="font-size:clamp(18px,2vw,28px);color:var(--text-secondary);margin-bottom:48px;">{sub}</p>
    <div style="display:flex;gap:32px;justify-content:center;align-items:center;flex-wrap:wrap;">
      <div id="qr-{id}" style="width:160px;height:160px;background:var(--bg-card);
          border-radius:12px;display:flex;align-items:center;justify-content:center;"></div>
      <div style="text-align:left;">
        <p style="font-weight:600;margin-bottom:8px;">{name}</p>
        <p style="color:var(--text-secondary);">{email}</p>
        <p style="color:var(--text-secondary);">{social}</p>
      </div>
    </div>
  </div>
</section>
```

QR code JS (CDN: `qrcode-generator`):
```javascript
const qr = qrcode(0, 'M');
qr.addData('{url}');
qr.make();
document.getElementById('qr-{id}').innerHTML = qr.createSvgTag({ cellSize: 4, margin: 0 });
```

---

## UI Elements

### Progress Bar
```html
<div class="progress-bar" style="position:fixed;bottom:0;left:0;right:0;height:3px;
    background:var(--border);z-index:100;">
  <div class="progress-fill" style="height:100%;background:var(--accent);
      transition:width 0.3s ease;width:0%;"></div>
</div>
```

### Slide Counter
```html
<div class="slide-counter" style="position:fixed;bottom:12px;right:20px;font-size:12px;
    color:var(--text-muted);font-family:'JetBrains Mono',monospace;z-index:100;"></div>
```

### Speaker Notes Panel
```html
<div class="speaker-notes-panel" hidden style="position:fixed;bottom:0;left:0;right:0;
    max-height:30vh;overflow-y:auto;background:rgba(0,0,0,0.9);color:#F5F5F5;
    padding:20px 40px;font-size:16px;line-height:1.6;z-index:200;
    border-top:2px solid var(--accent);">
  <p class="notes-content"></p>
</div>
```

Add notes per slide: `<section class="slide" data-notes="Speaker notes here">`
