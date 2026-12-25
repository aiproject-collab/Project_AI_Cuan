# Installation and Activation

## 1. What is included

The repository root contains the skill definition:

- `SKILL.md` — the main agent instructions and routing logic.
- `references/` — production standards and quality rules.
- `templates/` — reusable production documents.
- `examples/` — a complete sample project.

The skill is text-based and does not require a package manager, API key, or runtime to read and use.

## 2. Install in a skill-compatible agent

1. Download or clone this repository.
2. Copy the complete repository folder, not only `SKILL.md`, into the skill directory supported by your agent.
3. Keep the folder name `fantasy-animation-studio` (or rename it consistently).
4. Confirm the agent can read `SKILL.md` and the linked `references/` and `templates/` files.
5. Enable or select the skill in the agent's skill configuration, if the host requires activation.

For a Claude-compatible skill loader, the expected layout is:

```
fantasy-animation-studio/
├── SKILL.md
├── references/
├── templates/
└── examples/
```

Place that folder in the skill directory documented by the host application. Directory locations differ by application and operating system; use the host's current documentation rather than assuming a universal path.

## 3. Use in a general-purpose assistant

If the host does not support installable skills:
1. Provide `SKILL.md` as the primary instruction file.
2. Make the relevant reference and template files available in the same project or knowledge base.
3. Ask the assistant to follow the Fantasy Animation Studio workflow.
4. For a full production package, explicitly request that it consult the relevant references and fill the templates.

## 4. First-run prompt

Try:

> Gunakan Fantasy Animation Studio. Buat paket produksi video TikTok fantasi berdurasi 45 detik dalam bahasa Indonesia. Mulai dari konsep, naskah, character bible, world bible, storyboard, prompt gambar dan video per shot, voice-over, sound design, serta checklist QC. Jika ada detail yang tidak penting untuk ditanyakan, gunakan asumsi kreatif yang konsisten dan tuliskan asumsi tersebut.

## 5. Tool requirements

The skill can plan and write prompts without external tools. Actual image, video, voice, music, editing, and publishing operations require compatible tools or services connected by the host application.

Before using an external service:
- Confirm that the tool is available and authorized.
- Follow the provider's input, output, and safety constraints.
- Do not expose API keys or credentials in prompts or repository files.
- Do not claim generation, rendering, or publication succeeded until the tool reports success.
- Record generated asset identifiers and locations in the asset log.

## 6. Troubleshooting

**The skill is not detected**
- Check the folder name and exact location expected by the host.
- Confirm `SKILL.md` is at the skill folder root.
- Confirm YAML frontmatter is preserved.
- Restart or refresh the host if required.

**References are not being used**
- Keep the entire folder structure intact.
- Ask the agent to read the specific reference file by its relative path.
- Avoid uploading only the main skill file when the host supports multi-file skills.

**The assistant writes prompts but does not generate media**
- This is expected if no media-generation tool is connected or available.
- Connect a supported service or use the prompts manually in the target application.

**A generated character changes between shots**
- Reuse the approved reference image and exact identity block.
- Shorten the shot and reduce simultaneous actions.
- Review the continuity log before generating the next shot.
