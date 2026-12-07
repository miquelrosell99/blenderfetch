# blenderfetch — agent notes

Single-file bash script that downloads and installs Blender daily builds on Linux.

## Structure

- `blenderfetch` — the script (this is the whole product)
- `PKGBUILD` — Arch package; builds from the repo's git tags (`makepkg -si`)
- `.gitignore` — makepkg artifacts (src/, pkg/, /blenderfetch-*/, *.pkg.tar.*)
- `README.md` — user docs
- `LICENSE` — AGPL-3.0-or-later

## Checks

No test suite. Before committing changes to the script:

```bash
bash -n blenderfetch        # syntax check
shellcheck blenderfetch     # lint, if shellcheck is installed
```

## Conventions

- Keep the script dependency-light: `curl`, `tar`, coreutils only; `fzf`/`axel` are optional enhancements behind `command -v` guards.
- Host-generic: no machine-specific paths or personal identifiers in committed files.
- Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`).

## Fleet workflow

- Cross-stack conventions (commits, git safety, repo hygiene) defer to `rosellramos-coding-standards`.
