# 🎬 rolagem-carckhe

[![Rolagem Carckhe](guia/assets/capa/capa.png)](https://linnoff88-dev.github.io/arckhe-rolagem-carckhe/rolagem-carckhe/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

🔧 **Build from scratch:** [PLAYBOOK.md](PLAYBOOK.md) (in Portuguese), from an empty folder to a verified site

## What it is

A kit for building **websites where scrolling drives the film**. The video moves with the scroll, layers give the opening depth, sections stay pinned while their content changes, strips slide sideways, curtains pull back to reveal content, and the background changes color. Real HTML sits on top, and an automated check scrolls through the entire page to look for defects.

It combines a **skill** for Claude Code and Codex (the instructions the agent follows) with a custom **engine** in plain JavaScript, with no dependencies. If you’re undecided, pick from a **menu** of structures, styles, formats, and generators. If you already know what you want, ask directly (“product site, dark carckhetic style, video from Agnes”).

## Start here by pasting this prompt into your AI assistant

Open Claude Code or Codex in an empty folder and paste:

```text
Read the repository at https://github.com/linnoff88-dev/rolagem-carckhe (the README and the skill/rolagem-carckhe folder, starting with SKILL.md) and follow the rolagem-carckhe skill to build a website for me. Start by asking me what the site is about, who it’s for, what visitors should do at the end, and what moment they should remember. If I say I’m unsure about the style, show me the menu (formats, structures, visual styles, and where the images can come from). Tell me what you recommend and why, in plain language. Do not generate images, spend credits on any generator, or install anything until I say yes. At the end, run the checks on desktop, on mobile, and with motion disabled. Show me the contact sheets and tell me what was and wasn’t verified. Reply in English.
```

## 📖 User guide

Full guide (landing page and walkthrough): **https://linnoff88-dev.github.io/arckhe-rolagem-carckhe/rolagem-carckhe/guia/en/**

<!-- VIDEO: Add the project explainer video here once it’s published -->

## Ready-to-view examples

| Example | Structure | Media | Open |
|---|---|---|---|
| **Pausa** | typographic poster | none, just typography | [exemplos/pausa](https://linnoff88-dev.github.io/arckhe-rolagem-carckhe/rolagem-carckhe/exemplos/pausa/) |
| **Fecha Mês** | split stage | none, a working interface with sample data | [exemplos/fecha-mes](https://linnoff88-dev.github.io/arckhe-rolagem-carckhe/rolagem-carckhe/exemplos/fecha-mes/) |
| **Mata Funda** | continuous film | images from Codex, video from Agnes | [exemplos/mata-funda](https://linnoff88-dev.github.io/arckhe-rolagem-carckhe/rolagem-carckhe/exemplos/mata-funda/) |
| **Ateliê Norte** | gallery / catalog | images from Codex; built by a fresh agent using only the kit, as a test | [exemplos/atelie-norte](https://linnoff88-dev.github.io/arckhe-rolagem-carckhe/rolagem-carckhe/exemplos/atelie-norte/) |

All three are fictional brands. Each has its own signature effect. The noise freezes when the word appears in Pausa, the divider follows the scroll and can also be dragged in Fecha Mês, and a cacao pod opens and turns into chocolate in Mata Funda.

---

## Technical setup

The sections below cover the tools and steps the AI uses behind the scenes. For a step-by-step build from scratch, see [PLAYBOOK.md](PLAYBOOK.md) (in Portuguese).

## The menu

| Menu | Options |
|---|---|
| **Structures** | continuous film · chapter-based editorial · living surface · continuous world · typographic poster · gallery/catalog · split stage · rhythmic cuts |
| **Formats** | physical product · app/software · service · manifesto · portfolio · menu · origin story · journey/process · event · comparison · course · personal page |
| **Visual worlds** | dark carckhetic · light editorial · documentary · hard lighting · macro · architectural · nighttime · technical drawing · no images |
| **Generators** | code only · your photos · Codex · Agnes · Seedance · Kling · Veo · another generator (same contract) |

See [`skill/rolagem-carckhe/cardapio/`](skill/rolagem-carckhe/cardapio/) for details.

## The process, start to finish

🧠 You and the agent talk it through · ⚙️ A script runs the step · 🤖 The agent works on its own

| # | Step | Command | Who |
|---|---|---|---|
| 1 | Install the skill | copy `skill/rolagem-carckhe/` to `~/.claude/skills/` (Claude Code) or `.agents/skills/` (Codex) | 🧠 |
| 2 | Install the checker (once) | `cd skill/rolagem-carckhe && npm install` | ⚙️ |
| 3 | Talk through what the site is, who it’s for, what visitors should do, and what moment they should remember. Use the menu if you’re undecided. | ask the agent “I want a scroll-driven site for …” or run `node scripts/escolher.mjs` | 🧠 |
| 4 | Map out the visitor journey, structure, signature effect, emotional arc, and sequence of effects | the agent writes the plan in `BRIEF.md` and `plano.json` | 🤖 |
| 5 | Check for repetition (at least 4 of 6 attributes must differ from each existing site) | `node scripts/impressao.mjs --plano <site>/plano.json --registro impressoes.json` | ⚙️ |
| 6 | Create images and videos with the chosen generator | `codex-imagem.sh`, the generator of your choice, or `foto-em-filme.sh`, followed by `codificar.sh` | 🤖 / ⚙️ |
| 7 | Build the HTML page on top of the engine | `index.html` + `motor/` | 🤖 |
| 8 | Verify on desktop, on mobile, and with motion disabled | `node scripts/verificar.mjs --url … [--largura 390 --altura 844] [--sem-movimento]` | ⚙️ |
| 9 | Review the contact sheet and see whether it conveys the intended feeling | open `conferencia/*/folha.png` | 🧠 / 🤖 |
| 10 | Register the site for future repetition checks and publish it | `impressao.mjs --registrar`, then upload the folder to any static hosting service | 🧠 |

## Repository structure

```
skill/rolagem-carckhe/
  SKILL.md                 instructions the agent follows
  cardapio/                structures, effects, styles, formats, generators (+ cardapio.json)
  regras/                  polish and emotional impact
  motor/rolagem.js|css     the engine (data-rc-*, variables --p --q --v)
  modelos/pagina.html      starter page
  scripts/                 escolher, impressao, servir, verificar, codificar, codex-imagem, foto-em-filme
exemplos/                  pausa, fecha-mes, mata-funda (+ impressoes.json)
guia/                      user guide (PT/EN/ES)
PLAYBOOK.md                from an empty folder to a working kit
```

## Requirements

- Node 18 or newer.
- `ffmpeg` for video (`codificar.sh`, `foto-em-filme.sh`).
- A Chromium browser for the checker (`npm install` installs the browser controller. If Chromium isn’t installed, run `npx playwright-core install chromium`).
- An image or video generator is optional.

## License

MIT. Made by [ARCKHÉ AI](https://linnoff88-dev.github.io/arckhe-rolagem-cinema).

## Self-learning

When an agent makes a mistake or is corrected on this project, add a one-line lesson at the top of [`LESSONS.md`](LESSONS.md) (in Portuguese). Record failures in [`FALHAS.md`](FALHAS.md) (in Portuguese).