# Introducing v2: GitHub for agentic video editing

- **Author:** Riley Brown ([@rileybrown](https://x.com/rileybrown)), built with Shreyansh ([@shreyg258](https://x.com/shreyg258))
- **Posted:** Fri 27 Nov 2026, 21:41 UTC
- **Source:** https://x.com/rileybrown/status/2126431351914233943
- **Stats at capture (1 Dec 2026):** 318,577 views · 3,907 likes · 264 reposts · 291 replies · 6,958 bookmarks
- **Captured via:** Apify (`xquik/x-tweet-scraper` for the posts, `apidojo/tweet-scraper` for replies). The v2 repo was read directly from GitHub. All t.co links expanded.

## Attached video

<p align="center"><a href="https://raw.githack.com/HossamSalemOnline/fable-5.2-motion-design/main/docs/media/e06-v2-launch.mp4"><img src="../docs/media/e06-v2-launch-poster.jpg" width="640" alt="Video, 3 min 23 s, 1280x720"></a><br>
<sub>▶ Video, 3 min 23 s, 16:9 · <a href="https://raw.githack.com/HossamSalemOnline/fable-5.2-motion-design/main/docs/media/e06-v2-launch.mp4">MP4 (720p)</a> · silent screen demo, no voiceover (checked with a speech-to-text pass)</sub></p>

## Full post text (verbatim, links expanded)

Introducing @v2video, GitHub for agentic video editing. Free and open source.

Within 18 months, the main video editor will be an agent: Claude Code, Codex, Antigravity.

v2 stores every version of your video with the prompts, files and comments behind it, so your agents learn what you like and don't.

Every video becomes a template. Make it public, and anyone can fork any version by pasting one prompt into their agent (works in Grokbot, dots and Duet VMs too).

It's not an editor. It works with Tesseract, Hyperframes, Remotion and more.

We've been using it internally for a month. All of our editing is now done by AI.

CLI: https://github.com/agentnativeinc/v2
Hosted free at http://v2.video
Shout out @shreyg258 for building it with me.

## Riley's follow-ups in the thread

> **[Reply 1](https://x.com/rileybrown/status/2126431353487204798):** I'm also open sourcing all my content from now on. Follow me on v2.
> ↳ links to [his earlier post](https://x.com/rileybrown/status/2125004515409571878) (23 Nov): "I'm open sourcing all my content on all platforms, follow along here: https://v2.video/riley"

> **[Reply 2](https://x.com/rileybrown/status/2126528254211502485)** → [quote post](https://x.com/rileybrown/status/2126527809267134681) (28 Nov): "Oh by the way, next week we are adding teams and collaborations so you can share with only specific people and you'll be able to password protect your videos."

> **[To Louise de Sadeleer](https://x.com/rileybrown/status/2126458594279518455):** I use tella every single day btw. All my edits start with "i just filmed a vid on tella plz edit it like _____"

> **[To Matthew Berman](https://x.com/rileybrown/status/2126453662675534121)**, who suggested a collab with v2 and Scarlet: 100% scarlet is on my weekend list of things to test.

## Other replies

| Who | Reply |
|---|---|
| [Bilawal Sidhu](https://x.com/bilawalsidhu/status/2126764975540654444) | This looks extremely useful well done dude — it's so hard to back to NLE first editing! |
| [Max Blade](https://x.com/_MaxBlade/status/2126472031348617328) | Riley this is such a great idea. Way to ship!! 🚢 Excited to stop telling my agent to make the motion design simpler and less titles |
| [Justin Wu](https://x.com/hackapreneur/status/2126999455912317036) | This is dope |
| [Louise de Sadeleer](https://x.com/LouiseDSadeleer/status/2126438834397151712) | Oh I like this |
| [Shreyansh](https://x.com/shreyg258/status/2126497271735050496) (co-builder) | 🤩🤩🤩🤩 |

---

## What v2 actually is (from the repo)

Source: [github.com/agentnativeinc/v2](https://github.com/agentnativeinc/v2) · **MIT licence** · Go CLI with an embedded web page · macOS and Linux · needs `git` and `ffmpeg` · last commit 30 Nov 2026.

v2 saves every version of a video project. **Code and text go through git; footage, music and renders go into v2's own content store.** Any version comes back byte for byte. It's built for editing videos with a coding agent such as Claude Code or Codex:

- `v2 init` teaches the agent to save a version after each edit, together with the prompt that asked for it.
- `v2 diff` opens every version in the browser: watch one, compare two, and leave **timed comments** for the agent to fix ("Copy for Claude" turns them into the next prompt).
- `v2 push` shares versions on [v2.video](https://v2.video) with a private link.

### Install (verbatim)

```sh
curl -fsSL https://v2.video/install.sh | sh
```

Releases are signed, and `v2 update` checks the signature before it replaces itself.

### Everyday commands (verbatim)

```sh
cd your-video-project   # or a new empty folder
v2 init                 # set up the project and teach your agent to use v2
claude                  # ask for edits as usual; the agent saves a version after each one
v2 log                  # list versions, newest first
v2 diff                 # watch, compare and comment in the browser
v2 restore v3           # bring back version 3 exactly, saved as a new version
v2 push                 # upload to v2.video and print a private link
```

Other commands from the design notes: `v2 import <files>` (brings footage into `assets/<name>`, refusing a clash unless you pass `--as <name>`) and `v2 save -m "<what was asked>" --change "0:04-0:09 <what changed>"` (the agent normally runs this itself).

### How it works, in brief (from `docs/decisions.md`)

| Piece | What it does |
|---|---|
| **Two trackers** | git tracks the "recipe" (code, cut lists, transcripts, prompts). Binaries live once each in `.v2/objects`, named by sha256; `assets.json` maps paths to hashes so git history knows which exact bytes belong to each version. |
| **Zero-copy storage** | Uses APFS clones on Mac and reflinks on Linux (btrfs, XFS), so a 2 GB clip costs 0 MB extra per version. ext4 and exFAT fall back to real copies. |
| **Each save = a version** | Tagged `vN`; `commit.json` stores the prompt, timed change notes, the assemble command, the ffmpeg version and the render path. |
| **Timed changes** | `--change` lines are spans (`0:04-0:09`), moments (`0:12`) or cuts (`cut 0:03.4 3.4s`), so the browser can place each change on the timeline. |
| **Restore never rewrites history** | It refuses if anything is unsaved, verifies every byte by hash, then saves the result as a new version. |
| **Generated assets are stored, not re-rendered** | Output from Blender, ElevenLabs, FLUX or Suno isn't deterministic and costs money, so the bytes are kept. |
| **Agent onboarding** | `v2 init` adds a section to `AGENTS.md` and an `@AGENTS.md` line to `CLAUDE.md`. In testing, a fresh Claude Code session imported, saved and restored without being told v2 existed. |
| **No timeline schema** | Works with whatever stack the agent uses (Remotion, HyperFrames, raw ffmpeg). |

**Tested finding:** with the stored renders deleted, every version of two real Remotion projects rebuilt **byte for byte** from recipe plus footage (13 s to 108 s each), on the machine that made them.

## Why it matters for this hub

The repos in this hub generate video with an agent (Remotion, HyperFrames, Manim and more). v2 is the missing **version control and review layer** around them. Each prompt becomes a restorable version, you comment on a timeline instead of describing timestamps in chat, and good versions become forkable templates.

**Quick start with this hub's tools:**
1. Install v2 (above), then `cd` into any Remotion or HyperFrames project and run `v2 init`.
2. Ask your agent for edits as usual. It saves a version after each one.
3. Run `v2 diff`, leave timed comments, click **Copy for Claude** and paste them back.
4. `v2 push` when you want a shareable link.

## Links

| | |
|---|---|
| CLI repo | https://github.com/agentnativeinc/v2 |
| Design decisions | https://github.com/agentnativeinc/v2/blob/main/docs/decisions.md |
| Hosted (free) | https://v2.video |
| Riley's open-sourced content | https://v2.video/riley |
| v2 on X | https://x.com/v2video |
