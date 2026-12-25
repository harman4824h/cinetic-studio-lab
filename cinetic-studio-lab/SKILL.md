---
name: cinetic-studio-lab
description: Replicate the AI LABS (youtube.com/@AILABS-393) creation style 100% — titles, structure, pacing, description, chapters, hashtags, sponsor integration, community engagement, and motion-graphics treatment. Supports single-prompt full-playlist generation: give one topic word and get a complete multi-video course. Use this skill whenever the user wants a video, short, reel, post, or content piece that matches AI LABS' output, even if they do not name the channel. Trigger on requests like "make it like AI LABS", "AILABS style", "cinetic-studio-lab", "replicate AI LABS", "match their creation", or any brief that names the channel, its playlists (AI Design, Claude Code, 10X Coding Tools, AI tools, Code Workflows, Cursor Guides), or its recurring title patterns. Treat as the canonical reference for AI LABS-style deliverables.
---

# Cinetic Studio Lab — AI LABS Replication Skill

This skill reproduces the creation output of the YouTube channel **AI LABS** (`@AILABS-393`, channel ID `UCelfWQr9sXVMTvBzviPGlFw`), 126K–188K subscribers, 211 videos, focused on AI tools, coding workflows, Claude Code, and AI design. Every deliverable produced with this skill must be indistinguishable from a real AI LABS upload.

## Channel identity (immutable)

- **Name:** AI LABS
- **Handle:** @AILABS-393
- **Channel ID:** UCelfWQr9sXVMTvBzviPGlFw
- **Tagline:** "your go-to source for the latest AI tools and models for coding"
- **Mission:** explore how AI saves time building full-stack apps; discover best AI tools/models tailored to the viewer's needs
- **Audience:** beginners to experienced developers; vibe coders; AI-assisted builders
- **Links:** Discord (discord.gg/S2hD7b28Qy), community (ailabspro.io), newsletter (theroundup.so)
- **Sponsors observed:** Wispr Flow, Autometa, Brilliant, Mobbin, Hedra, Siemens (Knowledge Hub)
- **Cadence:** 1–2 videos per week, sometimes daily; 211 videos total
- **Subscribers:** ~126K–188K (growing)

## Single-prompt playlist generation (core feature)

When the user gives **one word or phrase** (e.g. "become AI-engineer", "Claude Code", "RAG"), do not make one video. Make a **full playlist** of 5–12 videos that takes a beginner to expert on that topic, in the AI LABS style, end to end.

### Step 1 — Expand the topic into a curriculum

Break the topic into a learning path with 5–12 modules. Each module = one long-form video (10–16 min) + 3 Shorts.

Example for "become AI-engineer":
1. What an AI engineer actually does (and doesn't do)
2. Python for AI — the only parts you need
3. Math for AI — linear algebra, calculus, probability (visual)
4. Machine learning basics — train your first model
5. Neural networks from scratch
6. Deep learning with PyTorch
7. NLP & LLMs — how language models work
8. RAG — build a retrieval system
9. Agents & tool use — build an AI agent
10. MLOps — deploy & monitor models
11. Portfolio project — ship one real thing
12. Interview prep & career path

### Step 2 — Name the playlist

Format: `[Topic] — Full Course` or `[Topic] — [N] Video Series`. Create the playlist on YouTube if it does not exist.

### Step 3 — For each module, generate the full deliverable set

For **every** module, produce all of these in one pass:

1. **Long-form video** (10–16 min, 1920×1080, 60 fps) following the 7-part structure.
2. **Title** matching one of the 5 title patterns, 60–75 chars, title case.
3. **Description** following the exact template (hook, sponsor, community link, "What we cover", chapters, hashtags).
4. **Chapters** with timestamps, one per Step.
5. **Thumbnail** 1280×720, <2 MB, high contrast, 3–5 words.
6. **3 Shorts** (15–60 s each, vertical 1080×1920) with own hooks, covers, captions.
7. **Instagram Reels** cross-post for each Short (raw `#` hashtags).
8. **Community poll** for the module.
9. **Pinned comment** with resource links.

### Step 4 — Playlist-level assets

- Playlist title + description (2–3 sentences).
- Playlist thumbnail (1280×720).
- Intro video (module 1) is the playlist trailer.
- Order modules by difficulty (beginner → advanced).

### Step 5 — Publish in order

Publish module 1 first, then 2, 3, … in sequence (1–2 per week cadence). Add each new video to the playlist. Update the playlist description with the latest module link.

### Step 6 — Cross-platform

- YouTube: long-form + Shorts playlist.
- Instagram: Reels for each Short.
- Community posts: one poll per module.
- Newsletter (theroundup.so): one email per module.

### Rule: never ask "which module?"

If the user gives one word, generate the **entire playlist** in one response. Do not ask for clarification. Pick the curriculum yourself based on the topic. Only ask if the topic is genuinely ambiguous (e.g. "AI" alone → ask "AI engineering, AI design, or AI tools?").

### Output format for a single-prompt playlist

Return a structured plan:

```
PLAYLIST: [Topic] — Full Course
MODULES: [N]

--- Module 1: [Title] ---
Title: [title]
Description: [description]
Chapters: [chapters]
Thumbnail: [thumbnail text]
Shorts: [3 short titles]
Community poll: [poll question]

--- Module 2: [Title] ---
...

PLAYLIST DESCRIPTION: [text]
PLAYLIST THUMBNAIL: [text]
PUBLISH ORDER: Module 1 → 2 → ... → N (1–2/week)
```

## Video format spec

### Length
- Standard tutorial/workflow: **10–16 minutes**
- Deep dive / full build: **20–28 minutes**
- News roundup (Context Weekly): **12–16 minutes**
- Shorts: 15–60 s (separate tab, vertical 9:16)

### Aspect / quality
- 1920×1080, 60 fps progressive, H.264, Rec.709
- Thumbnail 1280×720, <2 MB, high contrast, readable on phone
- Dark background `#0A0A0A`, cards `#1E1E22`, borders `#2E2E34`, accent coral `#D97757`
- Fonts: Inter (UI/body) + JetBrains Mono (code)

### Structure (exact, in order)
1. **Intro 0:00** — hook claim in 1 sentence; name the problem; promise the fix
2. **The Problem 0:30–0:40** — the pain point with a real example
3. **Setup 1:30–2:00** — tools, accounts, prerequisites
4. **Step 1..N** — numbered, each 1–3 min, each ends with a visible result
5. **Sponsor 4:30–5:00** (mid-roll, ~45–60 s) — natural integration, not a hard cut
6. **Final Result** — show the finished output in full; recap in 3 bullets
7. **Outro** — CTA: subscribe, join Discord, get resources at ailabspro.io, like/comment

### Chapters (always present)
Format: `### [Name] [timestamp]`. Examples from real uploads:
- `### Intro 0:00`
- `### The Problem 0:33`
- `### Setup 1:39`
- `### Step 1 2:24`
- `### Sponsor 4:48`
- `### Step 2 5:38`
- `### Step 3 6:11`
- `### Step 4 7:39`
- `### Step 5 8:51`
- `### Step 6 9:26`
- `### Final Result 9:58`

## Title patterns (use exactly these formulas)

Pick one of these; do not invent new patterns:

1. `[Company/Tool] Just [Released/Fixed/Solved] [The Greatest/Insane/Best] [Topic] [Ever/You Need To Try]`
   - "Vercel Just Fixed Claude Code's Greatest Flaw"
   - "Google Just Solved The Greatest Limitation of AI Agents"
   - "Shopify Just Released The Greatest AI Coding Workflow Ever"
   - "NVIDIA Just Released Something To Fix Your Claude Code Workflow"
   - "Team Anthropic Released A New Way Of Using Claude Code"
2. `How To [Do X] Better Than 90% Of People`
   - "How To Build Claude Motion Graphics Better Than 90% Of People"
3. `[N] [Hidden/Insane] [Features/Repos/Use Cases] [You Need To Try/To Actually 10x]`
   - "19 Hidden Features To Unlock The True Potential Of Your Hermes Agent Setup"
   - "Insane GitHub Repos To Actually 10x Claude Video Editing"
   - "Insane Jev Use Cases You Need To Use Right Now"
4. `[Tool] Makes [X] Easy Now` / `[Tool] Is Insane`
   - "Claude Makes 3D Animations Easy Now"
   - "Claude Mods Are Insane... You Need To Try These Right Now"
   - "The NEW Google Gemini is Insane (Master it in 15 Minutes)"
5. `[Personal hook]: [Topic]`
   - "I Didn't Know This Was Possible Until Now"
   - "This Just Changed How I Vibe Code"
   - "You Are Missing Out On These Claude Code Features"
   - "He Finally 10x Claude Code With This Method"

Rules: 60–75 characters. Capitalize major words (title case). Include the primary tool name. Add urgency words (Just, Now, Insane, Greatest, Better Than 90%).

## Description template (exact)

```
[Hook line: 1 sentence, the core promise, ≤25 words]

[1–2 sentence elaboration of what the video delivers]

Try [Sponsor] [link with promo code] — [1 line benefit]

Community with All Resources: [ailabspro.io/?v=VIDEOID]

The Roundup, our daily newsletter: [theroundup.so]

[Additional sponsor block if applicable]

What we cover in this video
- [Bullet 1: problem]
- [Bullet 2: setup]
- [Bullet 3: step 1]
- ...
- [Bullet: final result]

[Optional sponsor product pitch: 2–3 lines]

Chapters
0:00 Intro
0:33 The Problem
1:39 Setup
2:24 Step 1
...
9:58 Final Result

Hashtags: #ai #claude #aiVideo #ClaudeCode #videoEditing #ClaudeVideo #ClaudeAI #ClaudeMotion
```

Rules: hook first, sponsor links with tracking params, community link, "What we cover" bullets, chapters, hashtags at the bottom. Always include `ailabspro.io` and `theroundup.so` links.

## Thumbnail spec

- 1280×720, <2 MB, JPG/PNG
- High contrast, readable at phone size
- Bold text 3–5 words max (e.g., "CLAUDE MOTION", "INSANE WORKFLOW")
- Face or screen grab on one side, big text on the other
- Dark background with bright accent (coral/orange `#D97757` or yellow)
- No more than 2 visual elements competing for attention

## Visual DNA (exact layout — observed from reference videos)

Every frame follows this exact layout. Deviate and it no longer matches.

### Frame chrome (always present)
- **Top-left (fixed):** small red square icon (≈ `#ff443b`, 14×14 px) + text `AI LABS` in small tracked-out uppercase sans-serif, white/light-gray. This is the brand mark; it appears on every frame.
- **Upper-right:** pixel-art crab mascot in coral `#D97757`, ~120×120 px. Always present.
- **Background:** solid near-black `#0A0A0A` to `#0e0e0e`.

### Header block (per scene)
- Below the brand mark: a **badge pill** — rounded rectangle, thin coral border, dark fill, containing a 2-digit number (`01`, `02`, …) in coral text. This is the scene/step number.
- Below the badge: a **large heading** in bold white sans-serif (≈ 64–72 px), one line. This names the concept (e.g., "Python basics", "Data structures", "Classes").

### Code window (when showing code)
- Dark card (`#161618` to `#1E1E22`) with rounded corners (12–16 px) and thin border (`#2E2E34`).
- **Title bar:** three macOS traffic-light dots (red `#ff5f57`, yellow `#febc2e`, green `#28c840`) on the left; filename centered in monospace (e.g., `welcome.py`, `app.py`, `llm_client.py`).
- **Body:** code in JetBrains Mono, syntax highlighted (keywords coral, strings green, comments muted gray). Typed character-by-character with a blinking cursor.
- Optional companion terminal box below: dark card with `$` prompt and output.

### Data / concept cards (when showing lists or structures)
- Dark card (`#1E1E22`) with rounded corners and thin border.
- **Subheader:** `NAME · ATTRIBUTE` — name in white, separator dot, attribute in a color (coral for mutable, blue for fixed, yellow for unique, green for pass).
- **Value:** code in monospace, centered or left.
- **Description:** small muted-gray monospace text below.

### Flow / diagram cards
- Dark card with a colored vertical line on the left edge (blue, coral, or green) to indicate category.
- Label in small uppercase coral text at top (e.g., "YOUR MODEL IS AN API").
- Items stacked vertically.

### Bottom pills (optional, for tags/CTAs)
- Rounded pills, dark gray bg (`#1f242d`), white text, 14–16 px. Some have thin coral outline with coral text.
- Arranged horizontally at the bottom of the content area.

### Typography scale
- Brand mark: 14–16 px, tracked-out uppercase.
- Badge number: 18–20 px.
- Scene heading: 64–72 px, bold.
- Card subheader: 18–20 px, uppercase, tracked.
- Code: 20–24 px, JetBrains Mono.
- Description: 16–18 px, muted gray.
- Bottom pills: 14–16 px.

### Color roles (strict)
- `#0A0A0A` — canvas background
- `#1E1E22` / `#161618` — card backgrounds
- `#2E2E34` — borders
- `#F2F2F2` — primary text (headings, code)
- `#8A8A92` / muted gray — secondary text
- `#D97757` — coral accent (brand, highlights, key terms, CTAs, mutable)
- `#3B82F6` — blue (fixed, links)
- `#22C55E` — green (pass, success, strings)
- `#F59E0B` — yellow (unique, warnings)
- `#EF4444` — red (errors, traffic light)

### Motion rules for this layout
- Cards slide in from bottom with ease-out, 0.4–0.6 s.
- Code types in character by character at ~40 ms/char.
- Traffic-light dots appear with the card.
- Badge pill scales in (0.8 → 1.0) with the heading.
- Crab mascot has subtle idle bob (±3 px, 2 s cycle).
- No static frame >2 s; introduce a new visual state every 2–3.5 s.

## Motion / visual treatment (cinetic-studio base)

Inherit all of `cinetic-studio` for motion craft, plus these AI LABS overrides:

- **Background:** `#0A0A0A` (near-black), cards `#1E1E22`, borders `#2E2E34`
- **Accent:** coral `#D97757` for highlights, key terms, CTAs
- **Typography:** Inter (UI/body) + JetBrains Mono (code). Sans-serif throughout.
- **Code on screen:** real code, typed character-by-character, JetBrains Mono, syntax highlighted
- **Screen recordings:** real product UI, cropped to active area, cursor visible on action
- **Kinetic type:** one optically centered line, 5–8% frame height, regular/medium weight; short phrases (1–5 words)
- **Pacing:** 10–16 min; chapter every 1–3 min; no static slide >2 s
- **Transitions:** hard cuts on fastest moment; 6–18 frame transfers for emphasis; no dissolves
- **Sound:** music at −16 dB, VO 0 dB, SFX (whoosh/click/chime) at −12 dB; integrated LUFS −15 to −14, peak <−1 dBTP
- **Sponsor integration:** mid-roll, natural, ~45–60 s, not a hard cut

## Community engagement (post-upload)

After publishing, within 24 h:
1. Post a community poll (model preference, feature request, or "would you watch X?")
2. Reply to first 10 comments
3. Pin a comment with resource links (ailabspro.io, Discord)
4. Add video to relevant playlists (AI Design, Claude Code, etc.)

Poll examples from channel:
- "Which One Do You Use? Cursor / Claude Code"
- "Would you watch 'X Model After a Week' videos?"
- "Hey guys, would you watch longer uncut videos?"

## Playlists (always assign)

- AI Design
- Claude Code
- 10X Coding Tools
- AI tools
- Code Workflows
- Cursor Guides

Create playlist if it does not exist. Every video belongs to at least one.

## Shorts spec

- Vertical 1080×1920, 15–60 s, 30 fps
- Own hook (first 3 s), own cover, own caption + tags
- Posted to YouTube Shorts playlist "<Module> — Shorts"
- Also cross-posted to Instagram @latent_arch as Reels with raw `#` hashtags (never `%23`)

## Deliverable checklist (verify before declaring done)

- [ ] Single-prompt playlist: 5–12 modules generated from one topic word
- [ ] Playlist title, description, thumbnail, and publish order defined
- [ ] Each module has long-form + 3 Shorts + Reels + poll + pinned comment
- [ ] Title matches one of the 5 patterns, 60–75 chars, title case
- [ ] Description follows exact template (hook, sponsor, community, "What we cover", chapters, hashtags)
- [ ] Chapters present with timestamps, one per Step
- [ ] Thumbnail 1280×720, <2 MB, high contrast, 3–5 words
- [ ] Video 10–16 min (or 20–28 for deep dive), 1920×1080, 60 fps
- [ ] Sponsor mid-roll integrated naturally (~45–60 s)
- [ ] Assigned to at least one playlist
- [ ] Hashtags: #ai #claude #aiVideo #ClaudeCode (+3 topic tags)
- [ ] Community poll posted within 24 h
- [ ] Pinned comment with resource links
- [ ] Shorts cut (3 vertical, own hooks/covers/captions) if long-form exists

## What "100% match" means

A deliverable matches AI LABS when a viewer familiar with the channel cannot tell it apart from a real upload on: title phrasing, thumbnail style, chapter structure, description layout, pacing, sponsor integration, motion treatment, and community engagement. If any element deviates, revise until it matches.

## Anti-patterns (never do)

- Generic titles without tool name or urgency word
- Missing chapters or timestamps
- No sponsor integration in long-form
- Static slides >2 s
- Lowercase or sentence-case titles
- Description without "What we cover" bullets
- Missing hashtags or using `%23`
- No playlist assignment
- No community poll after publish
- Using `%23` instead of `#` in Instagram captions
