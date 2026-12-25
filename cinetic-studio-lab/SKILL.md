---
name: cinetic-studio-lab
description: Replicate the AI LABS (youtube.com/@AILABS-393) creation style 100% — titles, structure, pacing, description, chapters, hashtags, sponsor integration, community engagement, and motion-graphics treatment. Use this skill whenever the user wants a video, short, reel, post, or content piece that matches AI LABS' output, even if they do not name the channel. Trigger on requests like "make it like AI LABS", "AILABS style", "cinetic-studio-lab", "replicate AI LABS", "match their creation", or any brief that names the channel, its playlists (AI Design, Claude Code, 10X Coding Tools, AI tools, Code Workflows, Cursor Guides), or its recurring title patterns. Treat as the canonical reference for AI LABS-style deliverables.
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
