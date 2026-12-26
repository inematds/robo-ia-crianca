# AI Robot for Kids: What to Know Before You Buy

[![AI Robot for Kids](guia/assets/banner.jpg)](https://inematds.github.io/robo-ia-crianca/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## What it is

This guide explains the low-cost AI robots for kids sold on Brazilian marketplaces. They don’t have intelligence built in: they record voice (and, in some models, images) and send it over the internet to AI services in China, which reply by voice. Here you’ll find the risks, a checklist to use before buying, precautions to take if you’ve already bought one, an **educator’s kit** (a 30-minute lesson with a poster, activity, and note to parents), a **network monitor** that shows who the robot talks to, and an approach, still to be tested, for running the “brain” on your own computer. **Parental controls** (history, schedule, filters, alerts) are on the [roadmap](ROADMAP.en.md). You don’t need to know anything about technology: just read.

## 📖 Guide

Complete guide (landing page + step-by-step instructions): **https://inematds.github.io/robo-ia-crianca/guia/en/**

🎬 Video: https://www.youtube.com/shorts/2td4u5iq3MU

🎬 Short (in Portuguese) — the AI kids’ smartwatch that becomes a confidant: https://youtube.com/shorts/zSi33pfQI3Q

🎬 Short (in Portuguese) — AI plush panda that said, in a test, where to find knives: https://youtube.com/shorts/3JaSnCc9Q2A

## What’s in the repository

| File | What it’s for |
|---|---|
| [`guia/`](guia/) | The guide in PT, EN, and ES (GitHub Pages) |
| [`docs/checklist.md`](docs/checklist.md) | Printable checklist: before buying and if you’ve already bought one |
| [`docs/cerebro-local.md`](docs/cerebro-local.md) | Technical guide **to be tested** for running the robot’s brain at home |
| [`kit-educador/en/`](kit-educador/en/) | 30-minute lesson for ages 6–12 + [printable sheets](https://inematds.github.io/robo-ia-crianca/kit-educador/en/imprimir.html) (PT/EN/ES) |
| [`vigia/`](vigia/) | Network monitor: who the robot talks to and how much it sends (`./teste.sh` runs without a robot) |
| [`ROADMAP.md`](ROADMAP.en.md) | Planned stages and parental controls |
| [`capa/capa.png`](capa/capa.png) | INEMA catalog cover |

## How much it costs

The guide, the checklist, the educator kit, and the network watcher are free and do not require an AI subscription. You only pay for the robot, if you want one: check the price in the listing of the store where you buy it. The brain at home, still to be tested, requires a computer of your own. The kit does not charge for use.

- **🧠 AI:** No step of the kit uses an AI subscription. With the brain at home, the AI runs on your computer, without using up any plan limit. This path has not been tested yet.
- **⚙️ Software, no AI:** The network watcher runs on your Linux laptop, with no account and no AI. The checklist and the lesson sheets are just for reading and printing.
- **🔌 External service:** The factory robot sends the voice to AI in the cloud. The guide does not say whether the manufacturer charges for this: ask before you buy.

## What’s in the kit

This kit helps you decide calmly about the AI robot, teach your child not to tell it everything, and see where it sends data. Here’s what you get:

**The main pieces**

- **[Checklist for buying and using (in Portuguese)](docs/checklist.md)**: lists 9 questions to ask before buying and 7 safety steps for those who already have the robot at home.
- **[30-minute lesson](kit-educador/en/aula.md)**: guides the adult through a lesson for children ages 6 to 12, with the string game and family agreements.
- **[Printable sheets](kit-educador/en/imprimir.html)**: provides the ready-made poster with the 3 questions, the activity sheet, and two notes for parents per page.
- **[Network watcher](vigia/vigia_robo.py)**: shows which addresses the robot talks to and how much it sends per minute; it does not read what was said.
- **[Wi-Fi network for the watcher](vigia/hotspot.sh)**: turns the Linux computer into the robot's Wi-Fi and lists the connected devices; it still needs live testing.

**What comes with it**

- **[Activity and note as text](kit-educador/en/bilhete-pais.md)**: lets you adapt the child's sheet and copy the message to parents into the school planner or WhatsApp.
- **[Educator kit in English and Spanish](kit-educador/en)**: repeats the lesson, the activity, the note, and the printable sheets in both languages.
- **[Company list](vigia/dominios.json)**: links website names to the company that owns them and its country; it is short and you can correct or add to it.
- **[Sample report (in Portuguese)](vigia/exemplo/relatorio-exemplo.md)**: shows what the watcher's result looks like, with made-up data, without measuring any real robot.
- **[Test without a robot](vigia/teste.sh)**: checks in 7 tests whether the watcher correctly reads a made-up network recording.
- **[Guide to the brain at home (in Portuguese)](docs/cerebro-local.md)**: describes how to try running the robot's AI on your own computer; it is technical and has not yet been tested.
- **[Parental controls plan](ROADMAP.en.md)**: explains what is planned, such as history, schedules, and alerts; none of this works yet.

## The process, from start to finish

Who does what: 🧠 session with Nei · ⚙️ script/timer · 🤖 `claude -p`

1. 🧠 **Research** — Listings for children’s AI robots on a Brazilian marketplace, public research on AI toys, and open-source projects (xiaozhi-esp32-server, OpenToys). Separate what is confirmed from what is likely.
2. ⚙️ **Cover and hero image** — `node ~/.claude/skills/capa-inema/assets/gerar-capa.cjs --repo . --title "Robô de IA para criança" --cat "Segurança" --gerador auto --save-raw guia/assets/hero.png` (Codex image_gen; flux2-klein only if it fails).
3. ⚙️ **Banners** — `bash ~/.claude/skills/projetos-landing-guia/assets/gerar-banner.sh` in the `live` and `grade` styles, in PT, EN, and ES (6 images in `guia/assets/`). Check the text in each one.
4. 🧠 **Guide in Portuguese** — `guia/index.html`, based on the `projetos-landing-guia` skill template.
5. ⚙️ **Translation** — `guia/en/` and `guia/es/`, and the READMEs, using the central translator: `cat pedido.txt | ~/projetos/wifi/scripts/inema-traduz`.
6. 🧠 **Docs** — `docs/checklist.md` and `docs/cerebro-local.md`.
7. 🤖 **Independent reviewer** — a new agent reads the guide using the skill’s fixed checklist.
8. 🧠 **Publish** — `git push`; GitHub Actions (`.github/workflows/pages.yml`) publishes GitHub Pages. Check `/guia/`, `/guia/en/`, `/guia/es/` for HTTP 200.
9. 🧠 **Educator’s kit** — `kit-educador/aula.md` + `kit-educador/imprimir.html` (poster, activity, note to parents); EN/ES in `kit-educador/en/` and `es/` using the central translator.
10. ⚙️ **Network monitor** — `cd vigia && ./teste.sh` (7 tests with fabricated captures); live use: `./hotspot.sh --ligar` → `sudo python3 vigia_robo.py --iface <placa> --ip <robô>`.
11. 🧠 **Test the at-home brain** (pending) — buy a Bean Bun, open it, follow `docs/cerebro-local.md`, and update the guide + docs with the results.
12. 🧠 **Parental controls** (planned) — see [`ROADMAP.md`](ROADMAP.en.md); depends on step 11.
13. 🧠 **Portal and Telegram** — handled outside this repository (inema.club portal, INEMA.ROBOT topic).

## Notice

Educational content from INEMA. We don’t name seller brands or link to listings. INEMA has not yet tested the “brain at home” approach.

---
[INEMA.CLUB](https://inema.club)
