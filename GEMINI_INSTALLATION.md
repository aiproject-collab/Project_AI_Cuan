# Install Fantasy Animation Studio in Gemini

This repository is packaged as a Gemini Skill (the current reusable-instructions format that replaces Gems for personal Google Accounts). It is not a legacy Gem setup.

## Package identity

- Skill name: `fantasy-animation-studio`
- Main file: `SKILL.md`
- Language: Indonesian by default
- Primary output: cinematic fantasy short-form animation packages for TikTok
- Default canvas: vertical 9:16, 1080 × 1920, 30 fps
- Default creative duration: 30–60 seconds

## Install from the GitHub repository

1. Open the repository: https://github.com/aiproject-collab/Project_AI_Cuan
2. Click **Code → Download ZIP**.
3. Extract the downloaded ZIP. The extracted folder should contain `SKILL.md` directly at its top level, alongside `README.md`, `references/`, `templates/`, and `examples/`.
4. Open https://gemini.google.com in a desktop browser and sign in.
5. In the Gemini sidebar, click **Customize**. If it is hidden, click **More** first.
6. Open **Skills**.
7. Click **Create → Upload**.
8. Select the extracted repository folder (not the outer downloaded ZIP if it contains an extra GitHub wrapper directory). The selected folder must have `SKILL.md` directly inside it.
9. Review the imported skill and click **Create**.
10. Confirm that the skill is activated on the Skills page.

Google's upload flow also accepts a single `SKILL.md` file or a ZIP whose main folder contains `SKILL.md`. Uploading the extracted folder is recommended here because it preserves the linked reference and template files.

## First-use test

Start a new Gemini chat and invoke the skill by typing `/` (or `@` in accounts with the updated shortcut), then select **fantasy-animation-studio**.

Paste this test request:

> Gunakan skill Fantasy Animation Studio. Buat paket produksi video fantasi TikTok berdurasi 45 detik dalam bahasa Indonesia. Premis: seorang penjaga mercusuar menemukan naga kecil yang terluka di tengah badai. Buat hook kuat pada 3 detik pertama, naskah bertimestamp, character bible, world visual bible, storyboard per shot, prompt gambar dan video terpisah, voice-over, arahan musik/SFX, timeline editing, serta checklist QC. Jaga konsistensi karakter dan lokasi. Jangan mengklaim video sudah dibuat atau dirender.

A successful response should include a coherent production package, stable character details, shot-by-shot timing, separate image/video prompts, audio direction, edit notes, and QC checks.

## How to use it

- Explicitly invoke it with `/fantasy-animation-studio` or select it from the slash/at menu, if available.
- Or describe a relevant animation task; Gemini may automatically activate the skill when it is relevant.
- You can ask it to create a concept, script, character sheet, visual bible, storyboard, prompt pack, complete production handoff, or revision.
- Keep approved character reference images and continuity notes available in the chat/project workflow when needed.

## Important capability notes

- A Skill is reusable instructions and context; it does not itself grant access to external image, video, voice, editing, or publishing services.
- Google's current documentation says several default Gemini tools do not yet work with Skills, including **Create video**, **Create music**, Canvas, and Deep Research. Treat the skill as the creative director and production-planning layer; use separately available tools or services for actual media generation and editing.
- The skill must not claim an asset was generated, inspected, edited, rendered, or published unless that action actually happened and the resulting asset is available.
- Google documents a total upload limit of 100 MB for skill files. This repository is a small text-based package and is designed to stay well below that limit.
- Google currently lists plain-text Markdown files as supported reference files. This package uses Markdown for its instructions, references, templates, and example.

## Updating the skill

When the repository changes, download the latest ZIP, extract it, then replace the existing skill from the Gemini Skills page with the updated folder. Google's instructions require uploading the skill together with its reference files when replacing the package.

## Official Google instructions

See Google's current help article: https://support.google.com/gemini/answer/17094296
