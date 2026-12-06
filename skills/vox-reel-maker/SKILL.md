---
name: vox-reel-maker
version: 1.1
description: "Create Vox-style animated reels with Claude using the @naometzger workflow: reference study → layered scenes → green-screen cutouts → nano banana images → audio-first editing → project manager pattern"
author: Hermes Agent (based on @naometzger X.com article)
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [motion-graphics, vox-style, reels, explainer-video, claude-code, fable, opus]
    category: creative
    related_skills: [claude-remotion-skill, anything2explainer, video-talkcraft]
---

## When to Use

- Creating **Vox-style short-form reels** (Instagram Reels, TikTok, YouTube Shorts) with layered collage aesthetic
- Building **explainer videos** with audio-first editing and layered parallax scenes
- Producing **hand-inked history shorts** (Opus 5.5, zero AI image gen, pure code pipeline)
- Making **UGC-style talking-head videos** with consistent AI creator face (free tools only)
- Building **faceless channel automation** with Remotion/GSAP/Three.js + ComfyUI assets
- Need **audio-first workflow** where cuts land perfectly on words/beats
- Want **deterministic, editable motion graphics** — pure code, no generative video models

**Do NOT use for:**
- Long-form documentaries (>5 min) — use anything2explainer
- Real-time interactive animations — use GSAP/Three.js directly
- 3D character animation — use Blender MCP + Three.js

---

# Vox Reel Maker — @naometzger Workflow Skill

**Source:** [@naometzger X.com article](https://x.com/naometzger/status/SNOWFLAKE_ID_PLACEHOLDER) — 154K views on last 2 reels, 600+ "how??" comments

**Tools:** Opus (primary), Fable (research-heavy), nano banana API (images), Manuscripter (paid accelerator)

---

## 🎯 What This Skill Produces

- **Vox-style short-form reels** (Instagram Reels, TikTok, YouTube Shorts)
- **Layered collage aesthetic**: background + subject + foreground + text + texture + grain
- **Audio-first editing**: cuts land perfectly on beats/words
- **Clean green-screen cutouts** for paper-collage look
- **Instagram safe-zone captions**

---

## 📋 The 10-Step Workflow

### Step 1: Study Your References First
```
Feed tutorials → "what have you learned you can actually use?"
Feed reference reels → analyze frame every 0.25s
Extract: font, color palette, animation timing, layer structure, grain/texture style
```
**Pro tip:** Check YouTube descriptions for shared After Effects project files — Claude can read AE files without opening After Effects.

### Step 2: Pick Your Own Story
**Rule:** Don't let AI pick the topic. You provide the story angle; AI executes the visual language.

### Step 3: Feed Real Sources → Fact-Check
- Primary sources: BBC articles, FBI documents, podcasts, academic papers
- Research agent (Fable excels here)
- Cross-check with Grok bot or independent verification

### Step 4: Use a 'Project Manager' Pattern
**Problem:** Single chat maxes out, loses context, ignores references.
**Solution:** Two-chat architecture:
- **Chat 1 (Project Manager):** You ↔ PM. PM tracks reference compliance, plans tasks, batches feedback.
- **Chat 2 (Builder):** PM ↔ Builder. Builder only receives clear, scoped tasks from PM.

### Step 5: Audio Before Visuals
**Why:** Cuts land perfectly on words/beats.
- Generate/record narration FIRST
- Get word-level timestamps (WhisperX, FireRed ASR, or manual)
- Build visual timeline AROUND audio

### Step 6: Plan Scenes in Layers
**Vox layer stack (bottom → top):**
1. Background (paper texture, solid color, subtle pattern)
2. Subject (main character/object — green screen cutout)
3. Foreground elements (props, overlays)
4. Text (headlines, labels, captions)
5. Texture overlay (paper grain, halftone dots)
6. Grain/film noise (subtle, animated)

**Parallax rule:** Each layer moves at slightly different speeds → depth illusion.

**Pro editors use 30–60 images per short.** Ask Claude for scene list → storyboard (one rough frame per scene).

### Step 7: Make the Images
- **Green screen rule:** Every person/object on **flat solid green background** (#00FF00) for clean cutouts
- Use **nano banana API** (Flux) — ~$0.11/image, $5 credit = ~45 images
- Claude writes prompts from references
- Batch generate in Claude Code

### Step 8: Start from Good, Not Perfect
- **First render: LOW QUALITY** (minutes, not 30+ mins)
- If you like a version: "Keep this version, only change [specific notes]"
- **Avoid:** Asking for changes that trigger full rebuilds (caused 9 versions in author's first reel)

### Step 9: Send All Notes at Once
- Watch full render, pause when something looks off
- **No timestamps needed** — just describe what you see
- **Batch all fixes in ONE message** → PM chat (not builder chat)
- PM converts notes → clear steps for builder
- Stuck on one scene? Screenshot it + reference → "What's different? What's missing?"

### Step 10: Render Final
- When all notes fixed → full quality render
- **Instagram safe zone:** Ask for captions/text in safe zone (center 90%)

---

## 🤖 Model Selection: Opus vs Fable

| Model | Best For | Usage Impact |
|-------|----------|--------------|
| **Opus** | Following steps precisely, building, editing | Low (5hr plan barely dented) |
| **Fable** | Research, reading references, complex analysis | High (35% weekly usage for 1 reel) |

**Strategy:** Start with Opus. Get flow down. Switch to Fable for research-heavy reels.

---

## 💰 Cost Breakdown (Author's Numbers)

| Item | Cost |
|------|------|
| Claude Code plan | $100/mo (5hr usage) |
| Nano banana images | ~$0.11 each (30 images ≈ $3) |
| Opus reel (Beethoven) | <5% of 5hr usage |
| Fable reel (Binance) | 35% of weekly usage, full day |
| Manuscripter (paid skill) | Accelerates — black/white look ready, color coming |

---

## 🎨 Vox Visual DNA (Extracted from References)

**Font:** Find the EXACT font in references — AI fonts cheapen the look
**Color palette:** Muted editorial tones, not saturated "AI colors"
**Animation:** Snappy, purposeful, not floaty
**Texture:** Paper grain + halftone dots + subtle film noise
**Composition:** Editorial layout principles (rule of thirds, clear hierarchy)

---

## 🔧 Required Tools & Setup

```bash
# Core
claude-code (Opus + Fable access)
ffmpeg (rendering)

# Image generation
nano banana API key (Flux) — load $5 credit

# Audio timing
whisperX or FireRed ASR (local CPU) for word-level timestamps

# Optional accelerator
manuscripter skill (naomimetzger.com/manuscripter)
```

---

## 📝 PM/Builder Prompt Templates

### Chat 1: Project Manager Prompt
```
You are the Project Manager for a Vox-style reel production.
Your job: track reference compliance, plan tasks, batch user feedback, 
delegate clear scoped tasks to the Builder (Chat 2).

References: [attach reference analysis doc]
Story: [user provides]
Audio: [user provides narration + timestamps]

Workflow:
1. User gives feedback → you batch it → create task list for Builder
2. Builder returns render → you verify against references → report to user
3. Repeat until user approves final render

Never let Builder see raw user feedback — only your clean task list.
```

### Chat 2: Builder Prompt
```
You are the Builder for a Vox-style reel.
You receive ONLY clear, scoped tasks from the Project Manager (Chat 1).
You have access to: reference analysis, storyboard, audio timestamps, 
generated images (green screen), Vox visual DNA doc.

Your output: Remotion/After Effects composition code or render instructions.
You do NOT decide creative direction — only execute PM's tasks.
```

---

## ⚡ Quick-Start Checklist

- [ ] Collect 3–5 Vox reference reels + 1–2 tutorials
- [ ] Run reference analysis (font, palette, timing, layers)
- [ ] Write your story/script (you, not AI)
- [ ] Gather primary sources (BBC, docs, podcasts)
- [ ] Record/generate narration → get word-level timestamps
- [ ] Set up PM + Builder chats (or use Manuscripter)
- [ ] Storyboard: list scenes → rough frame per scene
- [ ] Generate images (green screen, nano banana)
- [ ] Low-quality render v1 → review → batch notes → PM
- [ ] Iterate (v2, v3...) until approved
- [ ] Full-quality render + Instagram safe zone captions

---

## 🚨 Common Mistakes to Avoid

| Mistake | Fix |
|---------|-----|
| Letting AI pick story | You provide the angle |
| Skipping reference frame-by-frame analysis | Analyze every 0.25s |
| Visuals before audio | Audio FIRST, always |
| Flat single-layer images | 6-layer stack with parallax |
| Sending feedback one-by-one | Batch all notes per round |
| Asking for changes that trigger full rebuild | "Keep this version, only change X" |
| Using AI-default fonts | Extract exact font from references |
| Ignoring Instagram safe zones | Request safe-zone captions in final render |
| Using Fable for everything | Opus for building, Fable for research |

---

## 🔄 Alternative Workflows & Techniques

### AI LABS 4-Skill Workflow (from AI LABS video)
**Four modular skills prevent usage burn and generic output:**

| Skill | Purpose | Key Rule |
|-------|---------|----------|
| **Video Brief Skill** | Writes `VIDEO.md` plan before building | 3 modes: Detailed (many Qs), General Direction (few Qs), Auto (Claude decides) |
| **Banned Slop Patterns Skill** | Prevents "generic AI video" look | Lists patterns to avoid: tiny corner labels, fake timecodes, bad shot layouts, poor transitions |
| **Video Build Skill** | Writes motion graphics as code only (no rendering) | Templates, build scripts, strict rules, step-by-step process |
| **Fixer Agent + Review Skill** | Targeted fixes without full rebuilds | Sonnet-based fixer for small changes; browser-based review (plays code, not render); contact sheet for whole-video QA |

**Workflow:** `/video-brief` → VIDEO.md → clean session → Video Build Skill → Review Skill (browser viewer + contact sheet) → batch notes → Fixer Agent (Sonnet) for small edits → main model for big changes → Approve → Render final.

**Model settings:** Opus with High effort (Medium works but less polish). Fable for research only.

### Opus 5.5 Hand-Inked History Shorts (@fuckscales — 8M views / 12 shorts)
**Core philosophy:** Zero AI image/video generators. Every character, prop, set drawn in code (SVG → rasterize → FFmpeg). Original cast per story. Historical caricatures OK; no living persons or copied characters.

**5 Intake Questions (asked together upfront):**
1. Story? (true event / legend / "what if" / topic → pitch 5 ideas)
2. Length? (default 60–90s, or 10s test scene)
3. Voice? (upload VO / record script / captions only)
4. SFX pack uploaded?
5. Reference frames uploaded?

**3 Approval Gates (explicit yes each):**
1. **Script + 3 titles** — present-tense hook → who/what/change/twist → landing line. 3.5 words/sec (210 words/60s). Titles: "He [did X] for [Y]" or "How [someone] [outcome]."
2. **Visual design sheet** — cast, sets, locked palette
3. **Shot list + contact sheet** — one representative still per shot, in order

**Art Direction Spec:**
- **INK:** 1080px, 3–5px dip-pen lines, pressure swell, tapered ends, slight wobble. Warm sepia-black #170b08 main, translucent dark red #4d140a finest marks.
- **COLOUR:** Lock 4–5 base colours: one blue (cobalt/periwinkle), one skin (hot pink/salmon/orange-red), one pale cream/lilac, 1–2 accents. Flat fills.
- **CAST:** Silhouette + defining feature readable across room. Large lumpy heads, small centered features. Age/weight in outline.
- **FACES/HANDS:** 5+ heads per lead (neutral, blink, anger, smug/joy, shock ± grief/fear). Shock = lilac discs + pinprick pupils.
- **TEXTURE:** Ticks, dots, dash rows. Actual plaid/florals/brocade/medallions. Stone: broken course lines, branching cracks.
- **SETS/PROPS:** Sky/back/middle/foreground layers. Split light/shadow = two flat tones, hard diagonal edges.

**Shots & Acting:** Break script into clauses → one shot per clause. Cycle: close-up → wide → prop insert → reaction. Visible 2nd-char reaction in ≥25% shots. Change picture ~every 2.3s. Camera: pushes, drifts, parallax orbits. No hard cuts. Bridge locations: 4–6 frame zoom-whip.

**Captions:** Bold rounded yellow #ffe21a + dark outline, 1–3 words, lower middle, dim 3 frames → full brightness.

**Build Pipeline (Python-only):** SVG → rsvg-convert → Pillow/NumPy composite → FFmpeg (libx264 CRF 17). One ink function (Catmull–Rom, pressure modulation, tapered ends, wobble). NEVER use SVG stroke. Rig leads as jointed cut-outs at 2× on transparent layers. Per frame: pose joints → combine transforms + camera matrix → draw layers with affine transform. Depth layers at different rates for parallax. Finish frame → soften ink ~1px → unsharp pass (radius 5, 60%) → subtle drifting mottling → blur chroma > luminance, offset colour channels ~2px → gentle bloom, warmth, lifted deep-brown blacks, light vignette, fine luminance-only grain. Burn captions LAST. SFX: ~8 effects/10s, peak aligned to impact frame, under voice.

**Final Check:** Watch encoded video. Check: shimmering ink, repeated silhouettes, cropped gestures, exposed edges, obscured grins, drifting captions, mistimed sound. Side-by-side pixel comparison + honest match % + visible differences.

### @RealMarvelX 18-Repo AI Animation Studio Stack
**Expanded end-to-end pipeline from inspiration to production — 18 repos:**

| # | Stage | Repo | Purpose |
|---|-------|------|---------|
| **1** | Launch Films | `Huashu Motion` | AI-generated visuals + music for launch films |
| **2** | Explainers | `Anything2Explainer` | Topic → narrated explainer video |
| **3** | Product Demos | `OpenScreen` | Polished product demos & screen recordings |
| **4** | Cinematic | `OneTake` | **One continuous camera movement** videos |
| **5** | Style | `Lemo-Opuscar` | 99 cinematic film looks for your agent |
| **6** | VFX | `EffectCraft` | Open-source VFX toolkit |
| **7** | Motion | `GSAP` | Smooth animations, timelines |
| **8** | 3D | `Three.js` | Browser-based 3D scenes |
| **9** | 3D + Agent | `Blender MCP` | Connect AI agent → Blender |
| **10** | Assets | `ComfyUI` | AI image/video workflows |
| **11** | Video Engine | `HyperFrames` | HTML → rendered video |
| **12** | Code Video | `Remotion` + `Remotion Skills` | Programmatic React video |
| **13** | Export | `FFmpeg` | Final encoding |
| **14** | Design | `Impeccable` | Frontend design skills for visual polish |
| **15** | Design | `Taste Skill` | Intentional visual design decisions |
| **16** | Design | `Hallmark` | Distinctive, polished interfaces |
| **17** | Design | `Open Design` | Open-source AI design studio |

**Workflow:** `topic → script → visuals → motion → sound → final export`

**Key Insight:** Instead of asking AI to "generate random animations," give it **the tools to handle the entire production pipeline**.

**Assets Included:** 99 cinematic looks, 244 effects, 703 prompts.

### @RealMarvelX 18-Repo AI Animation Studio Stack (MAIL — Dec 2026)
**Expanded end-to-end pipeline from inspiration to production — 18 repos:**

| # | Stage | Repo | Purpose |
|---|-------|------|---------|
| **1** | Launch Films | `Huashu Motion` | AI-generated visuals + music for launch films |
| **2** | Explainers | `Anything2Explainer` | Topic → narrated explainer video |
| **3** | Product Demos | `OpenScreen` | Polished product demos & screen recordings |
| **4** | Cinematic | `OneTake` | **One continuous camera movement** videos |
| **5** | Style | `Lemo-Opuscar` | 99 cinematic film looks for your agent |
| **6** | VFX | `EffectCraft` | Open-source VFX toolkit |
| **7** | Motion | `GSAP` | Smooth animations, timelines |
| **8** | 3D | `Three.js` | Browser-based 3D scenes |
| **9** | 3D + Agent | `Blender MCP` | Connect AI agent → Blender |
| **10** | Assets | `ComfyUI` | AI image/video workflows |
| **11** | Video Engine | `HyperFrames` | HTML → rendered video |
| **12** | Code Video | `Remotion` + `Remotion Skills` | Programmatic React video |
| **13** | Export | `FFmpeg` | Final encoding |
| **14** | Design | `Impeccable` | Frontend design skills for visual polish |
| **15** | Design | `Taste Skill` | Intentional visual design decisions |
| **16** | Design | `Hallmark` | Distinctive, polished interfaces |
| **17** | Design | `Open Design` | Open-source AI design studio |

**Workflow:** `topic → script → visuals → motion → sound → final export`

**Key Insight:** Instead of asking AI to "generate random animations," give it **the tools to handle the entire production pipeline**.

**Assets Included:** 99 cinematic looks, 244 effects, 703 prompts.

### @Heatscales Free AI UGC Kit — 5-Step Free Pipeline
**Source:** @Heatscales X post / PDF Guide (Dec 2026) | **Tools:** 100% free (phone or PC) | **Style:** UGC talking-head with AI creator

**Core Philosophy:** AI "creator" talks to camera, shows product, feels like real person posting. Zero paid tools. Works on phone or PC.

**5-Step Pipeline:**

| Step | Tool/Action | Key Details |
|------|-------------|-------------|
| **1. Consistent AI Creator Face** | Gemini / Leonardo AI / Dreamina (free tiers) | Generate 4 images → pick **one** → reuse as reference for **every** video so face never changes |
| **2. UGC Script Formula** | Claude | Hook (2s) → Problem → What I tried → Result → Soft CTA. Casual, contractions, ≤55 words, 3 hook options |
| **3. Voice** | ElevenLabs (10k free/mo, non-commercial) / TTSMaker (commercial OK) | Voice direction: "telling a friend, relaxed, excited, short pauses, no announcer voice" |
| **4. Animate + Lip-sync** | **Free route:** There's An AI For That (theresanaiforthat.com) → Video Generator (Free mode) → 100 vids/day, commercial use tag. **Backups:** Google Flow, Kling, PixVerse. **Lip-sync from MP3:** Dreamina, Hedra, Magic Hour | Stacked fallback strategy — never blocked by one tool's queue/limits |
| **5. Edit in CapCut** | Free | Cut pauses >0.5s → word-highlighted captions (current word bright) → 2-3 product close-ups → 10% bg music → 1080×1920 |

**Copy-Paste Prompt Templates:**

**Image:** `Candid selfie photo of [age]-year-old [woman/man], [hair], casual [hoodie/tee], sitting in [bedroom/kitchen/car]. Soft window light, phone at arm's length, imperfect framing, real skin texture, looking into camera. Vertical 9:16. Not studio, not glossy.`

**Motion:** `The person talks to camera, small natural head movements, blinks, lifts product toward lens at end. Slight handheld shake. No camera cuts. Keep face identical to reference.`

**Script-style:** `SCENE: [place, lighting, mood]. A [age] [person] looks into phone camera. PERSON: "[one line]" [camera: slow push in]. They lift [product] and smile. CUT TO BLACK.`

**UGC Script Formula (to Claude):** `Write a 20 second UGC script for [product] aimed at [audience]. Structure: hook in first 2 seconds, the problem, what I tried, the result, a soft call to action. Use casual spoken language with contractions, no ad-speak, max 55 words. Give me 3 different hooks to choose from.`

**Voice Direction:** `Talk like you're telling a friend about something you just found. Relaxed, a little excited, short pauses, no announcer voice.`

**Motion Prompt (free route):** `The person in the image talks to the camera, small natural head movements, blinks, lifts product toward the lens at the end. Slight handheld phone shake. No camera cuts. Keep face identical to reference.`

**Script-Style Prompt:** `SCENE: [place, lighting, mood]. A [age] [person] looks into phone camera. PERSON: "[one line]" [camera: slow push in]. They lift [product] and smile. CUT TO BLACK.`

**Budget Strategy:**
- **$0:** Rotate free tools daily, batch on reset days
- **$10:** Upgrade **one** bottleneck (video credits OR voice)
- **$20:** Fix two weak spots OR watermark removal (makes UGC "look real")

**Compliance:** Enable AI-content label on TikTok/IG/YT/X. Never make unverified claims. Check tool terms (ElevenLabs free = non-commercial only).

**Hook Library (copy-paste):**
- Skincare: "I was skeptical about [product] until day 5." / "Nobody warns you about this when your skin gets [problem]."
- Fashion: "This [item] is under [price] and everyone asks where it's from." / "I wore the same [item] 5 ways, tell me which one wins."
- Food: "I found the easiest [dish] and it takes 10 minutes." / "This is the only [snack] I keep buying."
- Gadgets: "I bought this on a whim and now I use it every day." / "This [gadget] replaced three things on my desk."
- Fitness: "I did this for 14 days, here's what I noticed." / "The beginner mistake that stalls most people."

**Budget Advice (to Claude):** `I have about $10/$20 to spend this month. The free tools I use are [list]. Tell me which single upgrade would improve my AI UGC videos the most, and plan the videos I should batch while it's active.`

### stickman-video-director Dual Engine
**Two engines, one skill — choose per project:**

| | **A · Model Engine** | **B · Code Engine (FREE)** |
|---|---|---|
| **Runs on** | Video models (Google Flow, etc.) | Local code render — writes animation code, renders locally |
| **Cost** | Video model credits | Zero video model credits — uses Codex/Claude Code quota |
| **Best for** | Cinematic fluid motion | Stable characters, precise control, free |
| **Styles** | 7 cinematic styles | 7 code styles (Minimal Line Art, Cozy Storytelling, Survival Thriller, Historical Cartoon, Character Explainer, Dynamic Meme Animation, Pixel Theater) |

**Code Engine workflow:** Approve script + 20s preview → agent auto-handles assets, code, animation, captions, audio, local render. Thumbnail & Publishing Kit included.

---

## 📚 Reference Files (in `references/`)

- `vox-visual-dna.md` — extracted font, palette, timing, layer rules
- `reference-analysis-template.md` — how to analyze a reference reel
- `pm-builder-prompts.md` — full prompt templates for both chats
- `storyboard-template.md` — scene planning format
- `green-screen-guide.md` — nano banana prompting for clean cutouts
- `instagram-safe-zones.md` — dimensions and positioning
- `ugc-hook-library.md` — @Heatscales hook library, UGC prompt templates, budget advice
- `fuckscales-spec.md` — @fuckscales detailed art direction spec & Python build pipeline
- `realmarvelx-18-repo-stack.md` — @RealMarvelX 18-repo pipeline with quick-start by use case

---

## 🎬 Example: Beethoven Reel (Black & White)

**Reference:** Vox Beethoven explainer
**Look:** High-contrast B&W, paper texture, editorial typography
**Layers:** 6 (bg paper → subject → fg props → text → texture → grain)
**Images:** ~40 green-screen cutouts
**Time:** <1 hour first render, 9 versions total
**Cost:** <5% Opus usage, ~$4 images

---

*Skill version 1.0 — based on @naometzger's public workflow. Update as Manuscripter evolves.*