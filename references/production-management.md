# Production Management and Asset Continuity

## Project identifiers

Assign a short project ID and stable IDs to characters, locations, props, and shots.

Suggested naming:
- Project: `FAS-001`
- Character: `CHAR-NARA`
- Location: `LOC-TOWER`
- Prop: `PROP-LANTERN`
- Shot: `SH010`

## File naming

Use predictable names:

```
[project]_[asset-type]_[asset-id]_[version]_[status].[ext]
FAS001_character_CHAR-NARA_v01_approved.png
FAS001_scene_SH010_v02_review.mp4
FAS001_voice_NARRATION_v01.wav
FAS001_final_9x16_v01.mp4
```

Use lowercase or uppercase consistently within a project. Avoid spaces, ambiguous names such as `final-final2`, and overwriting approved assets.

## Asset manifest

Track each generated or supplied asset:
- Asset ID and type.
- Related character / location / shot.
- Prompt version.
- Reference assets used.
- Tool / provider and model, if known.
- Creation date.
- File path or provider asset ID.
- Status: planned, generated, reviewed, approved, rejected, edited, rendered.
- Review notes and next action.

Do not store credentials or sensitive personal information in the manifest.

## Version control

- Keep approved references immutable.
- Create a new version for meaningful prompt or asset changes.
- Record why an approved asset was replaced.
- Keep a small number of clearly labeled alternatives.
- Do not silently change a character's defining features after production has started.

## Generation order

Recommended dependency order:
1. Project visual bible.
2. Main character reference assets.
3. Recurring location references.
4. Key props and creatures.
5. Storyboard / shot keyframes.
6. Motion clips.
7. Voiceover and sound assets.
8. Edit and final export.

This order reduces expensive rework caused by late design changes.

## Review gates

**Gate A — Story lock:** premise, script, duration, and ending approved.

**Gate B — Design lock:** character sheets, location sheets, palette, and style approved.

**Gate C — Shot lock:** storyboard and shot prompts checked for continuity.

**Gate D — Asset lock:** required images, clips, and audio reviewed and approved.

**Gate E — Delivery lock:** edit, captions, audio mix, export, and playback QC completed.

If a gate fails, fix the source of the issue before generating dependent assets.
