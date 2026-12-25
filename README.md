# Fantasy Animation Studio

A reusable, production-oriented AI skill for planning and producing cinematic fantasy-story animations for TikTok, Reels, and other vertical short-video platforms.

## Quick links

- [Main skill instructions](SKILL.md)
- [Gemini website/app installation](GEMINI_INSTALLATION.md)
- [Installation and activation for other hosts](INSTALLATION.md)
- [Project brief template](templates/project-brief.md)
- [Story template](templates/story-template.md)
- [Character sheet](templates/character-sheet.md)
- [Scene breakdown](templates/scene-breakdown.md)
- [Image and video prompt template](templates/image-video-prompt-template.md)
- [Asset and continuity log](templates/asset-continuity-log.md)
- [Production handoff](templates/production-handoff.md)
- [Worked fantasy example](examples/the-last-flame.md)
- [Changelog](CHANGELOG.md)

## What it covers

- Short-form fantasy story development and pacing.
- Character identity, world-building, and continuity.
- Cinematography and vertical composition.
- Image prompt and video motion prompt engineering.
- Voiceover, music direction, ambience, and sound effects.
- Capability-aware media generation and honest execution reporting.
- Asset tracking, review gates, editing handoff, and delivery QC.

## Default delivery profile

| Setting | Default |
|---|---|
| Platform | TikTok / Reels / Shorts |
| Aspect ratio | 9:16 vertical |
| Resolution | 1080 × 1920 |
| Frame rate | 30 fps |
| Creative duration target | 30–60 seconds |
| Language | Indonesian unless requested otherwise |
| Visual direction | Cinematic stylized 3D fantasy |
| Narrative | Clear premise, escalating conflict, satisfying payoff |

Defaults are adjustable. Follow the user's brief and verify current platform / provider constraints when relevant.

## Installation

Follow [INSTALLATION.md](INSTALLATION.md). The complete folder is required; do not install only `SKILL.md` if the host supports references and templates.

## First-run prompt

> Gunakan Fantasy Animation Studio. Buat paket produksi video TikTok fantasi berdurasi 45 detik dalam bahasa Indonesia. Sertakan konsep, naskah, character bible, world bible, storyboard, prompt gambar dan video per shot, voice-over, sound design, editing timeline, dan checklist QC. Buat asumsi kreatif yang wajar dan konsisten; tanyakan hanya jika ada keputusan penting yang benar-benar belum jelas.

## Important capability note

This repository defines the workflow, instructions, and prompt standards. Actual image, video, voice, music, editing, rendering, and publishing require compatible tools connected to the host assistant. The skill must never claim that an operation succeeded unless the tool confirms it.

## Repository structure

```
.
├── SKILL.md
├── README.md
├── INSTALLATION.md
├── CHANGELOG.md
├── references/
│   ├── story-formula.md
│   ├── character-continuity.md
│   ├── world-building.md
│   ├── cinematography.md
│   ├── animation-direction.md
│   ├── audio-and-voice.md
│   ├── quality-control.md
│   ├── tool-adapter.md
│   ├── production-management.md
│   └── platform-delivery.md
├── templates/
│   ├── project-brief.md
│   ├── story-template.md
│   ├── character-sheet.md
│   ├── scene-breakdown.md
│   ├── image-video-prompt-template.md
│   ├── asset-continuity-log.md
│   └── production-handoff.md
└── examples/
    └── the-last-flame.md
```
