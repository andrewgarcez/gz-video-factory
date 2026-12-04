# GZ Video Factory

A local studio that turns a **product registration into short vertical videos** (1080×1920) for affiliate marketing: it analyzes the product, writes scripts, narrates in Brazilian Portuguese, renders the video with captions and a call to action, and leaves everything ready for the **user to review, approve and publish**.

🇧🇷 *Estúdio local que transforma o cadastro de um produto em vídeos curtos verticais: analisa, escreve roteiros, narra em pt-BR, renderiza e deixa tudo pronto para o usuário aprovar e publicar.*

> Personal project. Showcase repository: documentation and screenshots only, the source code is kept private.

## Features

- **Product Finder:** register products with authorized images; AI-generated media is labeled.
- **Product analyst:** commercial potential score with visible criteria.
- **Script Studio:** several formats and durations; works offline, with optional local AI.
- **Video editor and render:** scenes, transitions, captions, narration and music, with fast preview and final export.
- **Batch queue:** several videos in a row, with pause, resume and an unattended mode.
- **Scenario library:** reusable backgrounds, generated locally.
- **Publishing Center:** compliance checklist, approval and posting schedule. Publishing stays manual.
- **Analytics:** results entered by the user, compared by format, template, hook and duration.
- **Maintenance:** cleanup and automatic backup.

## Screenshots

Interface in Portuguese. Test data only; personal information was removed from the images.

| | |
|---|---|
| ![Dashboard](docs/screenshots/01-dashboard.png) | ![Product intake](docs/screenshots/02-entrada-produtos.png) |
| **Dashboard:** production and posting progress | **Product intake:** one folder per product |
| ![Voice Studio](docs/screenshots/03-voice-studio.png) | ![Batch production](docs/screenshots/04-producao-em-lote.png) |
| **Voice Studio:** free pt-BR narration | **Batch production:** queue with pause/resume |
| ![Scenario library](docs/screenshots/05-biblioteca-cenarios.png) | |
| **Scenario library:** reusable backgrounds | |

## Tech stack

Python · Streamlit · SQLite · FFmpeg · Pillow · edge-tts · pandas · pytest

## Quality

Automated test suite (172 tests according to the project documentation) covering scripts, voices, captions, rendering, batch queue, publishing, backup and every page.

## Privacy and responsibility

- No keys or credentials are stored in the project.
- The app warns about risky claims in scripts and never publishes by itself.

## Roadmap

More templates, per-network call-to-action variants and a multichannel offers module.
