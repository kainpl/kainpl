<h1 align="center">Hi, I'm Valeriy 👋</h1>

<p align="center">
  <strong>3D-print farm operator and developer · Poltava, Ukraine 🇺🇦</strong>
  <br>
  I build <a href="https://bamdude.top/">BamDude</a> — a self-hosted print archive, farm manager and automation system for Bambu Lab printers.
</p>

<p align="center">
  <a href="https://bamdude.top/"><img alt="Website" src="https://img.shields.io/badge/Website-bamdude.top-2dd4bf?style=flat-square"></a>
  <a href="https://docs.bamdude.top/"><img alt="Documentation" src="https://img.shields.io/badge/Docs-docs.bamdude.top-3b82f6?style=flat-square&logo=readthedocs&logoColor=white"></a>
  <a href="https://t.me/+3KQl2uNtOwo3NTgy"><img alt="Telegram community" src="https://img.shields.io/badge/Telegram-BamDude%20Friends-26A5E4?style=flat-square&logo=telegram&logoColor=white"></a>
  <a href="mailto:pushkar.valeriy@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-pushkar.valeriy%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white"></a>
  <a href="https://send.monobank.ua/jar/2vREyf3SrF"><img alt="Support" src="https://img.shields.io/badge/Support-monobank%20jar-ffd60a?style=flat-square&logo=buymeacoffee&logoColor=black"></a>
</p>

---

## About me

- 🖨️ I run a farm of Bambu Lab printers and volunteer with **[PrintArmy](https://drukarmy.org.ua/ua/about-us)** —
  Ukraine's largest volunteer 3D-printing effort for the front line — printing, and running the FPV direction as
  senior curator.
- 🛠️ Batches, deadlines and a farm that has to keep moving around the clock did not fit any off-the-shelf tool, so I
  built my own. Every BamDude feature earned its place on a real order first.
- 🤖 I build it together with AI coding agents — Claude Code and Codex — under rules the repository keeps in the
  open: the [design invariants](https://github.com/kainpl/bamdude/tree/main/docs/development/invariants),
  [CONTRIBUTING](https://github.com/kainpl/bamdude/blob/main/CONTRIBUTING.md) and a
  [changelog](https://github.com/kainpl/bamdude/blob/main/CHANGELOG.md) that says what changed and why.
- 🇺🇦 Ukrainian is a first-class locale in BamDude, not an afterthought.
- 💬 Ask me about Bambu Lab printers over LAN (MQTT, FTP), print-farm queues, plate swappers and Telegram bots.

---

## The BamDude family

<p align="center">
  <a href="https://bamdude.top/"><img src="https://raw.githubusercontent.com/kainpl/bamdude/main/static/img/brand/readme-banner-1600x400.png" alt="BamDude" width="560"></a>
</p>

BamDude is a hard fork of [Bambuddy](https://github.com/maziggy/bambuddy) by maziggy. It is free and stays free —
AGPL-3.0, no paid tiers, no pro edition — and has grown into a handful of repositories:

| Project | What it is | |
|---|---|---|
| **[BamDude](https://github.com/kainpl/bamdude)** | The core. Print archive, per-printer queues plus an AutoQueue that routes jobs across the farm, a Telegram bot you can hold a conversation with, orders, products and stock, cameras, energy per print, AI failure detection. Python / FastAPI + React; Docker, a Windows installer or a native install. | [![Stars](https://img.shields.io/github/stars/kainpl/bamdude?style=flat-square&logo=github)](https://github.com/kainpl/bamdude/stargazers) [![Release](https://img.shields.io/github/v/release/kainpl/bamdude?style=flat-square)](https://github.com/kainpl/bamdude/releases) [![Docker pulls](https://img.shields.io/docker/pulls/kainpl/bamdude?style=flat-square&logo=docker&logoColor=white)](https://hub.docker.com/r/kainpl/bamdude) |
| **[BamDude Bridge](https://github.com/kainpl/bamdude-bridge)** | A small Windows desktop app (Tauri). Takes sliced plates from Bambu Studio into the BamDude library and reaches hardware the server cannot, such as a Niimbot label printer on USB. | [![Release](https://img.shields.io/github/v/release/kainpl/bamdude-bridge?style=flat-square)](https://github.com/kainpl/bamdude-bridge/releases) |
| **[OrcaBamDude](https://github.com/kainpl/orca-bamdude)** | An OrcaSlicer plugin that sends sliced plates to a BamDude farm over its HTTP API — so it also works across a reverse proxy or from outside the farm's LAN. The farm's printers, their cameras and controls show up on OrcaSlicer's own Device tab. | [![Release](https://img.shields.io/github/v/release/kainpl/orca-bamdude?style=flat-square)](https://github.com/kainpl/orca-bamdude/releases) |
| **[platenest](https://github.com/kainpl/platenest)** | Dense nesting of parts onto build plates by their real outline — small parts go into the holes and hollows of larger ones — plus a Bambu project 3MF writer. For Python, and in TypeScript for browsers and Node. The engine behind BamDude's *Assemble project* and PlateNest online. | [![PyPI](https://img.shields.io/pypi/v/platenest?style=flat-square&logo=pypi&logoColor=white)](https://pypi.org/project/platenest/) [![npm](https://img.shields.io/npm/v/platenest?style=flat-square&logo=npm&logoColor=white)](https://www.npmjs.com/package/platenest) |
| **[PlateNest online](https://github.com/kainpl/platenest.bamdude.top)** | Free STL nesting right in the browser, at [platenest.bamdude.top](https://platenest.bamdude.top/): drop your parts, choose a printer — not only a Bambu Lab one — and download the filled plates as a project for Bambu Studio or OrcaSlicer. No account, and your files are not uploaded. React + TypeScript, in English and Ukrainian. | [![Try it online](https://img.shields.io/badge/try_it-online-2dd4bf?style=flat-square)](https://platenest.bamdude.top/) |
| **[embedded-postgres](https://github.com/kainpl/embedded-postgres)** | PostgreSQL server binaries as a pip-installable wheel for Linux, macOS and Windows, with a small Python layer to init, start and stop it. BamDude's bundled database. | [![PyPI](https://img.shields.io/pypi/v/embedded-postgres?style=flat-square&logo=pypi&logoColor=white)](https://pypi.org/project/embedded-postgres/) |
| **[embedded-nats](https://github.com/kainpl/embedded-nats)** | The NATS server with JetStream and Object Store as a platform wheel. The bundled broker between BamDude and its local workers: previews, 3MF analysis, project assembly, part renders. | [![PyPI](https://img.shields.io/pypi/v/embedded-nats?style=flat-square&logo=pypi&logoColor=white)](https://pypi.org/project/embedded-nats/) |
| **[orca-slicer-api](https://github.com/kainpl/orca-slicer-api)** | Server-side slicing sidecar for OrcaSlicer and Bambu Studio; our fork of [AFKFelix/orca-slicer-api](https://github.com/AFKFelix/orca-slicer-api). | |
| **[bamdude.top](https://github.com/kainpl/bamdude.top)** · **[docs.bamdude.top](https://github.com/kainpl/docs.bamdude.top)** | The [landing page](https://bamdude.top/) (Astro) and the [documentation site](https://docs.bamdude.top/) (Astro Starlight), in English and Ukrainian. | |
| **[BamDude Cloud](https://cloud.bamdude.top/)** | An opt-in hosted portal. A paired farm reports the printers it chose to publish, the events worth knowing and a camera frame on request. One-way by design — nothing prints from the portal. | |

---

## Other projects

<!-- More projects go here as rows of the table below. -->

| Project | What it is |
|---|---|
| **[Inkwell](https://github.com/kainpl/inkwell)** | A desktop Markdown editor for Windows, Linux and macOS: write right in the rendered document or in the source, with tables, formulas and Mermaid diagrams live, and offline spell checking in English and Ukrainian. Tauri; MIT. [Download](https://github.com/kainpl/inkwell/releases/latest). |
| **[swapHub](https://github.com/kainpl/swapHub)** | A plate-swap queue generator for the Bambu Lab A1 Mini: set the order and repeats of the plates and get a `.swap.3mf` — fully local, in the browser or as an Electron app. |

---

## Tech I work with

<p>
  <img alt="Python" src="https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white">
  <img alt="SQLAlchemy" src="https://img.shields.io/badge/-SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/-PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white">
  <img alt="SQLite" src="https://img.shields.io/badge/-SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white">
  <img alt="React" src="https://img.shields.io/badge/-React-20232A?style=flat-square&logo=react&logoColor=61DAFB">
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/-Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white">
  <img alt="Three.js" src="https://img.shields.io/badge/-Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white">
  <img alt="NestJS" src="https://img.shields.io/badge/-NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white">
  <img alt="Rust" src="https://img.shields.io/badge/-Rust-000000?style=flat-square&logo=rust&logoColor=white">
  <img alt="Tauri" src="https://img.shields.io/badge/-Tauri-24C8D8?style=flat-square&logo=tauri&logoColor=white">
  <img alt="Astro" src="https://img.shields.io/badge/-Astro-BC52EE?style=flat-square&logo=astro&logoColor=white">
  <img alt="MQTT" src="https://img.shields.io/badge/-MQTT-660066?style=flat-square&logo=mqtt&logoColor=white">
  <img alt="NATS" src="https://img.shields.io/badge/-NATS-27AAE1?style=flat-square&logo=natsdotio&logoColor=white">
  <img alt="Telegram bots" src="https://img.shields.io/badge/-Telegram%20bots-26A5E4?style=flat-square&logo=telegram&logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white">
</p>

---

## Friends and partners

| | |
|---|---|
| **[PrintArmy](https://drukarmy.org.ua/ua)** (ДрукАрмія) | Ukraine's largest volunteer 3D-printing community, printing for the front line. BamDude was born in this workshop — and if you have a printer, there is useful work waiting for it: **[join](https://app.drukarmy.org.ua/inv/ujnv7w8i)**. |
| **[Dragons of Defense](https://dragons.in.ua/)** | A volunteer 3D-printing initiative: a 24/7 print farm making plastic gear for Ukraine's defense forces, with fully transparent finances. |
| **[AdditHub](https://addithub.com/)** | Ukraine's 3D-printing marketplace: post a job and verified makers place blind bids — FDM, SLA and SLS printing, 3D modelling and post-processing. |
| **[Kotushkin](https://kotushkin.com/)** (Котушкін) | Filament prices across Ukraine's 3D-printing shops: per kilogram, with stock and discounts. It sells nothing itself and takes no commission. Also the makers of a BamDude integration, in the farm's Inventory page from the next release. |

---

## Support

BamDude and its libraries are free and open source. The most valuable support is a bug report, a translation PR or a ⭐ on
[BamDude](https://github.com/kainpl/bamdude). If you would rather chip in:

| | |
|---|---|
| **Monobank jar** | https://send.monobank.ua/jar/2vREyf3SrF |
| **PayPal** | `pushkar.valeriy@gmail.com` |
| **USDT (TRC20)** | `TWe1MaXz7mpDZZqDkY7Az7NdZ6s9H5fvMF` |

---

## Contact

- 💬 **Community chat** — [BamDude Friends on Telegram](https://t.me/+3KQl2uNtOwo3NTgy)
- 🐛 **Bugs and ideas** — [issues](https://github.com/kainpl/bamdude/issues) and
  [discussions](https://github.com/kainpl/bamdude/discussions) on BamDude
- 📫 **Email** — [pushkar.valeriy@gmail.com](mailto:pushkar.valeriy@gmail.com)
