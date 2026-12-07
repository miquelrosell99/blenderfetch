# blenderfetch

Interactive downloader and installer for **Blender daily builds** on Linux.

Fetches the current build list from [builder.blender.org](https://builder.blender.org/download/daily/),
lets you pick a build (with `fzf` if available), verifies its SHA-256 checksum,
and installs it under `~/Applications/blender` — keeping a `latest` symlink and a
desktop entry up to date so your launcher always points at the newest install.

A from-scratch rewrite of the abandoned `blender-dl` script.

## Features

- Lists all current Linux x86_64 daily builds from the official Blender builder
- Interactive selection via `fzf`, with a numbered-menu fallback
- SHA-256 checksum verification before anything is installed (aborts and cleans up on mismatch)
- Parallel downloads via `axel` when available, `wget` otherwise
- Maintains `~/Applications/blender/latest` symlink
- Regenerates a `.desktop` entry (with the detected version) on every install,
  so the app launcher never points at a stale build

## Requirements

- `bash`, `curl`, `tar`, `sha256sum` (coreutils)
- Optional: [`fzf`](https://github.com/junegunn/fzf) for fuzzy selection,
  [`axel`](https://github.com/axel-download-accelerator/axel) for faster downloads

## Install

```bash
sudo install -m 755 blenderfetch /usr/local/bin/blenderfetch
```

Or run it directly from the repo:

```bash
./blenderfetch
```

## Usage

```bash
blenderfetch              # interactive install
blenderfetch --latest     # download the newest build, no prompt
blenderfetch --help       # show help
blenderfetch --version    # show version
```

1. Pick a build from the list.
2. Wait for the download + checksum verification.
3. Launch Blender from your app menu, or run `~/Applications/blender/latest/blender`.

Builds are installed side by side under `~/Applications/blender/`; old versions
are kept until you delete them manually.

## License

[AGPL-3.0-or-later](LICENSE)
