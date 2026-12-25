# Fantasy Animation Studio

A production-ready AI workflow for creating cinematic fantasy-story animations for TikTok and other vertical short-video platforms.

## What this repository provides

- A reusable agent skill in [SKILL.md](SKILL.md).
- Story development rules for short-form fantasy narratives.
- Character identity and world-building continuity systems.
- Cinematography, animation, voice, sound, and quality-control guidance.
- Copy-ready templates and a worked sample.

## Default delivery profile

| Setting | Default |
|---|---|
| Platform | TikTok / Reels / Shorts |
| Aspect ratio | 9:16 vertical |
| Resolution | 1080 × 1920 |
| Frame rate | 30 fps |
| Duration | 30–60 seconds |
| Language | Indonesian unless requested otherwise |
| Visual direction | Cinematic stylized 3D fantasy |
| Narrative | One clear premise, escalating conflict, satisfying payoff |

These are defaults, not hard limits. Follow the user's brief when it differs.

## Quick start

1. Read [SKILL.md](SKILL.md).
2. Create a story using [the story template](templates/story-template.md).
3. Lock character identities with [the character sheet](templates/character-sheet.md).
4. Break the story into shots using [the scene breakdown](templates/scene-breakdown.md).
5. Write image and video prompts using [the prompt template](templates/image-video-prompt-template.md).
6. Run the checks in [quality control](references/quality-control.md).

## Production principle

Treat every scene as part of one coherent film. Character identity, costume, props, geography, lighting logic, screen direction, and story continuity must remain consistent across shots.

This repository defines a production workflow and prompt-writing standard. It does not claim that images, audio, or video have been generated or rendered unless those outputs have actually been created by connected tools.

## Repository structure

```
.
├── SKILL.md
├── README.md
├── references/
│   ├── story-formula.md
│   ├── character-continuity.md
│   ├── world-building.md
│   ├── cinematography.md
│   ├── animation-direction.md
│   ├── audio-and-voice.md
│   └── quality-control.md
├── templates/
│   ├── story-template.md
│   ├── character-sheet.md
│   ├── scene-breakdown.md
│   └── image-video-prompt-template.md
└── examples/
    └── the-last-flame.md
```
