# Media Tool Adapter and Execution Rules

## Purpose

This skill is tool-agnostic. It should create a useful production package even when no media-generation tools are connected, and use available tools when the host explicitly provides them.

## Capability discovery

Before promising an operation, determine whether the current environment has:
- Image generation or image editing.
- Image reference / image-to-image support.
- Text-to-video or image-to-video generation.
- Voice synthesis.
- Music or sound-effect generation.
- Video editing, compositing, or rendering.
- File creation and delivery.

Treat each capability independently. An image tool does not imply video generation, and a video generator does not imply editing or publishing access.

## Execution states

Use these states in status reports:

| State | Meaning |
|---|---|
| Planned | Creative and technical instructions are prepared |
| Prompt-ready | Prompt has been written and checked |
| Generated | Tool returned the requested media asset |
| Reviewed | Asset has been visually / audibly inspected |
| Approved | Asset passed the project's acceptance checks |
| Edited | Asset is placed in the edit or timeline |
| Rendered | Final video file was successfully exported |
| Published | Platform confirmed publication |

Never advance an asset to a later state based on an assumption.

## Image generation

When image generation is available:
1. Generate the main character reference before scene images.
2. Generate location references before complex scene coverage.
3. Reuse exact approved references for recurring characters.
4. Generate one clear composition per shot.
5. Inspect output for identity, anatomy, costume, props, text artifacts, and composition.
6. Record the returned asset reference / file location and status.

For edits, specify exactly what should change and what must remain unchanged.

## Video generation

When video generation is available:
1. Start from an approved keyframe or character reference when supported.
2. Use one primary action per clip.
3. State the start pose, action progression, camera movement, and end state.
4. Keep clip duration appropriate to the action and provider limits.
5. Avoid requesting long dialogue lip-sync unless the tool supports it reliably.
6. Generate alternate takes only for shots that fail or have meaningful creative alternatives.
7. Review motion, identity drift, temporal consistency, and transitions.

Do not assume a provider accepts the same prompt syntax, duration, aspect ratio, or reference format as another provider. Adapt to the connected tool's actual schema.

## Voice and sound generation

- Use a consistent voice profile for recurring characters.
- Split narration into short, time-coded lines.
- Check pronunciation of invented names.
- Keep dialogue separate from sound-effect instructions when the tool supports separate tracks.
- Use original, licensed, or otherwise authorized audio.

## Editing and rendering

If an editing tool is available, provide or apply:
- Ordered shot list and in/out points.
- Transitions and pacing.
- Voiceover, ambience, music, and effects tracks.
- Captions and safe margins.
- Color / exposure consistency.
- Export profile.

If editing tools are unavailable, provide an edit decision list that can be implemented in a video editor.

## Tool failure and fallback

When a tool fails:
1. Report the failure without implying an asset was created.
2. Preserve the prompt and production plan.
3. Identify the smallest useful fallback: retry with a simpler prompt, use a still image, split the shot, or provide a manual workflow.
4. Do not repeatedly retry an identical failing request.
5. Update the asset log with the failure and next action.

## Privacy and credentials

Never request or place passwords, private API keys, access tokens, or session cookies in prompts, source files, or public repository content. Use the host's secure connection mechanism.
