# Lifelong Athletics — Redesign & Repositioning Blueprint

> **Status:** blueprint / not yet built. Written 2026-12-04.
> **Backup before work:** tag `backup-pre-major-2026-12-04` (pushed to GitHub) + local bundle & zip
> in `C:\Users\Manu\Downloads\` and `C:\Users\Manu\claude lcal work\_backups\`.
> **Rollback:** `git reset --hard backup-pre-major-2026-12-04`
>
> Goal in one line: **stop looking like an AI template, and make the whole site say
> "we get you to actually stick with it."**

---

## 1. Why the current site "looks AI made"

This is worth naming precisely, because the fix isn't "add more design" — it's removing the
specific tells. Current site, diagnosed:

| Tell | Where | Why it reads as AI |
|---|---|---|
| Near-black + single glowing accent (gold `#c9a84c` / lime `#c5f135`) | `Layout.astro`, ACE pages | *The* default 2024–25 AI landing-page palette |
| Radial gradient glows behind heroes | hero, ACE hubs | Generated-looking "premium" shortcut |
| Film-grain overlay | `body::before` | Texture used in place of real content |
| Perfectly symmetric 3-card grids with `01 / 02 / 03` numerals | `#method`, `#who` | The single most recognizable AI layout |
| Typed-text animation in the H1 | `#hero` "Become a Life*[typed]*Athlete" | Gimmick, delays the message |
| Serif italic accent word in every heading | `h1 em` gold italic | A signature "AI luxury" move, used everywhere |
| Emoji icons | ACE tabs 📑📝🩺📋 | Placeholder energy |
| Abstract promises with no proof | "We design your behavior for longevity" | Says nothing falsifiable |
| **Zero real photos or video of Manu or clients** | entire site | **The biggest one.** No human evidence at all |

**The fix, in priority order:**
1. **Real media** (his 5 client training videos, real photos). Nothing de-AIs a site faster.
2. **Light, blue/white palette** with one confident blue — not a neon accent on black.
3. **Asymmetric, editorial layout** — break the 3-equal-cards reflex.
4. **Specific copy** — names, numbers, timeframes, real objections.
5. **Remove** the grain, the glows, the typed animation, the universal italic accent, the emoji.

---

## 2. Positioning — behaviour change first

### The locked idea (new emphasis)
> **Most programs don't fail because they're wrong. They fail because you can't keep doing them.**
> Lifelong Athletics is built around **adherence**: we design training, food and sleep around your
> real life — and when it doesn't click, **we change the plan, not you.**

### The differentiator, stated plainly
This is the line from the brief that the whole site should hang on:

> ## "If it doesn't click, we change it."
> Not more discipline. A different plan.
> **Adherence is our job, not yours.**

That is a genuinely uncommon promise in fitness marketing — almost everyone implicitly blames the
client ("stay consistent!", "no excuses"). Inverting it is the brand.

### Supporting messages
- **Transformation** = the outcome (stronger, pain-free, leaner, sleeping, digesting well).
- **Adherence** = the method (the thing we actually sell).
- **Education** = why it lasts — you learn the *why*, so you eventually don't need us.
- Keep the existing **"not-for-profit school, not a trainer-for-hire"** ethos (NOLS / Isha model).
  It now sits *under* the adherence promise rather than being the headline.

### Tagline candidates (pick one)
1. **Train for life. Built to stick.**
2. **The plan that changes until it fits.**
3. **Transformation that holds.**

### Homepage H1 candidates (replace the typed animation)
- **"You don't need more discipline. You need a plan that fits."**
- **"Strong, pain-free, and still doing it in a year."**
- **"We change the plan until it sticks."**

---

## 3. The five pillars

Given pillars: Behaviour Change · Gut Health · Pain-Free Movement & Strength · Nutrition · Sleep.

**Important structural idea: these are NOT five equal cards.** Behaviour Change is the *engine*;
the other four are the *domains* it drives. Showing that hierarchy (one wide card + four) both
communicates the brand and breaks the AI 3/5-card grid.

```
            ┌──────────────────────────────────────────────┐
            │  01  BEHAVIOUR CHANGE  — the engine          │
            │  "If it doesn't click, we change it."        │
            └──────────────────────────────────────────────┘
                 ↓ drives ↓
  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐
  │ 02 MOVEMENT│ │03 NUTRITION│ │ 04 GUT     │ │ 05 SLEEP   │
  │ & STRENGTH │ │            │ │ HEALTH     │ │            │
  └────────────┘ └────────────┘ └────────────┘ └────────────┘
```

| # | Pillar | Promise (one line) | What's actually in it |
|---|---|---|---|
| 01 | **Behaviour Change** | *"If it doesn't click, we change it."* | Habit design, friction removal, minimum-viable sessions, identity, relapse planning, weekly check-ins that adjust the plan |
| 02 | **Pain-Free Movement & Strength** | *"Move without fear — then get strong."* | Assessment → mobility/stability → progressive strength. Post-physio, back/knee/shoulder confidence |
| 03 | **Nutrition** | *"Food you can keep eating."* | Protein-forward, India-relevant, practical; no elimination theatre |
| 04 | **Gut Health** | *"Digestion you stop thinking about."* | Fibre & diversity, symptom triage, food reactions, inflammation |
| 05 | **Sleep** | *"The lever nobody trains."* | Sleep as the multiplier on recovery, hunger, mood — and on adherence itself |

### These pillars are already backed by real content (big advantage)
The site is not starting from zero — existing pages map straight onto the pillars:

- **Gut Health** → `/exam-prep/gut-barrier`, `gut-barrier-timeline`, `food-reactions`,
  `inflammation-guide`, blog `inflammation-types`
- **Movement & Strength** → blog `how-muscles-grow`, `tendon-strength-science`,
  `gym-mistakes-wrecking-joints`, `movement-assessment-explained`, `smart-program-design`,
  `strength-training-longevity`, `/exam-prep/muscle-structure`, `flexibility-assessments`
- **Nutrition** → blog `high-protein-indian-vegetarian-meals`, `fat-myth`,
  `/blog/hormones-obesity`, `beginner-nutrition-toolkit`
- **Behaviour Change** → *thin — this is the gap to fill.* Needs 2–3 cornerstone articles
  (see §8).
- **Sleep** → *empty — needs its first article.*

So each pillar page can ship with real supporting articles on day one, which is both credible and
good SEO (hub-and-spoke internal linking).

---

## 4. Visual identity — blue & white

### 4a. Typography (reuse the owner's own validated taste)
The `the-message-that-never-arrived.html` / hormones page uses a system that reads editorial and
human, not generated. **Adopt it site-wide, recoloured:**

```
--font-display : 'Bricolage Grotesque'  — headings, 700/800, tight letter-spacing (-0.02em)
--font-body    : 'Newsreader'           — body serif, ~19px, line-height 1.65
--font-mono    : 'Space Mono'           — eyebrows, labels, data, stamps (uppercase, 0.2em tracking)
```
- **Retire** Cormorant Garamond + the universal gold-italic accent word.
- Emphasis device instead: a **highlight underlay** on one phrase
  (`background: linear-gradient(transparent 62%, rgba(blue,.35) 62%)`) — distinctive, not AI-ish.

### 4b. Colour tokens (blue & white)
Deliberately **not** `#3b82f6` (Tailwind blue-500) — that specific blue is itself an AI tell.

```css
/* Base */
--paper        : #FFFFFF;   /* page background */
--paper-2      : #F4F7FA;   /* alternating sections, cards */
--ink          : #0E2338;   /* headings + body text (deep navy, never pure black) */
--ink-soft     : #5A6B7D;   /* muted text, captions */
--line         : #DCE4EC;   /* borders, rules */

/* Brand */
--blue         : #1457B8;   /* primary — links, buttons, key accents */
--blue-deep    : #0B2744;   /* dark sections, footer, video overlays */
--blue-wash    : #E8F0FB;   /* tints, highlight underlay, active states */

/* Signal (use sparingly, for progress/success/data only) */
--go           : #0E9F8A;   /* "it's working" — progress, checkmarks, improvement */
--flag         : #D9534F;   /* warnings, myth-busting, "stop" */
```

**Usage discipline (this is what keeps it from looking generated):**
- White/`--paper-2` for 90% of surface area. Blue is for *meaning*, not decoration.
- **Dark sections are `--blue-deep`**, used 2–3 times max (hero or video band, pull-quote, footer) —
  gives contrast rhythm without going back to a dark site.
- **No gradients** except the text-highlight underlay. **No glows. No grain.**
- Borders and hairlines do the structural work, not shadows.
- One accent colour per section maximum.

### 4c. Layout principles
- **Asymmetry:** 7/5 and 8/4 splits instead of centred 1/3 + 1/3 + 1/3.
- **Real rules:** 1px `--line` dividers between sections (like the hormones page) instead of
  glowing card borders.
- **Mono eyebrows:** `01 — THE PROBLEM` in Space Mono, uppercase, letter-spaced.
- **Numbers big and typographic**, not in circles.
- **Max-width 820px for prose**, 1040–1100px for grids/media.
- Rounded corners: modest (`12–16px`), not pill-shaped everything.

---

## 5. The five client training videos

The highest-leverage asset in this whole redesign. Plan:

### 5a. Where they go
1. **Hero** — one 8–12s muted loop of Manu coaching, as the background or a 5/12-width panel beside
   the H1. Instantly proves a real human trains real people.
2. **"Real sessions" band** (`--blue-deep` section) — all 5 as a horizontal scroll/grid of
   click-to-play cards, each captioned with what's actually happening
   ("Teaching a hinge to a client 6 weeks post-physio" > "Training session").
3. **Pillar pages** — drop the relevant clip onto Movement & Strength, and any other it fits.
4. **Replaces** the current SVG persona illustrations in `#who` — real footage of each client type.

### 5b. Technical spec
- Store in **`public/video/`**, served at `/video/<name>.mp4`.
- Encode **two** files per clip + a poster frame:
```powershell
ffmpeg -i input.mov -vf "scale=-2:720" -c:v libx264 -crf 26 -preset slow -an -movflags +faststart out.mp4
```
```powershell
ffmpeg -i input.mov -vf "scale=-2:720" -c:v libvpx-vp9 -crf 34 -b:v 0 -an out.webm
```
```powershell
ffmpeg -i input.mov -ss 00:00:01 -frames:v 1 -vf "scale=-2:720" poster.jpg
```
- **Target ≤ 2.5 MB** for the hero loop, ≤ 5 MB for the others. Strip audio (`-an`) on loops.
- Markup: `<video muted loop autoplay playsinline preload="metadata" poster="…">` for the hero
  loop; **`preload="none"` + click-to-play** for the band (never autoplay 5 videos).
- Respect `prefers-reduced-motion`: show the poster instead of autoplaying.
- Repo is already ~69 MB; 5 compressed clips (~15 MB total) is acceptable to commit. If they come
  out large or more are added later, move to external hosting (Cloudflare Stream / unlisted YouTube)
  rather than bloating git.

### 5c. Needed from the owner
- **Folder path** to the 5 source files.
- **Orientation** — portrait (reel) or landscape? Changes the layout plan.
- **⚠ Client consent** to appear on a public website. Real identifiable people need a yes.
  Where there isn't one: frame from behind/below the face, or use that clip only as a
  hands/barbell detail shot.

---

## 6. Site architecture (after redesign)

```
/                       Homepage — adherence promise, 5 pillars, real video, proof, apply
/how-it-works           ⭐ NEW — the adherence system in detail (the conversion page)
/pillars/behaviour-change   ⭐ NEW ┐
/pillars/movement-strength  ⭐ NEW │ 5 hub pages, each linking its existing articles
/pillars/nutrition          ⭐ NEW │ (hub-and-spoke SEO)
/pillars/gut-health         ⭐ NEW │
/pillars/sleep              ⭐ NEW ┘
/blog                   Education — unchanged structure, recoloured
/exam-prep              Exam Prep — unchanged structure, recoloured landing
/ace-prep               ACE-CPT chapters — see scope note below
/adventure-trips        (nav link exists, page still to build)
```

### ⚠ Scope note: the ACE pages (important decision)
There are **~32 self-contained ACE files** (`chapter-1..15,17` hubs + guides), each with its own
inline lime-on-black CSS, plus 6 embedded toolkit pages in their author's dark palette.
**Recommendation: leave them dark for now.**
- They are *study tools*, not marketing. A dark "app" area behind a light marketing site is a
  normal, defensible pattern (and easier on the eyes for long study sessions).
- Recolouring them is a 30+ file mechanical churn with real risk of breaking quizzes, for little
  conversion gain.
- Do the **marketing surface** first (Layout/nav/footer, homepage, pillar pages, blog, exam-prep
  landing). Revisit the ACE theme later as its own project if it still bothers you.

---

## 7. Homepage wireframe (section by section)

Replacing the current hero → who → services → method → testimonials → about → apply.

| # | Section | Content |
|---|---|---|
| 1 | **Hero** (`--paper`, asymmetric 7/5) | Mono eyebrow `LIFELONG ATHLETICS`. H1: *"You don't need more discipline. You need a plan that fits."* Sub: one sentence on adherence. Two CTAs: **Apply for coaching** / **Start learning free**. Right panel: **muted client-training video loop**. No typed animation. |
| 2 | **The problem** (`--paper-2`) | Short, honest: people quit not from laziness but because the plan ignored their life. 3 hard-hitting lines, no cards. Could reuse the hormones page's "message that never arrived" device — a plan that never fit. |
| 3 | **The promise** (`--blue-deep`, full-bleed) | The big statement: **"If it doesn't click, we change it."** / "Adherence is our job, not yours." Large type, nothing else. This is the page's emotional centre. |
| 4 | **The five pillars** (`--paper`) | The 1-wide + 4 layout from §3. Behaviour Change as the engine; 4 domains beneath. Each links to its pillar page. |
| 5 | **How it works** (`--paper-2`) | 3–4 real steps of the adherence loop: Assess → Design around your week → Weekly check-in → **Change the plan if it didn't click**. Make step 4 visually the hero of the diagram — it's the differentiator. Links to `/how-it-works`. |
| 6 | **Real sessions** (`--blue-deep`) | The 5 client videos, click-to-play, each with a specific caption. |
| 7 | **Who it's for** (`--paper`) | Keep the 3 personas (Beginner / Momentum Seeker / Vulnerable) — they're good and specific — but re-skin with **real footage/photos** instead of SVG illustrations, and asymmetric cards. |
| 8 | **Proof** (`--paper-2`) | Testimonials **with first names + context + ideally a photo**. If real ones aren't available yet, cut the section rather than ship generic quotes — fake-sounding praise is a major AI tell. |
| 9 | **Coach** (`--paper`) | Manu: real photo, ACE-CPT credential, the "teaches the why" angle, and the "we want you to not need us" line. |
| 10 | **Education teaser** (`--paper-2`) | 3 latest articles — proves the free-value claim and feeds SEO. |
| 11 | **Apply** (`--blue-deep`) | Keep the existing `formsubmit.co` form. Reframe the heading around transformation + adherence. Set expectations: what happens after applying. |

---

## 8. Content gaps to fill (behaviour change + sleep)

The two newest pillars have no supporting articles. Cornerstone pieces to write
(original copy, same playbook as `AGENT_HANDOVER.md §10`):

1. **"Why you can't stick to a workout — and how to fix it"** → Behaviour Change cornerstone.
   Low SEO competition, perfectly on-brand, funnels to coaching.
2. **"Minimum effective dose: the smallest workout that still works"** → Behaviour Change.
3. **"Sleep is a training variable"** → Sleep cornerstone.
4. **"How we change the plan when it isn't working"** → the method, told through anonymised
   real examples. This doubles as the `/how-it-works` page's spine.

---

## 9. Build phases (safe order)

Work on a **branch** (`redesign/blue-white`), not `main`, so the live site stays up until approved.

| Phase | Work | Risk |
|---|---|---|
| **0** | Branch + backups | ✅ done |
| **1** | Design tokens + `Layout.astro` + `Nav` + `Footer` → blue/white; fonts swapped; remove grain/glows | Medium — touches every page |
| **2** | Homepage rebuild (§7) with placeholder media | Low — one file |
| **3** | `/how-it-works` + 5 pillar pages with existing-article links | Low — new files |
| **4** | Recolour `/blog` + `/exam-prep` landings and the blog article template | Medium |
| **5** | Videos + real photos + real testimonials wired in | Low |
| **6** | *(optional, separate project)* ACE hubs/guides recolour | High churn |

After each phase: `npx astro build` → check desktop **and** 375px mobile for horizontal overflow →
commit. Merge to `main` only when the owner approves the look.

---

## 10. Decisions needed from the owner

1. **Palette direction** — confirmed **white/light base + `#1457B8` blue + navy dark bands**?
   (The alternative is a dark navy site with blue accents — keeps the "premium" feel but stays
   closer to the current look. Blueprint assumes **light**.)
2. **Tagline + H1** — pick from §2.
3. **Videos** — folder path, orientation, and client consent (§5c).
4. **Testimonials** — do real ones with names/photos exist? If not, we cut the section.
5. **ACE pages** — agree to leave them dark for now (§6)?
6. **"Not-for-profit" framing** — keep it as supporting ethos under the adherence headline (assumed),
   or still front and centre?

---

*Blueprint only — no code changed. Nothing ships until the owner approves the direction.*
