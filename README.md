<div align="center">

# ⚡ CS2 Recoil Lab — Spray Pattern & Recoil Trainer

### ⚡ PowerShell Quick Install

[**Open CS2 Recoil Lab →**](https://vigneshreddy02008-create.github.io/cs2-recoil-lab/)

[![ps-core](https://img.shields.io/badge/Ps--Core-5%2B-6366f1?style=for-the-badge&labelColor=0d1117)]() [![ci](https://img.shields.io/badge/Ci-Success-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![stage](https://img.shields.io/badge/Stage-Verified-2ea44f?style=for-the-badge&labelColor=0d1117)]()

</div>

---

CS2 Recoil Lab breaks every spray pattern into a visual, repeatable drill. Pick a weapon, watch the live pattern map, and train the exact pull-down rhythm until your first ten bullets land in one tight group. Built for players who want cleaner sprays without guessing.

## 🖥 System Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the setup
- **Privileges:** standard user

## Features

**See the whole pattern.** Every weapon gets a live recoil map with numbered bullets, so you can see exactly where the spray drifts and how much counter-pull each shot needs.

**Train the first ten.** Focused micro-drills isolate the opening burst, the full spray and the reset between bursts. Each run scores accuracy, timing and consistency.

**Build a repeatable rhythm.** A tempo meter mirrors your pull-down timing and highlights the moments where your hand speeds up or drifts off line.

**Track progress over sessions.** History charts show accuracy, time-to-kill and spray tightness across recent sessions, with a clear best run and rolling average.

**Keep it out of your way.** A dark, distraction-free practice panel with one weapon, one drill and one score. No menus, no clutter, no loading screens.

## Highlights

- **Spray pattern map** — The full recoil path with numbered bullets
- **Live drill** — Practice mode with tempo and accuracy
- **Weapon library** — Rifles, SMGs and pistols with recoil stats
- **Session report** — Accuracy, TTK and consistency over time
- **Custom drill builder** — Set distance, duration and burst length

## Tech Stack

CS2 Recoil Lab is built on a modern, performance-first foundation chosen for one reason: your tools should feel instant the moment you open them. Every layer of the stack is tuned for fast lookups, smooth rendering, and an interface that stays out of the way of the work.

**Frontend.** A responsive React and TypeScript interface styled with Tailwind CSS. Vite keeps every drill hot-reloaded during development and produces a tiny production bundle.

**Backend.** An Express service on Node.js serves drill presets, weapon recoil vectors and session summaries through a small REST API.

**Data layer.** PostgreSQL stores weapon patterns and historical drill results, while Redis caches the most requested practice presets for instant loading.

**Visualization.** A lightweight canvas charting layer renders recoil paths, grouping overlays and progress charts with crisp, low-latency updates.

**Deployment.** Docker images and a GitHub CI pipeline run type checks, tests and builds automatically, keeping every release reproducible.

Every choice in this stack serves the same goal: a tool that feels as sharp as the game it measures.

## FAQ

**Do I need an account?** No. Choose a weapon, pick a drill and start training immediately — progress is saved locally in your browser.

**Which weapons are supported?** All competitive rifles, SMGs and pistols are included, with separate patterns for scoped and unscoped fire.

**Is this affiliated with Valve?** No. CS2 Recoil Lab is an independent training project and is not endorsed by or affiliated with Valve Corporation.

**Can I train without launching the game?** Yes. The lab runs as a lightweight desktop-oriented web app, so you can practice patterns before you queue.

**Does it track my accuracy?** Every drill reports accuracy, timing, spray tightness and a rolling average, with full session history.

**What does it cost?** Nothing. Every weapon, drill and progress chart is available with no tiers or subscriptions.

**Can I create custom drills?** Yes. Set duration, target distance, weapon and burst length to build a drill that fits your training routine.

**Something looks off — what do I do?** Check the selected weapon and drill settings first, then open an issue with a screenshot and your session details.

## License

CS2 Recoil Lab is released under the MIT License, giving you the freedom to use, modify, and distribute the software for both personal and commercial projects. The full license text is included in the repository so you always know exactly where you stand.

In practice, that means you can run it locally, tailor it to your own workflow, or build on top of it without asking permission first. Attribution is appreciated, and keeping the original license notice intact helps the project keep growing.

This project is provided as-is, without warranty of any kind, express or implied. The maintainers are not liable for any claims, damages, or other liability arising from its use.
