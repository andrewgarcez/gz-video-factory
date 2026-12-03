# GZ Video Factory

A local studio that turns a **product registration into short vertical videos** (1080×1920) for affiliate marketing: it analyzes the product, writes scripts, narrates in Brazilian Portuguese, renders the video with camera movement, animated captions and a call to action, and prepares everything for the **user to review, approve and publish**.

🇧🇷 *Estúdio local que transforma o cadastro de um produto em vídeos curtos verticais: analisa, escreve roteiros, narra em pt-BR, renderiza e deixa tudo pronto para o usuário aprovar e publicar.*

> Showcase repository: documentation only, the source code is kept private. Personal project; everything is free and runs locally with no paid APIs. Not affiliated with any social network.

## Features

- **Product Finder:** register products (or import CSV) with authorized images; media marked as AI-generated is labeled.
- **Analyzer:** commercial potential score (0–100) with visible criteria.
- **Script Studio:** 8 formats × 4 durations; offline templates, optional local LLM (Ollama) or an assisted batch flow.
- **Video editor and render:** scenes, transitions, captions, voice, music with ducking, −14 LUFS loudness, fast 540p preview and final 1080×1920 H.264.
- **Batch queue:** persistent queue with pause/resume/cancel and an unattended mode.
- **Publishing Center:** compliance checklist → approval → export package; posting schedule. Publishing stays manual.
- **Analytics:** metrics entered by the user, compared by format, template, hook and duration.
- **Maintenance:** disk usage, cleanup and automatic weekly backup.

## Architecture

```
Streamlit (views/)  ──►  modules/ (business rules)  ──►  core/ (db, paths, ffmpeg, settings)
                                  │
                                  └─►  modules/video/  (video engine)
```

- One page = one file in `views/`; pages only display and call functions in `modules/`.
- SQLite with one connection per call (safe between the UI and the batch worker thread), WAL mode.
- Rendering with Pillow frames piped into FFmpeg: smooth sub-pixel camera movement and full control over transitions and overlays, testable in pure Python.
- Pluggable text AI with the same output format: rules → local Ollama → assisted batch.
- Main tables carry an `owner_id`, so a future multi-user version needs no redesign.

## Tech stack

Python · Streamlit · SQLite · FFmpeg · Pillow · edge-tts / Windows voice · pandas · altair · pytest

## Quality

- Automated test suite (172 tests according to the project documentation) covering scripts, voices, captions, real rendering (preview and final), batch queue, publishing, backup and every UI page.
- A diagnostics script checks Python, packages, FFmpeg, database, fonts and runs a test render.

## Run (Windows)

1. Install Python 3.10–3.13.
2. Double-click `iniciar.bat` — it creates an isolated environment, installs dependencies and offers to install FFmpeg.
3. The app opens at `http://localhost:8501`.

## Privacy and responsibility

- No keys or credentials are published (`.env` and the database are git-ignored in the project).
- The app warns about risky claims in scripts and never publishes by itself.

## Roadmap

Optional local background removal, more templates, per-network call-to-action variants and a multichannel offers module.
