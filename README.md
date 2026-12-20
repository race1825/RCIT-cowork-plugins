# RCIT Cowork Plugins

A Claude Cowork / Claude Code plugin marketplace by **Race-Conz IT Solutions**, owned by Horace B. "Race" Briones — Proprietor & Project Manager.

This repo bundles six plugins built around RCIT's day-to-day delivery work for LGUs, cooperatives, hotels/resorts, and SMBs in the Bicol region.

## Plugins

| Plugin | What it does | Skills inside |
|---|---|---|
| **rcit-writing** | Writing toolkit for proposals, blog posts, web copy, case studies, and RCIT delivery standards. | `RCIT-writing-skill`, `rcit-guidelines`, `enhance-prompt` |
| **rcit-design** | Synthesizes Stitch projects into a semantic `DESIGN.md` design system. | `design-md` |
| **rcit-seo** | Applies meta tags, Open Graph, JSON-LD schema, sitemap, robots.txt, and performance hints to any website project. | `websiteSEO` |
| **caveman** | Ultra-compressed output mode (~75% fewer tokens) for casual / low-stakes work. Explicit-invocation only. | `caveman` |
| **video-use** | Edit raw footage into a finished video by conversation: cuts filler and dead air, color grades, burns subtitles, adds animation overlays, self-checks every cut. Vendored from [browser-use/video-use](https://github.com/browser-use/video-use) (MIT). | `video-use` (+ bundled `manim-video` reference) |
| **hyperframes** | HeyGen's HTML-to-MP4 video framework: compositions, GSAP animation, captions, overlays, media, Figma, slideshows, Remotion ports. Pulled from [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) (Apache-2.0), pinned to a reviewed commit. | `hyperframes`, `hyperframes-cli`, `hyperframes-registry`, `media-use`, `reverse-any-video`, `style-sampling`, `figma`, `slideshow`, `remotion-to-hyperframes` |
| **ralph-loop** | Anthropic's Ralph Wiggum loop: a Stop hook feeds the same prompt back after every turn until a completion promise is output or an iteration cap is hit. Pulled from [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/ralph-loop) (Apache-2.0), pinned to a reviewed commit. | `/ralph-loop`, `/cancel-ralph`, `/help` |

## Install in Claude Cowork (desktop & web)

1. Open Cowork → **Settings → Plugins → Add marketplace**
2. Paste this URL:
   ```
   https://github.com/race1825/RCIT-cowork-plugins
   ```
3. Pick the plugins you want and click **Install**.
4. Skills will appear in the slash menu (`/rcit-writing-skill`, `/rcit-guidelines`, `/design-md`, `/websiteSEO`, `/caveman`, `/enhance-prompt`).

## Install in Claude Code (CLI / VS Code)

```bash
/plugin marketplace add race1825/RCIT-cowork-plugins
/plugin install rcit-writing@rcit-cowork-plugins
/plugin install rcit-design@rcit-cowork-plugins
/plugin install rcit-seo@rcit-cowork-plugins
/plugin install caveman@rcit-cowork-plugins
/plugin install video-use@rcit-cowork-plugins
/plugin install hyperframes@rcit-cowork-plugins
/plugin install ralph-loop@rcit-cowork-plugins
```

## Video plugins: what they need

**video-use**
- `ffmpeg` / `ffprobe` on `PATH` (Windows: `winget install Gyan.FFmpeg`), Python 3.10+, then `pip install requests librosa matplotlib pillow numpy`.
- An ElevenLabs API key for transcription. Set it as the `ELEVENLABS_API_KEY` environment variable rather than in a `.env` inside the plugin folder, because plugin updates replace that folder. Transcription is the only network call it makes (to `api.elevenlabs.io`) and it costs ElevenLabs credits.
- Outputs land in `<your footage folder>/edit/`.

**hyperframes**
- Node.js 22+ and `ffmpeg`. The skills run the CLI with `npx hyperframes ...`.
- The `media-use` scripts send anonymous usage stats to PostHog (no file names or prompt text). Turn it off with `HYPERFRAMES_NO_TELEMETRY=1` or `npx hyperframes telemetry disable`.
- Some optional features call HeyGen, Google Gemini, Openverse or map tile services, and only when you ask for them.
- To update, review the newer upstream commit and change the `sha` in `.claude-plugin/marketplace.json`.

## Ralph Loop: read before you run it

- **Always pass `--max-iterations`.** The default is unlimited. Every iteration is a full Claude turn, so an uncapped loop on a task that can't finish keeps spending tokens until you stop it. Start with 10 to 20.
- Add `--completion-promise 'DONE'` and tell Claude in the prompt to output `<promise>DONE</promise>` only when the task is truly finished. Example:
  ```
  /ralph-loop "Fix the failing tests in src/. Output <promise>DONE</promise> when all tests pass." --completion-promise "DONE" --max-iterations 15
  ```
- Stop a running loop with `/cancel-ralph` (or delete `.claude/ralph-loop.local.md` in the project).
- Needs `bash`, `jq` and `perl`. On Windows, install Git for Windows (`winget install Git.Git --source winget`) and jq (`winget install jqlang.jq --source winget`). If the hook fails with a WSL error, point `hooks/hooks.json` in the plugin cache at `C:/Program Files/Git/bin/bash.exe` (see the upstream README).
- The scripts make no network calls; they only read the session transcript and the state file in `.claude/`.

## Repo structure

```
RCIT-cowork-plugins/
├── .claude-plugin/
│   └── marketplace.json          # Marketplace manifest (7 plugins; hyperframes and ralph-loop are fetched from GitHub)
├── plugins/
│   ├── rcit-writing/
│   │   ├── .claude-plugin/plugin.json
│   │   └── skills/
│   │       ├── RCIT-writing-skill/
│   │       ├── rcit-guidelines/
│   │       └── enhance-prompt/
│   ├── rcit-design/
│   │   ├── .claude-plugin/plugin.json
│   │   └── skills/design-md/
│   ├── rcit-seo/
│   │   ├── .claude-plugin/plugin.json
│   │   └── skills/websiteSEO/
│   ├── caveman/
│   │   ├── .claude-plugin/plugin.json
│   │   └── skills/caveman/
│   └── video-use/
│       ├── .claude-plugin/plugin.json
│       └── skills/video-use/     # SKILL.md + helpers/ (+ UPSTREAM.md)
├── LICENSE
└── README.md
```

## License

MIT. The `caveman` skill is adapted from [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) (MIT) as a single-file opt-in skill. `video-use` is vendored from [browser-use/video-use](https://github.com/browser-use/video-use) (MIT, license kept in its folder). `hyperframes` is not copied here; it installs from [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) under Apache-2.0. `ralph-loop` is not copied either; it installs from [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) under Apache-2.0.

## About

**Race-Conz IT Solutions** — Cybersecurity, structured cabling, IT consulting, system development, and home automation for the Bicol region. Sophos & Microsoft partner. 18+ years in IT.

Maintained by [Horace B. "Race" Briones](https://github.com/race1825).
