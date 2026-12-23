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

<!-- fleet-workflow:start -->
## Fleet application workflow

- Start by invoking `using-superpowers`; use relevant installed process skills, including Superpowers when available. For any coding, app, CI, release, refactor, or repo-work request also invoke `app-development`, which owns app-specific orchestration.
- Build from a lightweight outcome/assumptions/acceptance/slice contract and proceed through routine choices without approval gates. Use `prd-writer` only when a PRD itself is requested.
- For an existing-project audit or realignment, follow `app-development/references/realignment.md`: assess actual code, live UI, this file, architecture, component reuse, tests, docs, and operations before making incremental changes.
- For any UI work invoke `design-system`. Before creating a component, search `design-system/components/catalog.md` plus this project's primitive and feature inventories; reuse, compose, or extend a canonical component and register every genuinely new primitive. Keep UI style, accent, and light/dark/OLED mode independent.
- Preserve concurrent working-tree changes, use the project's real verification gates, and exercise the original scenario before claiming completion.
- After verified non-trivial debugging or discovery, invoke `self-learning`. Store project-only knowledge in this file or project skills and reusable knowledge in the owning user skill; include the passing check, failure pattern, and ruled-out dead end. Never store secrets or transient task logs.
- Learning updates to `AGENTS.md` and skill files may be committed and pushed automatically with a Conventional Commit after validation, using explicit paths only. Do not include any pre-existing or unrelated change; if the target is dirty, has no upstream, or validation fails, leave it local and report why.
- Keep this root file current with project architecture, structure, commands, required skills, component inventories, docs/changelog, Git safety, and operations. Run `app-development/scripts/audit_project_agents.py --write` after relevant structural changes and initialize new projects with `--init-missing`.
<!-- fleet-workflow:end -->


## Architecture and technology stack

Detected from project manifests: Stack not identified from manifests. Existing project-specific architecture and domain rules elsewhere in this file remain authoritative.

## Build and verification commands

- No verification command was detected from project manifests; record the real command before implementation.

## Skills

- `app-development` — implementation, management, and realignment.
- `design-system` — visual decisions and reusable components for UI work.
- `systematic-debugging`, `code-review`, and `self-learning` — diagnosis, assessment, and verified knowledge capture.

## Documentation and changelog

Keep user documentation and the project's changelog current with delivered behavior and verification evidence. Store durable project facts here; keep transient task notes out of agent instructions.
