# Workspace setup for Windows and macOS

Run this setup once per machine or after a toolchain upgrade. Open this folder as the workspace in Codex or Claude Code. The video production workflow is in [AGENTS.md](AGENTS.md).

## 1. Set up and verify the workspace folders

Start in the folder containing `AGENTS.md` and `setup.md`. Use the commands for your operating system to create missing directories and flag any file that occupies an expected folder path.

```text
brand/
  brand.json        Shared colors, fonts, and optional logo paths
  preferences.md    Shared creative preferences
  assets/           Shared logo, fonts, licenses, and stylesheet as applicable
reference/
  notes.md          Notes for shared style references
projects/           One editable project per output stem
out/                Approved MP4 masters
  snapshots/        Review frames grouped by output stem
```

### Windows (PowerShell)

```powershell
if (-not (Test-Path -LiteralPath 'AGENTS.md' -PathType Leaf) -or
    -not (Test-Path -LiteralPath 'setup.md' -PathType Leaf)) {
    throw 'Run this from the workspace folder containing AGENTS.md and setup.md.'
}

foreach ($folder in 'brand', 'brand/assets', 'reference', 'projects', 'out', 'out/snapshots') {
    if (-not (Test-Path -LiteralPath $folder)) {
        New-Item -ItemType Directory -Path $folder -ErrorAction Stop | Out-Null
    }
    if (-not (Test-Path -LiteralPath $folder -PathType Container)) {
        throw "Expected a directory at $folder. Check what already exists at that path."
    }
}
Write-Output 'Workspace folders verified.'
```

### macOS (Terminal with zsh)

```zsh
(
  if [[ ! -f AGENTS.md || ! -f setup.md ]]; then
    printf '%s\n' 'Run this from the workspace folder containing AGENTS.md and setup.md.' >&2
    exit 1
  fi

  for folder in brand brand/assets reference projects out out/snapshots; do
    mkdir -p "$folder" || exit 1
    [[ -d "$folder" ]] || exit 1
  done
  printf '%s\n' 'Workspace folders verified.'
)
```

Open `brand/brand.json`, `brand/preferences.md`, and `reference/notes.md` to verify the shared files are readable. Restore missing files from the workspace template as needed. Resolve configured logo, font, and stylesheet paths relative to `brand/` and check that those files exist. A fresh clone may need a local logo. Use [BRAND_SETUP.md](BRAND_SETUP.md) to supply the logo or configure the brand without one. Keep supplied originals in their existing locations and follow the documented style defaults when no reference clips are supplied.

For a new video, create `projects/<output-stem>/` after confirming the source, output filename, and availability of the project path. For an existing video, use its established folder and read its `STATUS.md` before resuming. Keep editable files, project assets, and working renders there. Use `processed/storyboard.json` inside that project for its storyboard. Put review frames in `out/snapshots/<output-stem>/` and the approved master at `out/<output-name>.mp4`. Follow the detailed layout in [VIDEO_PROJECT_ISOLATION.md](VIDEO_PROJECT_ISOLATION.md) and the delivery rules in [AGENTS.md](AGENTS.md).

## 2. Install and verify the command-line tools

Use Node.js 22.20 or later with npm. Install Git for restoring skills from their source repositories, and FFmpeg with FFprobe for media preparation and rendering.

### Windows (PowerShell)

Install the missing tools with WinGet.

```powershell
winget install --exact --id OpenJS.NodeJS.LTS
winget install --exact --id Git.Git
winget install --exact --id Gyan.FFmpeg
```

If WinGet is unavailable, use the [Node.js LTS installer](https://nodejs.org/en/download), [Git for Windows](https://git-scm.com/install/windows), and a [Windows FFmpeg build](https://ffmpeg.org/download.html#build-windows). Add the FFmpeg build's `bin` directory to PATH. If PowerShell blocks `npx.ps1` or `npm.ps1`, use `npx.cmd` or `npm.cmd` for the corresponding commands below.

### macOS (Terminal with zsh)

Install [Homebrew](https://brew.sh/) if needed and follow its printed shell setup instructions. Run the install commands for the tools you need.

```zsh
brew install node@24
brew install git ffmpeg
export PATH="$(brew --prefix node@24)/bin:$PATH"
```

If you installed Node through Homebrew, add the same `export PATH=…` line to `~/.zshrc` so later shells find it. The [Node.js LTS installer](https://nodejs.org/en/download) is also an option.

### Verify on either platform

Run these checks in a fresh terminal.

```text
node --version
npm --version
npx --version
git --version
ffmpeg -version
ffprobe -version
```

If a newly installed tool is missing in the agent's terminal, restart the agent so it inherits the updated PATH. Quote paths containing spaces or Hebrew characters in shell commands. Use project-relative URLs with forward slashes in HTML and CSS.

## 3. Set up HyperFrames and its rendering browser

Run the environment check from the workspace root.

```text
npx hyperframes doctor --json
```

If the report says the browser is missing, run `npx hyperframes browser ensure`, then repeat the doctor check. Inspect the JSON `ok` field and resolve required dependency failures before relying on preview or render. The first run may download the CLI and browser. In an existing project with a pinned CLI version or plugin-provided launcher, follow that project's or plugin's launch instructions consistently. See the [HyperFrames CLI reference](https://hyperframes.mintlify.app/packages/cli) and [troubleshooting guide](https://hyperframes.mintlify.app/help).

## 4. Restore the video skills

Use skills already supplied by the agent where available. For a standalone setup, restore the workspace's [locked skills](skills-lock.json) from the workspace root. Run the line for your agent, or pass both agent names after `--agent` if you use both.

```text
npx skills install --frozen-lockfile --agent codex
npx skills install --frozen-lockfile --agent claude-code
```

The lockfile covers `hyperframes` for composition authoring, `hyperframes-cli` for preview and render, `hyperframes-registry` for reusable components, `media-use` for media and audio, and `reverse-any-video` and `style-sampling` for working from video references. Reopen the agent and verify it can load the skills. Use `npx skills list` to inspect standalone installations. `npx hyperframes skills check` reports the upstream HyperFrames installation.

For a deliberate refresh of the workspace's standalone skills, run `npx skills add heygen-com/hyperframes`, select the relevant skills for your agent, and review the lockfile changes. Use `npx hyperframes skills update` if you maintain the upstream installation for your user account. If you use the HyperFrames plugin, update through your agent's plugin manager. See the [skills installer reference](https://github.com/vercel-labs/skills/blob/main/docs/commands.md) and the [HyperFrames plugin guide](https://hyperframes.mintlify.app/guides/plugins).

### Optional tools by task

| Task | Setup |
| --- | --- |
| Auto-Editor and rough-cut tools | For Auto-Editor, use the official Windows CLI binary or `brew install auto-editor` on macOS. Put the Windows binary on PATH and verify with `auto-editor --help`. Check your agent's skill list for `rough-cut` if your workflow requires it. [Auto-Editor installation](https://auto-editor.com/installing) |
| Web captures or scripted browser recordings | Use your agent's available browser tools or HyperFrames `capture`. If the job needs Playwright MCP, check `codex mcp list` or `claude mcp list` first. If it is absent, follow the [Playwright MCP setup for your client](https://github.com/microsoft/playwright-mcp#installation). For a Windows MCP client that cannot launch `npx` directly, use `cmd.exe` as the command and `/c`, `npx`, `-y`, `@playwright/mcp@latest` as its arguments. |
| Additional HyperFrames workflows | Load the GSAP or website-to-HyperFrames skill when your agent provides it and the brief calls for it. Install specialized workflows such as `faceless-explainer` through the upstream skill installer when the brief calls for them. |
| HeyGen integration | Connect HeyGen in your agent if you need it. Check your agent's skill list for the HeyGen request-builder and video-producer skills. |
| Local media models | Run `npx hyperframes models list` to check model availability. For local Hebrew transcription, select a multilingual Whisper model. First use of a local transcription or background-removal model may require a download. |
