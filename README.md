# blenderfetch

Interactive downloader and installer for **Blender daily builds** on Linux and
Windows (via Git Bash / MSYS2).

Fetches the current build list from [builder.blender.org](https://builder.blender.org/download/daily/),
lets you pick a build (with `fzf` if available), verifies its SHA-256 checksum,
and installs it under `~/Applications/blender` — keeping a `latest` symlink
(Linux) or directory junction (Windows) up to date so your launcher always
points at the newest install.

A from-scratch rewrite of the abandoned `blender-dl` script.

## Features

- Platform auto-detection: Linux x86_64 (`tar.xz`) or Windows amd64 (`zip`, via Git Bash / MSYS2)
- Lists all current daily builds from the official Blender builder,
  sorted newest-first so the freshest build is always the default pick
- Interactive selection via `fzf`, with a numbered-menu fallback
- Non-interactive `--latest [channel]` mode for scripts and cron/systemd auto-updates
  (channels: `alpha`, `beta`, `candidate`, `stable`)
- SHA-256 checksum verification before anything is installed (aborts and cleans up on mismatch)
- Parallel downloads via `axel` when available, `curl` otherwise (Linux)
- Maintains `~/Applications/blender/latest` as a symlink (Linux) or directory
  junction via `mklink /J` (Windows, no admin rights required)
- Regenerates a `.desktop` entry (with the detected version) on every install on Linux,
  so the app launcher never points at a stale build

## Requirements

- `bash`, `curl`, `tar`, `sha256sum` (coreutils)
- Windows additionally: `unzip` (ships with Git Bash)
- Optional: [`fzf`](https://github.com/junegunn/fzf) for fuzzy selection,
  [`axel`](https://github.com/axel-download-accelerator/axel) for faster downloads (Linux)

## Install

Arch Linux — build and install the package from this repo:

```bash
makepkg -si
```

Or install just the script manually:

```bash
sudo install -m 755 blenderfetch /usr/local/bin/blenderfetch
```

Or run it directly from the repo:

```bash
./blenderfetch
```

## Usage

```bash
blenderfetch                 # interactive install (newest build listed first)
blenderfetch -l              # install the newest build, no prompts
blenderfetch -l stable       # newest build of one channel: alpha, beta, candidate, stable
blenderfetch -h              # show help
blenderfetch -v              # show version
```

Every option has a short and a long form: `-h`/`--help`, `-v`/`--version`,
`-l`/`--latest [channel]`.

Example cron entry keeping the newest alpha installed weekly:

```cron
17 4 * * 1  blenderfetch --latest alpha >/dev/null
```

1. Pick a build from the list.
2. Wait for the download + checksum verification.
3. Launch Blender from your app menu (Linux), or run `~/Applications/blender/latest/blender` (Linux)
   / `~/Applications/blender/latest/blender.exe` (Windows).

Builds are installed side by side under `~/Applications/blender/`; old versions
are kept until you delete them manually.

## License

[AGPL-3.0-or-later](LICENSE)
