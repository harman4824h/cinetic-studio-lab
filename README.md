# cinetic-studio-lab

A skill that replicates the AI LABS (https://www.youtube.com/@AILABS-393) creation style 100%.

## What it does

When you use this skill, it produces content that matches AI LABS' output exactly:
- Titles, structure, pacing, descriptions, chapters, hashtags
- Sponsor integration, community engagement, motion-graphics treatment
- Single-prompt full-playlist generation: give one topic word and get a complete multi-video course

## Channel identity

- **Name:** AI LABS
- **Handle:** @AILABS-393
- **Channel ID:** UCelfWQr9sXVMTvBzviPGlFw
- **Tagline:** your go-to source for the latest AI tools and models for coding
- **Audience:** beginners to experienced developers; vibe coders; AI-assisted builders

## Video format

- 1920x1080, 60 fps progressive, H.264, Rec.709
- 10-16 min standard, 20-28 min deep dive, 12-16 min news roundup
- Shorts: 15-60 s, vertical 1080x1920
- Thumbnail: 1280x720, <2 MB

## Structure (exact, in order)

1. Intro 0:00 — hook claim, name the problem, promise the fix
2. The Problem 0:30-0:40 — pain point with real example
3. Setup 1:30-2:00 — tools, accounts, prerequisites
4. Step 1..N — numbered, each 1-3 min, each ends with visible result
5. Sponsor 4:30-5:00 — mid-roll, ~45-60 s, natural integration
6. Final Result — show finished output, recap in 3 bullets
7. Outro — CTA: subscribe, join Discord, get resources, like/comment

## Title patterns

1. `[Company/Tool] Just [Released/Fixed/Solved] [The Greatest/Insane/Best] [Topic] [Ever/You Need To Try]`
2. `How To [Do X] Better Than 90% Of People`
3. `[N] [Hidden/Insane] [Features/Repos/Use Cases] [You Need To Try/To Actually 10x]`
4. `[Tool] Makes [X] Easy Now` / `[Tool] Is Insane`
5. `[Personal hook]: [Topic]`

Rules: 60-75 characters, title case, include primary tool name, add urgency words.

## Single-prompt playlist generation

Give one word or phrase (e.g. "become AI-engineer") and the skill generates a full 5-12 module playlist:
- Each module = long-form video + 3 Shorts + Reels + community poll + pinned comment
- Playlist title, description, thumbnail, publish order
- No clarification questions — the skill picks the curriculum itself

## How to use

1. Install the skill: copy `cinetic-studio-lab/SKILL.md` to `~/.claude/skills/cinetic-studio-lab/SKILL.md`
2. Invoke with a single prompt: "become AI-engineer" or "make it like AI LABS"
3. The skill generates the full content plan

## Files

- `cinetic-studio-lab/SKILL.md` — the skill definition (299 lines)

## License

MIT
