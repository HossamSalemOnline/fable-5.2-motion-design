# Five rising code motion repos (22 December 2026)

- **Curated by:** Hossam Salem, from the "Rising code motion repos" chart in the 22 December quick report
- **Captured:** Tue 22 Dec 2026, about 18:00 UTC (star counts read from GitHub at that time)
- **What is archived:** each repo's README word for word, plus the skills, prompts and docs it gives away, in [repo-archive/](https://github.com/HossamSalemOnline/fable-5.2-motion-design/tree/main/repo-archive). Each folder keeps the original file paths, so the README's own links work.
- **Captured via:** `git clone --depth 1` of each repo; stars and descriptions from the GitHub search API.

<p align="center"><img src="../docs/media/e08-repos-cover.jpg" width="720" alt="Rising code motion repos chart from the 22 December quick report"></p>

## At a glance

| Repo | Owner | Stars (22 Dec) | What it is | Licence | Archived here |
|---|---|---|---|---|---|
| [cinetic](https://github.com/Leonxlnx/cinetic) | Leonxlnx | 10,175 | Skill and plugin that has your coding agent direct cinematic launch films and motion graphics from code | MIT | README, docs, examples, both skills in full |
| [transitions.dev](https://github.com/Jakubantalik/transitions.dev) | Jakub Antalik | 7,339 | UI motion agent: a library of 43+ transitions, an agent skill, a CLI and the Refine panel | Custom (tooling MIT) | README, CLI, Refine and agent docs, agent skill |
| [ai-motion-studio](https://github.com/gmidave/ai-motion-studio) | GMIDave | 430 | Toolkit that wires 38 open-source video, 3D, CAD, voice and audio tools for coding agents | MIT | README, CLAUDE.md, AGENTS.md, tools list, 6 skills |
| [zerochrome](https://github.com/codejunkie99/zerochrome) | codejunkie99 | 355 | Experimental video engine written in Rattle that renders without a browser | Custom (excludes Claude) | Link only (see below) |
| [walk-in-skill](https://github.com/Motionsites-AI/walk-in-skill) | MotionSites (Viktor Oddy) | 170 | Free skill that builds 3D websites a visitor walks into, plus six finished sites | MIT | README, skill, 6 full build prompts, preview images |

## 1. cinetic

**[github.com/Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)** · 10,175 stars · 629 forks · MIT · captured at commit `3f7836b`

Cinematic launch films and motion design from code, directed by your coding agent. Two skills: `cinetic` (the film kit, with a large motion library) and `cinetic-studio` (directing, review and sound tools).

Install (from its README):

```text
npx skills add Leonxlnx/cinetic --skill cinetic-studio
```

```text
/plugin marketplace add Leonxlnx/cinetic
/plugin install cinetic@cinetic
```

- [README, word for word](https://github.com/HossamSalemOnline/fable-5.2-motion-design/blob/main/repo-archive/cinetic/README.md)
- [cinetic skill: SKILL.md and all references](https://github.com/HossamSalemOnline/fable-5.2-motion-design/tree/main/repo-archive/cinetic/skills/cinetic)
- [cinetic-studio skill: SKILL.md and all references](https://github.com/HossamSalemOnline/fable-5.2-motion-design/tree/main/repo-archive/cinetic/skills/cinetic-studio)

The skills' scripts and film kit (Python and code assets) stay in the original repo; install from there to run them.

## 2. transitions.dev

**[github.com/Jakubantalik/transitions.dev](https://github.com/Jakubantalik/transitions.dev)** · 7,339 stars · 353 forks · [transitions.dev](https://transitions.dev/) · captured at commit `c9e1950`

A UI motion agent and a library of 43+ crafted transitions, packaged as an agent skill for Claude Code, Cursor and Codex, a CLI, and Refine, a live panel that aligns your app's transitions to its motion tokens.

Install (from its README):

```text
npx skills add Jakubantalik/transitions.dev
```

```text
npx transitions-dev add --free
```

- [README, word for word](https://github.com/HossamSalemOnline/fable-5.2-motion-design/blob/main/repo-archive/transitions.dev/README.md)
- [Agent skill (MIT tooling)](https://github.com/HossamSalemOnline/fable-5.2-motion-design/blob/main/repo-archive/transitions.dev/agent/skill/SKILL.md), plus the [CLI](https://github.com/HossamSalemOnline/fable-5.2-motion-design/blob/main/repo-archive/transitions.dev/cli/README.md), [Refine](https://github.com/HossamSalemOnline/fable-5.2-motion-design/blob/main/repo-archive/transitions.dev/refine/README.md) and [agent](https://github.com/HossamSalemOnline/fable-5.2-motion-design/blob/main/repo-archive/transitions.dev/agent/README.md) docs

The transitions library itself (the `skills/` and `transitions/` folders) is not copied. Its licence lets anyone use the transitions freely but forbids republishing the collection, and this hub is public. The README's links to those folders point to the original repo at the captured commit.

## 3. ai-motion-studio

**[github.com/gmidave/ai-motion-studio](https://github.com/gmidave/ai-motion-studio)** · 430 stars · 59 forks · MIT · by [@GMIDave](https://x.com/GMIDave) · captured at commit `749a2ed`

An all-in-one motion graphics and 3D studio kit for coding agents: 38 open-source video, 3D, CAD, voice and audio tools, an installer with profiles (start with HyperFrames, Remotion and FFmpeg), pipelines and starter templates.

Install (from its README):

```text
git clone https://github.com/gmidave/ai-motion-studio.git
./setup/install.sh --check
./setup/install.sh core
```

- [README, word for word](https://github.com/HossamSalemOnline/fable-5.2-motion-design/blob/main/repo-archive/ai-motion-studio/README.md)
- [The 38 tools](https://github.com/HossamSalemOnline/fable-5.2-motion-design/blob/main/repo-archive/ai-motion-studio/docs/TOOLS.md) · [CLAUDE.md](https://github.com/HossamSalemOnline/fable-5.2-motion-design/blob/main/repo-archive/ai-motion-studio/CLAUDE.md) · [AGENTS.md](https://github.com/HossamSalemOnline/fable-5.2-motion-design/blob/main/repo-archive/ai-motion-studio/AGENTS.md)
- [Six skills](https://github.com/HossamSalemOnline/fable-5.2-motion-design/tree/main/repo-archive/ai-motion-studio/skills): motion graphics, 3D and CAD, AI video and splatting, voice and audio, captions and subtitles, editing and export

## 4. zerochrome

**[github.com/codejunkie99/zerochrome](https://github.com/codejunkie99/zerochrome)** · 355 stars · 33 forks · captured 22 Dec 2026

An experimental engine for programmatic video written in Rattle. It renders without a browser, and its author reports about 150 frames per second, roughly 30 times faster than Remotion.

Only the link is kept here. Its licence is MIT with one added clause: it grants no rights for any use by or for Claude models or products. That rules out using it with Claude Code, and it rules out Claude copying its files into this archive. Read the README on GitHub.

## 5. walk-in-skill

**[github.com/Motionsites-AI/walk-in-skill](https://github.com/Motionsites-AI/walk-in-skill)** · 170 stars · 16 forks · MIT · [motionsites.ai](https://motionsites.ai) · captured at commit `cdcd866`

A free skill for Claude Code, Codex and Cursor that builds websites people walk into: scrolling moves a camera through a bakery, a gym, a gallery or a tower. It comes with six finished sites and the exact prompt that built each one.

Install (from its README):

```text
/plugin marketplace add Motionsites-AI/walk-in-skill
/plugin install walk-in@walk-in-skill
```

- [README, word for word, with its six preview images](https://github.com/HossamSalemOnline/fable-5.2-motion-design/blob/main/repo-archive/walk-in-skill/README.md)
- [SKILL.md](https://github.com/HossamSalemOnline/fable-5.2-motion-design/blob/main/repo-archive/walk-in-skill/plugins/walk-in/skills/walk-in/SKILL.md) and its [scrub](https://github.com/HossamSalemOnline/fable-5.2-motion-design/blob/main/repo-archive/walk-in-skill/plugins/walk-in/skills/walk-in/references/scrub.md) and [media](https://github.com/HossamSalemOnline/fable-5.2-motion-design/blob/main/repo-archive/walk-in-skill/plugins/walk-in/skills/walk-in/references/media.md) references
- [Six full build prompts](https://github.com/HossamSalemOnline/fable-5.2-motion-design/tree/main/repo-archive/walk-in-skill/plugins/walk-in/skills/walk-in/references/prompts): Bakery Tour, Gym Flythrough, Ghost Gallery, Chaverse Tea House, Barbershop Walk-In, Alpine Tower Ride
