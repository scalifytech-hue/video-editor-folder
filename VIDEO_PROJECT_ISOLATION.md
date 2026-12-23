---
name: video-project-isolation
description: Select the correct HyperFrames project and keep each video's editable files, GSAP code, media, intermediates, and exports independent.
---

# Video project isolation

Use this guide when starting, reopening, or building a video. Follow the intake and output requirements in [AGENTS.md](AGENTS.md).

## Select the project

1. For a new video, resolve the avatar path and output name supplied by the user. Validate the source and derive the output stem by removing the `.mp4` extension. Use `projects/<output-stem>/` as the HyperFrames root.
2. For an existing edit, open its existing project root. Each project is a separate edit. The workspace root holds the shared guides, brand inputs, reference videos, and final outputs.
3. Before running a build, check the working directory, `index.html`, and `hyperframes.json`. Inspect the build script for generated entry points and hardcoded paths. Edit the underlying source files when the build generates `index.html`.

## Place and reuse files

| Project-relative location | Put here |
| --- | --- |
| `index.html`, `hyperframes.json` | This video's HyperFrames entry point and settings. |
| `src/` | Editable styles, GSAP animation logic, build scripts, and templates. |
| `compositions/`, `compositions/components/` | Scene HTML and reusable motion blocks, following the project's configured paths. |
| `assets/` | Local GSAP library, fonts, final proof images, B-roll, and other assets used to play or render the video. Use `assets/sfx/` and `assets/music/` for sound assets. |
| `processed/` | This video's trimmed and keyed avatar, normalized dialogue, transcript, storyboard, and working crops. Regenerate derivatives when the source or trim changes. |

Keep supplied originals and style references at their existing paths. Copy reusable libraries, components, or media into the selected project before adapting them. Bring any assets a copied component needs, verify that evidence fits the current script, and update the project-relative references. Use the selected project's own transcript and storyboard as the timing source.

For example, `assets/gsap.min.js` is the GSAP runtime. A scene's entrance and exit timing belongs in that project's `src/` or in the owning file under `compositions/`.

## Verify and deliver

- Check that every media and component reference resolves within the selected project and that the build targets its own files.
- Run HyperFrames checks and preview from that project's root. Review the intended avatar, captions, and graphics in the preview before rendering.
- Keep snapshots in workspace `out/snapshots/<output-stem>/` and render the master to workspace `out/<output-stem>.mp4`. When running from a project folder, pass the absolute workspace destination to the render command. Follow the replacement rule in [AGENTS.md](AGENTS.md) if a master already exists.
